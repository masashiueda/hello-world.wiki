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
`git config --global alias.graph "log --graph --date-order --all --pretty=format:'%h %Cred%d %Cgreen%ad %Cblue%cn %Creset%s' --date=short"`  
と打つと、以降、 git graph　と打てばちょっとグラフィカルに見やすく表示してくれます。

# # git add ファイル名
対象のファイルをコミット用にStagingします。これで、Gitがバージョン管理対象ファイルとして認知してくれます。  
git add .　で、カレントディレクトリのすべてをStagingしてくれます。  

# # git commit
Stagingされているすべてのファイルの変更をコミットします。ようするに、１バージョン増えます。  

# # git clone urlなど
カレントディレクトリに、リモートディレクトリをコピーしてきます。  
.gitディレクトリもとってくるので、git initされている状態ですね。  
このとき、リモートリポジトリには別名が与えられ、通常は”origin”という名で自動的に登録されます。
## ## git remote
リモートリポジトリを表示します。

# # git branch
ブランチを操作します。
git branch xxx  現在のブランチから新たなブランチxxxを切ります  
git branch --set-upstream-to=origin/xxx xxx  リモートリポジトリ（origin）のブランチxxxを、ローカルのブランチxxxが追跡するようにします  
　これは、Master以外のリモートのブランチを追跡する際に使います
git branch -d xxx　xxxブランチを消します

# # git checkout　ブランチ名
ブランチを移動します。  

# # git merge yyy
yyyブランチの変更内容を、カレントブランチに取り込み（マージ）ます。  
この時、`git merge --no-ff yyy`と--no-ffオプションをつけると、fast-forwardが無効化され、かならずマージコミットが行われます。  
※オプションがない場合、”可能であればfast-forward”として動き、競合がない場合は直前のコミット資源を指すようにして物理的な置き換えをしなくなり、マージは高速化されます。コミットがない限りマージした形跡が残らないっていう点で注意が必要です。

# # git fetch
追跡しているリモートブランチの変更を一覧します  

# # git pull
追跡しているリモートブランチの変更をローカルに反映します。  
ようするに fetch & merge　の動き。

# # git push
ローカルの変更をリモートリポジトリに反映します。  
ローカルに切ったブランチxxxをＰＵＳＨするためには`git push xxx`とします。



