# PHPloy（ピーエイチプロイ）
PHPloyは、インクリメンタルなGit FTPとSFTPデプロイメントツールです。リモートサーバーの状態を追跡することにより、最後の展開後にコミットされたファイルのみが展開されます。  
■サポートしているファイル転送方式
- FTP、FTPS、SFTP（公開鍵認証方式、パスワード方式）

---

- [Composerのインストール](#composer)
- [PHPloyのインストール](#phploy)

---

<a id="composer"></a>
## Composerのインストール
### 参考URL
■Windows → https://weblabo.oscasierra.net/php-composer-windows-install/  
■Mac → https://qiita.com/m_snow/items/f9397760fb20733c9e5b

### Composerダウンロード
Composer の公式サイトで提供されているインストーラ(.exe)を利用します。  公式サイトの「[Introduction のページの Installation – Windows のセクション](https://getcomposer.org/doc/00-intro.md#installation-windows)」にあるダウンロードのリンクをクリックして、インストーラをダウンロード。

### Composerのインストール
ダウンロードしたインストーラを起動。 起動すると次のような画面が表示されますので「Next」をクリックして次の画面に移動します。

![php-composer-windows-install-1](https://user-images.githubusercontent.com/40651991/49693009-e254fc80-fbab-11e8-8045-4e2a9a3086a8.png)

次に利用するPHPを選択する画面が表示されます。 下図のようにインストーラが自動的にPHPを認識した場合は、特に面倒なことはありません。自動的にPHPのパスが入力されなかった場合は「Browse」をボタンから、利用する`php.exe`を選択します。 選択が完了したら「Next」で次の画面に移動します。

![php-composer-windows-install-2](https://user-images.githubusercontent.com/40651991/49693022-16302200-fbac-11e8-9911-708a0c93a359.png)

ここで下図のような「Composer Security Warning」という画面が表示される場合があります。(表示されなかった場合は次に進んで結構です)

![php-composer-windows-install-3](https://user-images.githubusercontent.com/40651991/49693024-2a741f00-fbac-11e8-84d6-d7e29d670adc.png)

次にプロキシの設定画面が表示されます。 インターネットに接続するためにプロキシを利用する必要がある場合は、ここで設定します。 必要がない場合は「Next」をクリックして次に進みます。

![php-composer-windows-install-4](https://user-images.githubusercontent.com/40651991/49693032-3eb81c00-fbac-11e8-8564-affb0bb241ae.png)

するとインストールの前の確認画面が表示されます。 利用する PHP の情報などが正しいことを確認して、「Install」ボタンをクリックします。

![php-composer-windows-install-5](https://user-images.githubusercontent.com/40651991/49693037-58596380-fbac-11e8-8476-9455a3bbfb15.png)

するとインストールが開始されます。 終了するのを待ちます。

![php-composer-windows-install-6](https://user-images.githubusercontent.com/40651991/49693042-6909d980-fbac-11e8-9fde-505c952efe03.png)

インストールが完了すると、下図のような注意書きが表示されます。 「セットアップ中に環境変数を変更しました。 しかし既に起動されていたプログラムについては、その環境変数が反映されない場合があるので、コマンドラインやアプリケーションを再度立ち上げ直すか、ログオフしてログインし直してください。」という趣旨の注意書きです。 理解したら「Next」をクリックします。

![php-composer-windows-install-7](https://user-images.githubusercontent.com/40651991/49693046-78892280-fbac-11e8-8973-8b950c126f0c.png)

インストールの完了を知らせる画面が表示されました。 これにてインストールは完了です。

![php-composer-windows-install-8](https://user-images.githubusercontent.com/40651991/49693049-89399880-fbac-11e8-84cf-c8866636f67a.png)

### 動作確認

Composer がインストールされたことを確認しましょう。 新しくコマンドプロンプトを立ち上げて、下図のように composer -V コマンドを実行します。 インストールされている Composer のバージョンを表示するコマンドです。 下図のように結果が表示されればOKです。

![php-composer-windows-install-9](https://user-images.githubusercontent.com/40651991/49693054-ae2e0b80-fbac-11e8-9b86-514d2c1b4b1a.png)


<a id="phploy"></a>
## PHPloyのインストール
参考URL → https://github.com/banago/PHPloy/blob/master/readme.md

### ターミナル（コマンドプロンプト）でグローバルにPHPloyをインストール 
`composer global require "banago/phploy"`

### 使用方法
- `phploy --init`を実行して`phploy.ini`ファイルを作成するか、手動でファイルを作成します。
- `phploy`をターミナル（コマンドプロンプト）で実行します。

## phploy.ini
`phploy.ini`ファイルは、プロジェクトのルートディレクトリに配置する必要があります。
使用可能なすべてのオプションについては、以下のサンプルを確認してください。
```ini
; This is a sample deploy.ini file. You can specify as many
; servers as you need and use normal or quickmode configuration.
;
; NOTE: If a value in the .ini file contains any non-alphanumeric 
; characters it needs to be enclosed in double-quotes (").

[staging]
    scheme = sftp
    user = example
    ; When connecting via SFTP, you can opt for password-based authentication:
    pass = password
    ; Or private key-based authentication:
    privkey = 'path/to/or/contents/of/privatekey'
    host = staging-example.com
    path = /path/to/installation
    port = 22
    ; You can specify a branch to deploy from
    branch = develop
    ; File permission set on the uploaded files/directories
    permissions = 0700
    ; File permissions set on newly created directories
    directoryPerm = 0775
    ; Deploy only this directory as base directory
    base = 'directory-name/'
    ; Files that should be ignored and not uploaded to your server, but still tracked in your repository
    exclude[] = 'src/*.scss'
    exclude[] = '*.ini'
    ; Files that are ignored by Git, but you want to send the the server
    include[] = 'js/scripts.min.js'
    include[] = 'directory-name/'
    ; conditional include - if source file has changed, inclue file
    include[] = 'css/style.min.css:src/style.css' 
    ; Directories that should be copied after deploy, from->to
    copy[] = 'public->www'
    ; Directories that should be purged after deploy
    purge[] = "cache/"
    ; Pre- and Post-deploy hooks
    ; Use "DQOUTE" inside your double-quoted strings to insert a literal double quote
    ; Use 'QUOTE' inside your qouted strings to insert a literal quote
    ; For example pre-deploy[] = 'echo "that'QUOTE's nice"' to get a literal "that's".
    ; That workaround is based on http://php.net/manual/de/function.parse-ini-file.php#70847
    pre-deploy[] = "wget http://staging-example.com/pre-deploy/test.php --spider --quiet"
    post-deploy[] = "wget http://staging-example.com/post-deploy/test.php --spider --quiet"
    ; Works only via SSH2 connection
    pre-deploy-remote[] = "touch .maintenance"
    post-deploy-remote[] = "mv cache cache2"
    post-deploy-remote[] = "rm .maintenance"

[production]
    quickmode = ftp://example:password@production-example.com:21/path/to/installation
    passive = true
    ssl = false
    ; You can specify a branch to deploy from
    branch = master
    ; File permission set on the uploaded files/directories
    permissions = 0774
    ; File permissions set on newly created directories
    directoryPerm = 0755
    ; Files that should be ignored and not uploaded to your server, but still tracked in your repository
    exclude[] = 'libs/*'
    exclude[] = 'config/*'
    exclude[] = 'src/*.scss'
    ; Files that are ignored by Git, but you want to send the the server
    include[] = 'js/scripts.min.js'
    include[] = 'js/style.min.css'
    include[] = 'directory-name/'
    purge[] = "cache/" 
    pre-deploy[] = "wget http://staging-example.com/pre-deploy/test.php --spider --quiet"
    post-deploy[] = "wget http://staging-example.com/post-deploy/test.php --spider --quiet"
```

作成済みの設定ファイルはNASに格納してあります。
```
■WEB-New
\\WEB-New\Public\田中誠\PHPloy
```
1. NASにあるPHPloyの設定ファイル `xxxxx.phploy.ini` をローカルにコピー
2. ローカルにコピーした `xxxx.phploy.ini` をシンボリックリンク元として選択
3. シンボリックリンクを貼りたい場所に移動し、シンボリックリンクを作成
4. `xxxx.phploy.ini` を`phploy.ini` にリネーム
※新規で設定ファイルを作る場合、作成後にNASに格納して下さい

### デプロイの実行
`phploy -s servername`  
例)`phploy -s production`

### デプロイの確認
サーバーに`.revision`のファイルが生成されていればOKです。  
`.revision`の中にはコミットハッシュが書き込まれています。