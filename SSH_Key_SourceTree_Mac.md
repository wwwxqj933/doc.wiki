# SSH Keyの設定（SourceTree for Mac）

※下記はGitとSource Treeをインストールしていることが前提です。<br>
　まだの場合はインストールして下さい。

- [Git](https://git-scm.com/downloads)
- [Source Tree](https://ja.atlassian.com/software/sourcetree)
<br>

## 1. SSHキーの作成と保存

↓Sourcetreeの歯車アイコン内にある「アカウント」メニューをクリックします。

![01](https://github.com/wwwxqj933/doc/assets/23113375/15022c62-c93b-4b60-a73c-ad0d382d8b1c)

↓追加ボタンをクリックしてアカウント追加をします。

![02](https://github.com/wwwxqj933/doc/assets/23113375/5a60088f-8aa7-4f04-9d58-ac9a5af7417a)

↓必要事項を入力or選択し、「キーを生成」クリックします。

![03](https://github.com/wwwxqj933/doc/assets/23113375/f2223968-b920-4028-a9cf-347bf49a6834)

↓SSHキーの作成画面が表示され、パスフレーズを聞かれますが、<br>
空欄のまま作成ボタンをクリックします。

![04](https://github.com/wwwxqj933/doc/assets/23113375/869770ea-bacf-42dd-a3ab-a78a5f244451)

↓作成したSSHキーのファイル名（公開鍵）が表示されるので、<br>
「クリップボードにコピー」をクリックし、保存ボタンをクリックします。

![05](https://github.com/wwwxqj933/doc/assets/23113375/a142cf9d-cded-45ce-a909-bf7045cff7cc)

↓するとアカウントが追加されたことが確認できます。

![06](https://github.com/wwwxqj933/doc/assets/23113375/f2b5d973-e562-466a-ad4b-a30510e50ef5)


## 2. GitHub側で公開鍵を設定
↓GitHubの管理画面メニュー「SSH and GPG keys」で公開鍵を設定

![01_01](https://github.com/wwwxqj933/doc/assets/23113375/07b997f0-9376-4c07-a3d2-cc2ea824771d)

↓「New SSH key」をクリック

![ssh02](https://user-images.githubusercontent.com/40651991/44956804-b23ef300-af04-11e8-8df0-c236894547ee.png)

↓Titleは任意で入力し、Keyには生成した公開鍵をペーストする。OKなら「Add SSH key」をクリック。

![01_02](https://github.com/wwwxqj933/doc/assets/23113375/79a263fd-9ba6-4855-a442-3982fad9e013)


## 3. キーチェーンに登録

↓ターミナルで下記を実行

![09](https://github.com/wwwxqj933/doc/assets/23113375/f0dc6731-def1-4faf-9fb9-dad9338085c9)

↓「ssh -T git@github.com」を入力

![10](https://github.com/wwwxqj933/doc/assets/23113375/4a7f4e3f-5c56-464e-b6cb-8a099caa4535)

↓「Are yout sure you want continue connecting (yes/no/[fingerprint])?」と聞かれるので、「yes」を入力。

![11](https://github.com/wwwxqj933/doc/assets/23113375/4f3b3821-1761-49d4-80b7-151e94a84e76)

「Hi ユーザー名! You've succesfully authenticated,...」と表示されればOKです。

## 4. パスワード入力
↓適当なリポジトリをクローンしようとするとパスワードが求められるので、<br>
Githubで生成したトークンを入力します。

![07](https://github.com/wwwxqj933/doc/assets/23113375/5204cd74-2953-4684-a3f9-8f2f566ac542)

![08](https://github.com/wwwxqj933/doc/assets/23113375/c2b87862-611c-4081-b9cd-f5e747241bd3)

↓再度、適当なリポジトリをクローンしてみて下さい。<br>
「これはGitリポジトリです」と表示されクローンできるようになります。

![08](https://github.com/wwwxqj933/doc/assets/23113375/c2b87862-611c-4081-b9cd-f5e747241bd3)
