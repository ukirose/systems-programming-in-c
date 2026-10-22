# systems-programming-in-c

C 言語でシステムプログラミングを学ぶためのリポジトリです。

---

## 目的

標準ライブラリや HTTP サーバーなど、普段当たり前のように使われている技術の裏側を理解するため、それぞれの簡易版を自作しました。

扱っているのはユーザー空間からシステムコールを呼ぶところまでで、カーネル内部の実装には踏み込んでいません。

---

## 構成

題材ごとに参考書籍を変えています。

| ディレクトリ | 内容 | 参考書籍 | 詳細 |
| :--- | :--- | :--- | :--- |
| `httpd/` | 静的ファイル配信と CGI に対応した HTTP サーバー（接続ごとに `fork`） | ふつうのLinuxプログラミング 第2版（青木峰郎） | [docs/httpd.md](docs/httpd.md) |
| `mylibc/` | 標準ライブラリの自作サブセット | プログラミング言語C 第2版（K&R） | [docs/mylibc.md](docs/mylibc.md) |

```
httpd/     サーバー本体（CGI のソース、配信用ファイル、テストも含む）
mylibc/    標準ライブラリの自作サブセット（httpd からも利用）
docs/      題材ごとの解説と構成図
```

---

## ビルドとテスト

```sh
$ make
$ make test
build/mylibc/tests/test_my_string
13584件を比較、不一致 0件
build/mylibc/tests/test_my_malloc
12件を確認、不合格 0件
build/mylibc/tests/test_my_snprintf
266件を比較、不一致 0件
httpd/tests/http.py

合格 30 / 不合格 0
```

### 動作環境

Ubuntu 24.04.4 / aarch64 / gcc 13.3.0 で動作確認しています。外部ライブラリは使っておらず、ビルドに必要なのは `gcc` と `make` だけです。テストで `/proc` を参照しているため、テストの実行には Linux 環境が必要です。
