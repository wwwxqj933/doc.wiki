# SSH Keyの設定（Git Bash for Mac/Windows）

※下記はGitとSource Treeをインストールしていることが前提です。<br>
　まだの場合はインストールして下さい。

- [Git](https://git-scm.com/downloads)
- [Source Tree](https://ja.atlassian.com/software/sourcetree)
<br>

## 1. SSHキーの作成
Git Bashで下図のように入力し鍵を生成（秘密鍵・公開鍵）<br>
ssh-keygen -t rsa -C "メールアドレス"

![01](https://user-images.githubusercontent.com/40651991/45621777-82731c00-babc-11e8-9ec1-0a0014b1423a.png)

完了すると、下図のように「id_rsa」「id_rsa.pub」「known_hosts」が生成される

![02](https://user-images.githubusercontent.com/40651991/45621687-260ffc80-babc-11e8-8275-2cfa1c0298b9.png)


## 2. GitHub側で公開鍵を設定
↓GitHubの管理画面メニュー「SSH and GPG keys」で公開鍵を設定

![bbb](https://user-images.githubusercontent.com/40651991/45035701-94ed5e80-b095-11e8-91b1-8717062e3a81.png)

↓「New SSH key」をクリック

![ssh02](https://user-images.githubusercontent.com/40651991/44956804-b23ef300-af04-11e8-8df0-c236894547ee.png)

↓Titleは任意で入力し、Keyには生成した公開鍵をペーストする。OKなら「Add SSH key」をクリック。

![_r2_c2](https://user-images.githubusercontent.com/40651991/45035541-30ca9a80-b095-11e8-8947-02abbf727c77.png)


## 3. Source Treeで鍵を設定
Git Bashで下記を作成する場合は、Source Tree側で下図のように「OpenSSH」に設定する

![03](https://user-images.githubusercontent.com/40651991/45622036-a4b96980-babd-11e8-8653-9354a89e7e5d.png)

## ※Source Treeで毎回SSH Keyについて聞かれる場合
「ツール」→「オプション」→「全般」タブで鍵までのパスを指定する

![sshkey](https://user-images.githubusercontent.com/40651991/45622464-09c18f00-babf-11e8-96de-c3977c7efd0a.png)
