# コマンドでラベルをセットアップする方法

## はじめに
GitHubのラベルをリポジトリごとに追加・変更するのは非常に手間がかかるので、  
ラベルの一覧をJSONファイルで管理し、コマンド一つで指定のリポジトリに反映する方法に紹介します。

## 1.「github-label-setup」のインストール
`github-label-setup` を使用します。  
  
<a href="https://github.com/azu/github-label-setup" target="_blank"><img src="https://user-images.githubusercontent.com/40651991/188291647-f23b7b74-e62e-4bd5-b821-2115799d4e31.png" alt="" width="500"></a>  
  
次のコマンドでインストールしてください。  
※インストールは初回のみOK  
```
$ npm install @azu/github-label-setup -g
```

## 2.Githubのアクセストークンの作成
以下のURLからアクセストークンを作成します。  
<a href="https://github.com/settings/tokens" target="_blank">https://github.com/settings/tokens</a>  
  
`repo` スコープにチェックを入れてください。  
  
![01](https://user-images.githubusercontent.com/40651991/188271484-af39a4eb-e942-4514-b199-f8c6fc64e11f.png)

## 3.ラベル管理用のJSONファイル作成
標準提供の<a href="https://github.com/azu/github-label-setup/blob/master/labels.json" target="_blank">ラベル一覧</a>を参考に `labels.json` を作成し、リポジトリの直下に配置して下さい。  
※JSONのフォーマットファイルは<a href="https://gist.github.com/wwwxqj933/53c526f7f69bd07bf595d9c3f0cb3a0f/archive/2c29dfffbef48429a5265618ebcbcb2bc2e88643.zip" target="_blank">こちら</a>よりダウンロードしてください。


## 4.ファイルのセットアップ
ラベルのセットアップをしたいリポジトリをクローンしたディレクトリに移動します。

```
$ cd <your-repository>
```

実際に変更を加える前にドライラン（ `-d` オプション）で変更内容を確認しておきます。  
`--token` にGitHubアクセストークンの作成で作成したトークンを指定し、 `--labels` にラベル一覧の作成で作成した `lables.json` を指定します。

```
$ github-label-setup -d -A --token <access-token> --labels /path/to/labels.json
  Fetching labels from GitHub
  Changed: the "duplicate" label in the repo is out of date. It will be updated to "duplicate" with color "#ededed" and description "This issue or Pull Request already exists".
  Changed: the "help wanted" label in the repo is out of date. It will be updated to "help wanted" with color "#e99695" and description "Extra attention is needed".
  Missing: the "Priority: Critical" label is missing from the repo. It will be created.
  ...
```

変更内容が期待通りであれば `-d` オプションを外し、実際に変更を加えます。

```
$ github-label-setup -A --token <access-token> --labels /ラベルの格納パス/labels.json
```

ラベルの変更ができたら完了です。  
`labels.json` は削除して大丈夫です。

![スクリーンショット 2023-06-13 18 23 23](https://github.com/wwwxqj933/doc/assets/23113375/270baa53-7d5f-4b06-afa3-5fbb6886781d)