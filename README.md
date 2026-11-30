# Import HTML（evo-import-html）

[![Version](https://img.shields.io/badge/version-1.0.0-blue)](assets/modules/importhtml/importhtml.install_base.tpl)
[![Evolution CMS JP](https://img.shields.io/badge/Evolution%20CMS%20JP-1.3-green)](https://github.com/modxcms-jp/evolution-jp)
[![PHP](https://img.shields.io/badge/PHP-7.4%2B-777bb4)](https://www.php.net/)
[![License](https://img.shields.io/badge/license-GPL--2.0-blue)](LICENSE)

Evolution CMS JP Edition 用の、HTML ファイルで作られたサイトを文書としてまとめて取り込むモジュールです。

本モジュールは、従来の管理画面の「ツール → インポート」（HTMLからサイトをインポート）を本体から分離し、引き続き利用できるようにしたものです。

**できること**

- ディレクトリごと置いた HTML ファイルを、文書ツリーの構造を保ったまま文書として取り込む
- `<title>`・`<meta name="description">`・ファイル名から、文書名・説明・エイリアスを設定する
- 取り込んだページどうしのリンクを `[~id~]` に置き換える
- UTF-8・Shift_JIS・EUC-JP の文字コードを自動で判別する

**対応環境：** Evolution CMS JP Edition 1.3.0 以降 / PHP 7.4 以降

[ダウンロード（ZIP）](https://github.com/modxcms-jp/evo-import-html/releases/latest) · [インストール](#インストール) · [使い方](#使い方) · [変更履歴](#変更履歴)

## 本体から外した理由

- **誤操作によるデータ消失のリスク**: 「文書ツリーを空にする」を選ぶと、ごみ箱を通さずにすべての文書を消し、文書の ID も振り直します。元に戻せません。
- **利用機会が限られている**: 主に静的 HTML サイトからの移行時に使用する機能です。
- **代替手段がある**: 生成 AI を活用して既存の HTML からページごとの文書名や本文を抽出したり、取り込み用の処理を作成したりする方法もあります。
- **本体の軽量化と保守性の向上**: 必要なサイトにのみモジュールを導入できるようにします。

## インストール

### ダウンロード

[Releases](https://github.com/modxcms-jp/evo-import-html/releases/latest) から、最新版の `evo-import-html-x.x.x.zip` をダウンロードして展開します。展開すると、次のファイルが入っています。

```
evo-import-html-x.x.x/
├── assets/modules/importhtml/   … モジュール本体（サイトに配置するフォルダ）
├── README.md
└── LICENSE
```

Releases のページにある「Source code (zip)」も同じ内容です。

### ファイルを配置する

展開したフォルダの中にある `assets/modules/importhtml/` フォルダを、FTP などでサイトの `assets/modules/` に配置します。配置後のパスは `assets/modules/importhtml/bootstrap.php` のようになります。

### モジュールを登録する

次のどちらかの方法でモジュールを登録します。

#### インストーラーで登録する

ファイルを配置したあとでインストーラー（アップデート）を実行し、オプションで「Import HTML」を選びます。

#### 管理画面で登録する

1. 管理画面の「エレメント → モジュール」で、新しいモジュールを作成します。
2. 「モジュール名」に `Import HTML` と入力します。
3. 「モジュールコード」に、以下のコードを貼り付けます。

    ```php
    return include MODX_BASE_PATH . 'assets/modules/importhtml/bootstrap.php';
    ```

4. 保存します。

### アップデート

新しいバージョンの zip をダウンロードして展開し、`assets/modules/importhtml/` フォルダをサイトのものに上書きします。モジュールの登録はそのままで構いません。

### アンインストール

管理画面でモジュール「Import HTML」を削除し、サイトの `assets/modules/importhtml/` フォルダを削除します。取り込み済みの文書には影響しません。

## 必要な権限

| 操作 | 必要な権限 |
| --- | --- |
| 取り込み | システム設定の編集（`settings`）と、文書の作成・保存（`new_document`・`save_document`）。モジュールの実行権限（`exec_module`）も必要 |
| 文書ツリーを空にする | 管理者（アクセス権限と Web アクセス権限の両方を管理できる人）だけ |

インポート時は、公開権限や文書グループによる制限を確認せずに文書を作成します。そのため、通常の編集担当者ではなく、サイトの移行担当者に利用を限定しています。

## 使い方

インポート前に、データベースのバックアップを取得することを推奨します。

1. 取り込む HTML ファイルを、ディレクトリごとサイトの `temp/import/` にコピーします（`temp/import/` が存在しない場合は `assets/import/` も参照します）。
2. モジュールを開き、左のツリーで取り込み先の親の文書をクリックします（既定はサイトの最上位です）。
3. 取り込む範囲（`<body>` の内側だけか、HTML ファイル全体か）と、リンクを変換するかどうかを選択し、「インポート開始」をクリックします。

> [!WARNING]
> 「文書ツリーを空にする」は、ごみ箱を通さずにすべての文書を削除し、文書の ID を振り直します。元に戻せないため、実行前に必ずデータベースのバックアップを取ってください。

### インポート時の仕様

- ファイル名（拡張子を除く）がエイリアス、`<title>` が文書名、`<meta name="description">` が説明になる
- 対象は `.html`・`.htm`・`.shtml`。文字コードは UTF-8・Shift_JIS・EUC-JP を自動で判別する
- ディレクトリはフォルダの文書になり、中の `index.html`（または `index.htm`）がその本文になる。index が無いディレクトリは、メニューに出さない空のフォルダになる
- 「HTML ファイルまるごと」では、テンプレートなし・リッチテキストなしの文書にし、`<title>` を `[*pagetitle*]` に置き換える
- 本文の中の `[*content*]` は、自分自身を呼んで循環しないよう `[ *content* ]` に崩す
- 「リンクの変換」では、取り込んだページどうしのリンク（相対・絶対とも）を `[~id~]` に置き換える。外部へのリンクはそのまま
- 「文書ツリーを空にする」（管理者だけ。最上位へ取り込むときだけ選べる）では、ルートの `index.html` をサイトの開始ページにする

## 開発者向け情報

### ファイル構成

| ファイル | 役割 |
|---|---|
| `assets/modules/importhtml/importhtml.install_base.tpl` | インストーラー用のモジュール定義（バージョン情報を含む） |
| `assets/modules/importhtml/bootstrap.php` | モジュールのエントリーポイント。ログイン状態を確認し、画面の HTML を返す |
| `assets/modules/importhtml/classes/ImportHtml.php` | フォーム・取り込み・リンクの変換の本体 |
| `assets/modules/importhtml/lang/*.inc.php` | 画面の表示文言（日本語・英語） |

### リリース

1. `assets/modules/importhtml/importhtml.install_base.tpl` の `@version`、README のバッジと変更履歴を更新し、main にマージする
2. main でタグを付けて push する

    ```bash
    git tag v1.0.0
    git push origin v1.0.0
    ```

3. 配布用の zip を作る

    ```bash
    git archive --format=zip --prefix=evo-import-html-1.0.0/ -o evo-import-html-1.0.0.zip v1.0.0
    ```

4. GitHub の Releases でタグからリリースを作り、zip を添付する

    ```bash
    gh release create v1.0.0 evo-import-html-1.0.0.zip --title v1.0.0 --notes-file <リリースノート>
    ```

`.gitattributes` で `export-ignore` を指定したファイル（`.editorconfig` など）は、zip にも「Source code (zip)」にも含まれません。

## 変更履歴

### 1.0.0（2026-11-18）

- 本体の「HTMLからサイトをインポート」をモジュールとして独立させた
- 本体の機能に対して、以下の不具合を修正した
  - 見つかったファイル数と処理時間が表示されなかった
  - 取り込み元のディレクトリが無いと、警告だけが出て何も起きなかった
  - 説明文をエスケープせずに保存していた（引用符を含むと保存に失敗する）
  - サブディレクトリの `index.htm` を二重に取り込んでいた
  - `<body>` の最後の 1 文字が欠けていた
  - リンクの変換が、親の文書の下へ取り込んだときと、サブディレクトリの中の相対リンクで効かなかった
  - まるごと取り込みのとき、既定のテンプレートの設定をその場で書き換えていた
- 取り込みをシステム設定の権限がある人に、「文書ツリーを空にする」を管理者だけに限った

## ライセンス

GPL v2（[LICENSE](LICENSE)）。MODX Evolution 本体の同じ機能のコードを元にしています。
