# httpd

`docroot` 以下の静的ファイルを配信する簡易 HTTP サーバーです。実行権限のついたファイルがあれば CGI として起動します。接続を受けるたびに `fork` し、子プロセスが 1 本の接続を最後まで処理する構成です。

---

## 使い方

```sh
$ make run
```

ビルドしてから、次のコマンドで 8080 番ポートのサーバーを起動します。

```sh
build/httpd/httpd --port=8080 --debug httpd/docroot
```

デフォルトのポートは 80 です。特権がない環境では `--port` で別のポートを指定します。

```sh
$ curl -si http://localhost:8080/
HTTP/1.0 200 OK
Server: httpd/0.1
Connection: close
Content-Length: 58
Content-Type: text/html

<!doctype html>
<title>httpd</title>
<p>Hello from httpd!
```

`docroot` に置いた `dump.cgi` を叩くと、次のように応答します。

```sh
$ curl -s 'http://localhost:8080/dump.cgi?a=1'
method=GET
query=a=1
body=0
```

リクエストボディは渡していないため、CGI 側から見ると標準入力はすぐ EOF になります。

### 起動オプション

| オプション | 説明 |
| :--- | :--- |
| `--port=n` | 待ち受けるポート番号（デフォルトは 80） |
| `--debug` | デーモン化せず、ログも端末に出力する |
| `--chroot --user=u --group=g` | `docroot` に chroot して権限を落とす（3 つセットで指定） |

---

## 全体の流れ

接続を受けてからレスポンスを返すまでの流れは次の通りです。

```mermaid
flowchart TD
    boot["server.c / env.c<br/>起動時に 1度だけ<br/>待ち受けを開いてから<br/>権限を落とす"]
    boot --> acc

    cl(["クライアント"]) -- "リクエスト" --> acc
    acc["server.c<br/>accept で接続を受け<br/>1本ごとに fork"]
    acc --> child["子プロセス<br/>接続 1本を担当"]
    child --> parse["request.c<br/>リクエスト行と<br/>ヘッダを解析"]
    parse --> route["server.c<br/>要求の種類で振り分け"]
    route -- "通常のファイル" --> sf["file.c<br/>パスを解決して中身を読む"]
    route -- "実行可能なファイル" --> cg["cgi.c<br/>外部プログラムを起動し<br/>出力を受け取る"]
    cg -- "パイプで繋ぐ" --> ch(["CGI の子プロセス"])
    sf --> out["io.c<br/>書き切るまで送る"]
    ch -- "標準出力を read" --> out
    out -- "応答" --> cl
```

子プロセスは自分が担当する 1 本の接続だけを考えればよいため、実装がシンプルになります。`read` でブロックしても止まるのはその子プロセスだけで、他の接続には影響しません。読み取り位置などの状態も関数のローカル変数（スタック）にそのまま持てます。

一方で、同時接続数ぶんのプロセスが必要になるため、接続が増えると処理本体より先にプロセス生成コストやメモリ消費がボトルネックになります（いわゆる C10K 問題）。このサーバーではそこまでの規模は想定していません。

## プロセスの親子関係とファイルディスクリプタ

CGI を起動するときはさらにもう 1 回 `fork` します。どのプロセスがどの fd を保持し、どれを閉じるかは明確に決まっており、閉じ忘れたときの症状も fd ごとに異なります。

```mermaid
flowchart TD
    parent["親プロセス (httpd)<br/>持つ: server_fd<br/>閉じる: client_fd"]
    child["子プロセス<br/>持つ: client_fd<br/>閉じる: server_fd"]
    cgi(["CGI の子プロセス<br/>持つ: 標準入力と標準出力<br/>閉じる: パイプの残り"])

    parent -- "接続ごとに fork" --> child
    child -- "実行可能なファイルなら fork + execl" --> cgi
```

| 閉じ忘れた fd | 起きる問題 |
| :--- | :--- |
| 親プロセスの `client_fd` | 接続ごとに fd がリークする。応答を担当するのは子プロセスなので親には不要 |
| 子プロセスの `server_fd` | 親プロセスを終了してもポートが解放されない。待ち受けソケットを子プロセスが握ったままになるため |
| 親プロセスのパイプ（書き込み側） | CGI の標準入力に EOF が届かない。書き込み側が 1 つでも開いていると `read` が 0 を返さない |

---

## コードを読む順序

矢印は呼び出し元から呼び出し先へ向かっており、`Makefile` の依存関係と一致しています。

```mermaid
flowchart TD
    main["main.c"] --> server["server.c"]
    main --> env["env.c"]
    env --> log["log.c"]
    server --> log
    server --> request["request.c"]
    server --> response["response.c"]
    server --> file["file.c"]
    server --> cgi["cgi.c"]
    cgi --> request
    cgi --> response
    response --> file
    response --> io["io.c"]
    file --> io
    cgi --> io
```

循環依存がないので、上から順に読み進めれば全体像を追いやすくなっています。

| ファイル | 役割 | 主に呼ぶ POSIX 関数 |
| :--- | :--- | :--- |
| `main.c` | 引数を解析してサーバーを起動する | `realpath` |
| `server.c` | 待ち受け、`accept`、接続ごとの `fork` | `socket` `bind` `listen` `accept` `fork` `alarm` |
| `env.c` | シグナル設定・chroot・デーモン化 | `chroot` `setgid` `initgroups` `setuid` `setsid` `sigaction` |
| `log.c` | syslog へのログ出力 | `openlog` |
| `request.c` | リクエストの読み取りと解析 | `read` |
| `response.c` | レスポンスの組み立て | — |
| `file.c` | パスの解決とファイルの読み出し | `open` `fstat` `read` |
| `cgi.c` | 外部プログラム（CGI）の起動と中継 | `pipe` `fork` `dup2` `execl` |
| `io.c` | 指定バイト数を書き切るまでの送信処理 | `write` |

---

## CGI の仕組み

シェルがパイプラインを繋ぐときと同じ 4 つのシステムコール（`pipe` / `fork` / `dup2` / `execl`）を使っています。

```mermaid
flowchart LR
    p["親プロセス (httpd)"] -- "fork" --> c["子プロセス"]
    c -- "dup2 で標準入出力を<br/>パイプに繋ぎ替える" --> d(["execl で<br/>CGI に差し替わる"])
    d -- "標準出力へ書く" --> pipe(["パイプ"])
    pipe -- "親プロセスが read して中継" --> p
```

`fork` 直後は、パイプの両端が親プロセスと子プロセスの両方に複製された状態になります。書き込み側の fd を開いたままのプロセスが 1 つでも残っていると、読み取り側の `read` は 0（EOF）を返さず、CGI が入力待ちのまま止まってしまいます。そのため、親プロセスは使わない側の fd をすぐに閉じます。

```c
close(to_cgi[0]);
close(to_cgi[1]);   /* ボディは渡さないので、すぐ閉じて EOF を届ける */
close(from_cgi[1]);
```

---

## テスト

```sh
$ make test
```

`httpd/tests/http.py` が `httpd` を起動し、ソケットへ直接リクエストを送り込んで検証します。`curl` ではそのまま送れない不正なリクエストをテストしたいためです。

```
小文字の get / リクエスト行の欠落 / 200行のヘッダ / %00 を混ぜたパス
```

`mylibc` 側のテスト方針については [mylibc.md](mylibc.md) にまとめています。

---

## 参考書籍からの変更点

『ふつうのLinuxプログラミング 第2版』（青木峰郎）を参考にしつつ、機能単位でファイルを分割し、途中で見つかった問題点を修正しながら実装しました。

書き直すなかで、書籍のコードにあった問題を 3 つ修正しています。

| 項目 | 書籍の実装 | このサーバーでの変更 |
| :--- | :--- | :--- |
| パスの検証 | `sprintf` で連結するだけで `..` をチェックしていない | パス要素に `..` が含まれていれば弾く |
| `Content-Type` | `return "text/plain";` の簡易実装 | 拡張子から判定し、不明な場合は `application/octet-stream` を返す |
| ファイルの開き直し | `lstat` で確認してから送信時に `open` で開き直している | 先に `open` してから `fstat` し、確認対象と送信対象を一致させる |

3 つ目は実際に踏んだ不具合です。`lstat` で調べたあとにファイルの権限が変わると、実際には読めないファイルなのに `Content-Length` だけ先に返してしまいます。その後の `open` が失敗してもヘッダ送信後なので引き返せず、本文 0 バイトのまま接続を閉じる羽目になっていました。

そのほかの変更点は以下の通りです。

- リクエスト解析をバッファ渡しに変更（書籍は `FILE*` から空行まで読み込む構成）
- 不正なリクエストを受けたときにプロセスを終了せず 400 を返すように変更（書籍は 6 箇所で `log_exit`）
- グローバル変数を設定用の構造体に集約
- `chroot` と権限降格の順序を入れ替え（書籍の順序だと Linux 環境で `--chroot --port=80` が起動しないため）

また、書籍にはない要素として CGI 対応・`mylibc`・テスト一式を追加しています。

---

## 既知の制限

| 項目 | 内容 |
| :--- | :--- |
| HTTP バージョン | HTTP/1.0 相当。keep-alive、条件付き GET、`Range` は未対応 |
| リクエストボディ | 読み取らない。静的ファイルへの POST は 405 を返し、CGI にも渡さない |
| `Date` ヘッダ | 未出力（書籍版では出力している） |
| IPv4 / IPv6 | 待ち受けソケットは IPv6 の 1 本のみ。IPv4 を受けられるかは `IPV6_V6ONLY` のデフォルト設定に依存 |
| TLS | 暗号化は今回の学習範囲外のため未対応 |
| 同時接続数 | 接続ごとに `fork` するため、接続が増えるとプロセス数の上限で頭打ちになる |
