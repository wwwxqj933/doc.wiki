# SSH Keyの設定（SourceTree for Mac）

※下記はGitとSource Treeをインストールしていることが前提です。<br>
　まだの場合はインストールして下さい。

- [Git](https://git-scm.com/downloads)
- [Source Tree](https://ja.atlassian.com/software/sourcetree)
<br>

## 1. SSHキーの作成と保存

↓歯車アイコン内の「アカウント」メニューをクリック

![01](https://github.com/wwwxqj933/doc/assets/23113375/15022c62-c93b-4b60-a73c-ad0d382d8b1c)

↓追加ボタンをクリックしてアカウント追加をします。

![02](https://github.com/wwwxqj933/doc/assets/23113375/d5a5476c-c114-4951-ad3b-0a094862f2e8)

↓必要事項を入力or選択し、「キーを生成」クリック。

![03](https://github.com/wwwxqj933/doc/assets/23113375/c9b052d6-318f-4675-982a-5ec6e05d134e)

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

