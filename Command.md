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
- Source Tree差分抽出（Windows版） → [export_diff_zip.bat](https://gist.github.com/wwwxqj933/eb6d9daf3234ecdaa0f36d618d124f2e/archive/719a046611abfc26a148cedd8818e6b505e15bc0.zip)
- Source Tree差分抽出（Mac版） → [export_diff_zip.sh](https://gist.github.com/wwwxqj933/bdedfd0447bc5cc13cb5b4cabc91d1dc/archive/18b765eb91b32ab6bfcffbdbaccb3da30559b68d.zip)
- 空コミット（Windows版） → [empty-commit.bat](https://gist.github.com/wwwxqj933/6d04e397ebd742b30e651f0c0c984637/archive/6625a77fc7ff65f213e0e6122b9695da13e9e1a0.zip)
- 空コミット（Windows版） → [empty-commit.sh](https://gist.github.com/wwwxqj933/9df67006549715199620d1992927dcb2/archive/89f13ac9c8652f932197c7e42d73a65f4bda6985.zip)
- バッファサイズを増やす（Windows版） → [buffersize-up.bat](https://gist.github.com/wwwxqj933/c159531addbda6487c84fc0d4d053979/archive/9ab7b8b240917b98dc0e7699b32a2f2ef77afb51.zip)
- バッファサイズを増やす（Mac版） → [buffersize-up.bat](https://gist.github.com/wwwxqj933/b9c88376851070a64598665d5d955833/archive/75f78b441ce1af9607e1d0ab466525c5be354007.zip)
- .gitignore_globalをホームディレクトリに設定（Windows版） → [gitignore_global.bat](https://gist.github.com/jpc-tanakamakoto/6f5181f3b7c3b75769cab006df8024ac/archive/a4f34b7e278b765c8a4b88cf05c0c1b43b584eeb.zip)
- 作業ディレクトリのバックアップ作成 → [backup.bat](https://gist.github.com/jpc-tanakamakoto/b57dc2a030def79b4fa61afc33af61de/archive/3b6ff018cd1c39fd5cd63e1021c29cf837dcd8f9.zip)
- PHPloy(Production) → [phploy-production.bat](https://gist.github.com/jpc-tanakamakoto/4643f9b603db1e4cd2755b3c23548cdf/archive/469c7b89893ae6aafbc0aefa4ade6550dd219935.zip)
- PHPloy(Staging) → [phploy-staging.bat](https://gist.github.com/jpc-tanakamakoto/f5fd4623e23c364e8434a47f5c65eb1a/archive/31bbd116dd97673d6572b5fac522aa2aa2fb0b72.zip)