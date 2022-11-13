# Gitコマンド

## ターミナル
**インストール後に改行コードを変換**  
`git config --global autocrlf true`

**.gitignore_globalをホームディレクトリに設定**  
`git config --global core.excludesfile ~/.gitignore_global`

**空コミット**  
`git commit --allow-empty -m "first commit"`<br>
※最初のコミットではない場合は「first commit」を適宜変更すること

**バッファサイズを増やす**  <br>
`git config http.postBuffer 1000000000`

**ワーキングディレクトリのバックアップzipを生成**<br>
`git archive --format=zip HEAD -o backup.zip`

**履歴を削除（リモート）**  <br>
`git push -f origin コミットID:ブランチ名`

**履歴からファイルを削除する**  <br>
`git filter-branch -f --index-filter 'git rm --ignore-unmatch sample.mp4' HEAD`

**強制プッシュ**  <br>
`git push -f origin ブランチ名`<br>

**リポジトリの総サイズを取得**
`git count-objects -vH`

**GitHubとの認証と通信がができているか確認**<br>
`ssh -T git@github.com`

**git ftp(init)**<br>
`git ftp init -s XXXX`

**git ftp(push)**<br>
`git ftp push -s XXXX`
<br>
<br>




## <a id="sourcetree-cmd"></a>Source Treeのカスタム操作コマンド
- Source Tree差分抽出（Windows版） → [export_diff_zip.bat](https://gist.github.com//jpc-tanakamakoto/6bad14fcc0bd598d2d16403f4da64d6e/archive/a0cfe5a79194100d24283d2f814f210fbe2a3fd8.zip)
- Source Tree差分抽出（Mac版） → [export_diff_zip.sh](https://gist.github.com/jpc-tanakamakoto/f6f109645a9d70ed2df386376a8d6d70/archive/0a940d6c7c7ec2def5be9892aa36a3a16b2ed187.zip)
- 空コミット（Windows版） → [empty-commit.bat](https://gist.github.com/jpc-tanakamakoto/1af4ccbc050549d7b09e1884d92c02e6/archive/91e6ce130d78dc5ec993afad77a8dd18e541801b.zip)
- バッファサイズを増やす（Windows版） → [buffersize-up.bat](https://gist.github.com/jpc-tanakamakoto/ccb526bd5bb14ec51787d0fc53f6f038/archive/c68ac2d12ad79900cc55d5b6f3d375f21b5f319f.zip)
- .gitignore_globalをホームディレクトリに設定（Windows版） → [gitignore_global.bat](https://gist.github.com/jpc-tanakamakoto/6f5181f3b7c3b75769cab006df8024ac/archive/a4f34b7e278b765c8a4b88cf05c0c1b43b584eeb.zip)
- 作業ディレクトリのバックアップ作成 → [backup.bat](https://gist.github.com/jpc-tanakamakoto/b57dc2a030def79b4fa61afc33af61de/archive/3b6ff018cd1c39fd5cd63e1021c29cf837dcd8f9.zip)
- PHPloy(Production) → [phploy-production.bat](https://gist.github.com/jpc-tanakamakoto/4643f9b603db1e4cd2755b3c23548cdf/archive/469c7b89893ae6aafbc0aefa4ade6550dd219935.zip)
- PHPloy(Staging) → [phploy-staging.bat](https://gist.github.com/jpc-tanakamakoto/f5fd4623e23c364e8434a47f5c65eb1a/archive/31bbd116dd97673d6572b5fac522aa2aa2fb0b72.zip)