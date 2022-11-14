# Gulpの開発環境構築方法

## 1.Node.jsをダウンロード
Gulpを使うためにはNode.jsが必要なので、[公式サイト](https://nodejs.org/ja/)よりNode.jsのインストーラーをダウンロードします。ダウンロードページには「推奨版」と「最新版」の2つがありますが、いろいろと便利なので「最新版」をダウンロードして下さい。　
※2022年1月14日時点では[Ver14.18.3](https://nodejs.org/en/blog/release/v14.18.3/)が安定しています。　


## 2.Node.jsをインストール
ダウンロードしたら手順にしたがってインストールします。

![de6b41c014a27c32c7348d5239cf9287](https://user-images.githubusercontent.com/40651991/59171730-613ce900-8b7f-11e9-9828-232c3403c3f8.png)

## 2.コマンドラインを起動
![59171782-a19c6700-8b7f-11e9-9df5-6d33bcadc22e](https://user-images.githubusercontent.com/40651991/59172243-fd67ef80-8b81-11e9-9739-25f7c08ed61e.png)

コマンドラインを起動したら `node -v`と実行し、Nodeのバージョンが表示されていることを確認します。これでNode.jsのインストールは成功です。


## 3.Gulpのインストール
Gulpを実行する為に、Gulp本体をローカル環境に（プロジェクトフォルダー以下で使えるように）インストールします。<br>
1. [_gulp-install.zip](https://github.com/Jpc-ltd/doc/files/3399476/_gulp-install.zip) を解凍し、インストールするフォルダ（HTML格納場所）に `_gulp-install.bat` 設置します。<br>
2. 設置した `_gulp-install.bat` をダブルクリックでGulp本体をインストールします。<br>

以上の手順でGulpが使える状態になります。

※記事によっては `npm install -g gulp-cli` とグローバルにGulpを導入する手順を解説しているところもあります。現在ではそれは少数派です。この記事で説明しているように、グローバルにはGulpをインストールせずローカルだけにインストールするのがフロントエンド界隈では一般的です。

## 4.プラグインをインストール（node_moduleds）
npmコマンドで必要なプラグインをインストールし `gulpfile.js` を作らないといけませんが、一から作成すると時間がかかるので、以下の手順に従ってプラグインをインストールして下さい。

- プロジェクトフォルダに [sample.zip](https://github.com/Jpc-ltd/doc/files/7869901/sample.zip) を配置

# Gulpの開発環境構築方法

## 1.Node.jsをダウンロード
Gulpを使うためにはNode.jsが必要なので、[公式サイト](https://nodejs.org/ja/)よりNode.jsのインストーラーをダウンロードします。ダウンロードページには「推奨版」と「最新版」の2つがありますが、いろいろと便利なので「最新版」をダウンロードして下さい。　
※2022年1月14日時点では[Ver14.18.3](https://nodejs.org/en/blog/release/v14.18.3/)が安定しています。　


## 2.Node.jsをインストール
ダウンロードしたら手順にしたがってインストールします。

![de6b41c014a27c32c7348d5239cf9287](https://user-images.githubusercontent.com/40651991/59171730-613ce900-8b7f-11e9-9828-232c3403c3f8.png)

## 2.コマンドラインを起動
![59171782-a19c6700-8b7f-11e9-9df5-6d33bcadc22e](https://user-images.githubusercontent.com/40651991/59172243-fd67ef80-8b81-11e9-9739-25f7c08ed61e.png)

コマンドラインを起動したら `node -v`と実行し、Nodeのバージョンが表示されていることを確認します。これでNode.jsのインストールは成功です。


## 3.Gulpのインストール
Gulpを実行する為に、Gulp本体をローカル環境に（プロジェクトフォルダー以下で使えるように）インストールします。<br>
1. [_gulp-install.zip](https://github.com/Jpc-ltd/doc/files/3399476/_gulp-install.zip) を解凍し、インストールするフォルダ（HTML格納場所）に `_gulp-install.bat` 設置します。<br>
2. 設置した `_gulp-install.bat` をダブルクリックでGulp本体をインストールします。<br>

以上の手順でGulpが使える状態になります。

※記事によっては `npm install -g gulp-cli` とグローバルにGulpを導入する手順を解説しているところもあります。現在ではそれは少数派です。この記事で説明しているように、グローバルにはGulpをインストールせずローカルだけにインストールするのがフロントエンド界隈では一般的です。

## 4.プラグインをインストール（node_moduleds）
npmコマンドで必要なプラグインをインストールし `gulpfile.js` を作らないといけませんが、一から作成すると時間がかかるので、以下の手順に従ってプラグインをインストールして下さい。

- プロジェクトフォルダに [sample.zip](https://github.com/Jpc-ltd/doc/files/7869921/sample.zip) を配置

![00](https://user-images.githubusercontent.com/40651991/149505357-f9578e4a-d8f3-47cd-871b-1549f0400abc.png)

- `/_dev/_npm-install.bat` をダブルクリックでプラグインのインストールを開始
- `_dev` フォルダに `node_modules` が生成されればインストール完了

※ `node_modules` が生成されない場合は `package-lock.json` を削除し、再度インストールしてみてください。

## 5.Gulpの実行
- `/_dev/_gulp-start.bat` をダブルクリックでGulpを実行すると自動でブラウザが起動します。<br>
- LiveReloadやSASSのコンパイルが問題なくできていれば完了。

## その他
- Gulpフォーマット（HTML,CSS等のテンプレーセット）
    - [ランディングページ用](https://github.com/Jpc-ltd/jpc_source/raw/feature/14-update/gulp/lp.zip)
    - [複数ページ用](https://github.com/Jpc-ltd/jpc_source/raw/feature/14-update/gulp/site.zip)