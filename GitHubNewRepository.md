# リポジトリの作成と設定

## 1.リポジトリ作成
![99](https://user-images.githubusercontent.com/40651991/70497793-b6ba7880-1b57-11ea-859c-537cd3b2e3a3.png)

## 2. coderチームに書き込み権限を設定
左メニューの `Collaborators & teams` に遷移し下図のように設定<br><br>
![002](https://user-images.githubusercontent.com/40651991/70498023-714a7b00-1b58-11ea-95cb-3c39587c6d88.png)

## 3. SourceTreeから空コミット（first commit）&プッシュ
1. 空コミット（first commit）
    - コマンド `git commit --allow-empty -m "first commit"` を実行  
カスタム操作用のbatファイル → [first-commit.zip](https://github.com/Jpc-ltd/doc/files/3943377/first-commit.zip)

1. 上記の空コミット（first commit）をプッシュ

## 4. プロテクトするブランチを設定
左メニューの `Branches` に遷移し下図のように設定<br><br>
![003_04](https://user-images.githubusercontent.com/40651991/70499824-562e3a00-1b5d-11ea-9a21-ae11948baa7c.png)

## 5. ラベルを作成
![label](https://user-images.githubusercontent.com/40651991/70497708-5e837680-1b57-11ea-86c2-839d71957316.png)
ラベルの設定は下記を参照下さい↓  
https://github.com/Jpc-ltd/doc/wiki/GitHubLabel

## 6. GitHubとSlackを連携してSlackに通知する設定
Slackのチャンネル `_github-notification` に下記コマンドを1行ずつ送信<br>
※ `リポジトリ名` は適宜変更
```
/github subscribe Jpc-ltd/リポジトリ名
```
```
/github subscribe Jpc-ltd/リポジトリ名 comments
```
```
/github subscribe Jpc-ltd/リポジトリ名 reviews
```