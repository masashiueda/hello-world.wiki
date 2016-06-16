# # git init
カレントディレクトリをバージョン管理対象にする
.gitという隠しフォルダができます。中身を見ると、Gitの管理情報が詰まっているのがわかります

# # git status
バージョン管理の概況がわかります。
Gitが関知しないファイルの有無、コミットしていないファイルの有無とか、いろいろわかります

# # git log
コミットやブランチなどのログを追えます
次ページがある場合はスペースを押すと送れます。終わるときはQでquitしてください
## ## ヒストリを見やすく
git config --global alias.graph "log --graph --date-order --all --pretty=format:'%h %Cred%d %Cgreen%ad %Cblue%cn %Creset%s' --date=short"
と打つと、以降、 git graph　と打てばちょっとグラフィカルに見やすく表示してくれます。

# # git add ファイル名
対象のファイルをコミット用にStagingします。これで、Gitがバージョン管理対象ファイルとして認知してくれます。
git add .　で、カレントディレクトリのすべてをStagingしてくれます。

# # git commit
Stagingされているすべてのファイルの変更をコミットします。ようするに、１バージョン増えます。

# # git clone urlなど
カレントディレクトリに、リモートディレクトリをコピーしてきます。
.gitディレクトリもとってくるので、git initされている状態ですね。

# # git branch

# # git checkout

# # git fetch

# # git pull

# # git push




