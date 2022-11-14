# リポジトリ作成&設定

## 1.リポジトリ作成
「New」ボタンをクリックで新しいリポジトリを作成します。
  
![01](https://user-images.githubusercontent.com/40651991/188292696-beace8ec-2820-478a-8cd1-f49606048c84.png)
  
![03](https://user-images.githubusercontent.com/40651991/188292811-b4f15528-0d33-40b2-9162-353e0f9c8ba7.png)


## 2.リポジトリの権限設定
「Setting」タブをクリック。 
![01](https://user-images.githubusercontent.com/40651991/188292562-78d0c96e-be75-4496-a94a-bf7b4891e1fe.png)

「Collaborators and teams」をクリック。
![09](https://user-images.githubusercontent.com/40651991/188293153-f031b7fa-20dc-4077-97ec-d4ea87a1610e.png)
  
「Add teams」をクリック。
![10](https://user-images.githubusercontent.com/40651991/188293306-5365a424-8b39-4e7d-a339-3b7a256448c1.png)
  
「coder」と入力すると「Jpc-ltd/coder」が表示されるので選択
![11](https://user-images.githubusercontent.com/40651991/188293485-dae164dc-0760-41b0-944a-d83f8644db94.png)
  
権限は「Write」を選択し、「Add Jpc-ltd/coder to this repository」をクリックで完了です。
![12](https://user-images.githubusercontent.com/40651991/188293408-93094d1a-4207-47c2-812b-082384f3b8a1.png)


## 3.masterブランチ作成
`master` ブランチを作成するため、Sourcetreeで空コミット（コミット：first commit）。  
SourceTreeのカスタムアクションor下記コマンド実行で空コミット。
```
$ git commit --allow-empty -m "first commit"
```
  
![05](https://user-images.githubusercontent.com/40651991/188292967-5a8a2b1f-637f-466e-a79e-506d17aee288.png)
  
`master` ブランチが作成されたらしプッシュします。
  
![06](https://user-images.githubusercontent.com/40651991/188293034-ac1ae920-d5cc-48b6-bdae-71cf2047fa3d.png)
  
![07](https://user-images.githubusercontent.com/40651991/188293087-27e13d90-4eb1-43db-be67-46f6bbcee970.png)


## 4.masterブランチのプロテクションルール設定
「Setting」タブをクリック。 
![01](https://user-images.githubusercontent.com/40651991/188292562-78d0c96e-be75-4496-a94a-bf7b4891e1fe.png)
  
左メニューの「Brances」をクリック。  
![08](https://user-images.githubusercontent.com/40651991/188293152-13d82a8d-fc0b-4ff1-a4f2-7176e1891a39.png)

プロテクションルールを設定します。
![13](https://user-images.githubusercontent.com/40651991/188293759-fc2bd637-9991-4f20-b8ee-9e816b41bf57.png)


## 5.GithubとSlack連携
Slackのチャンネル `_github-notification` に下記コマンドを1行ずつ送信<br>
※ `リポジトリ名` は適宜変更
```
/github subscribe Jpc-ltd/リポジトリ名
/github subscribe Jpc-ltd/リポジトリ名 comments
/github subscribe Jpc-ltd/リポジトリ名 reviews
```