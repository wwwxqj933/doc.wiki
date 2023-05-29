# SSH Keyの設定（SourceTree for Windows）

※下記はGitとSource Treeをインストールしていることが前提です。<br>
　まだの場合はインストールして下さい。

- [Git](https://git-scm.com/downloads)
- [Source Tree](https://ja.atlassian.com/software/sourcetree)
<br>

## 1. SSHキーの作成と保存

↓Source Treeの「ツール」メニューから「SSHキーの作成／インポート」を選択

![ssh11](https://user-images.githubusercontent.com/40651991/45033087-72a41280-b08e-11e8-9166-9c9eb377ab20.png)

↓公開鍵と秘密鍵のペアを作る「PuTTY Key Generator」が起動するので「Generate」をクリック<br>
※RSA署名が廃止になった場合は「ECDSA」にチェック

![ssh12](https://user-images.githubusercontent.com/40651991/45033091-73d53f80-b08e-11e8-93e3-209a6a777156.png)

↓Keyの枠内でカーソルを動かすと、マウスの動きに応じて、<br>ランダムなデータを利用し、鍵を生成します

![ssh13](https://user-images.githubusercontent.com/40651991/45033095-76d03000-b08e-11e8-9b7e-f2dc51c452f1.png)

↓鍵は、公開鍵と秘密鍵の2つ1組となります。<br>
[Key passphrase][Confirm passphrase]を任意で入力（パスワードみたいなものです）<br>
公開鍵は「Save public key」で任意の場所に保存します。<br>続いて「Save private key」で秘密鍵を保存します。公開鍵と秘密鍵は同じ場所で良いです。

![20](https://user-images.githubusercontent.com/40651991/45622955-b4867d00-bac0-11e8-8a36-905421aafea3.png)

↓以上で鍵の生成と保存は完了です。<br>公開鍵の名前は一般的な「id_rsa.pub」、秘密鍵は「id_rsa.ppk」としました。

![ssh15](https://user-images.githubusercontent.com/40651991/45033102-7c2d7a80-b08e-11e8-8e7d-f2f236ef2484.png)



## 2. GitHub側で公開鍵を設定
↓GitHubの管理画面メニュー「SSH and GPG keys」で公開鍵を設定

![bbb](https://user-images.githubusercontent.com/40651991/45035701-94ed5e80-b095-11e8-91b1-8717062e3a81.png)

↓「New SSH key」をクリック

![ssh02](https://user-images.githubusercontent.com/40651991/44956804-b23ef300-af04-11e8-8df0-c236894547ee.png)

↓Titleは任意で入力し、Keyには生成した公開鍵をペーストする。OKなら「Add SSH key」をクリック。

![_r2_c2](https://user-images.githubusercontent.com/40651991/45035541-30ca9a80-b095-11e8-8947-02abbf727c77.png)

## ※Source Treeで毎回SSH Keyについて聞かれる場合
「ツール」→「オプション」→「全般」タブで鍵までのパスを指定する

![sshkey](https://user-images.githubusercontent.com/40651991/45622464-09c18f00-babf-11e8-96de-c3977c7efd0a.png)

