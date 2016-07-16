Rails使ったら、必要最小限のものが実に３コマンドくらいで出来上がりました。  
細かい解説はまた後日。。。
## コマンド１
> rails g scaffold reserve visitdate:date registno:string birthdate:date  

えっと、これだけで診察日、診察券番号、生年月日のエントリを入出力するViewとControllerが自動的に作られます。  
## コマンド２
> rake db:migrate

これだけで、ポスグレにテーブルが作られました  
## コマンド３  
> rails s -b 0.0.0.0  

WEBサーバーを起動します。  
で、できたのがこれ。  
[登録画面のキャプチャ](https://drive.google.com/open?id=0B0BpFo08vx6KNkxTNFJjQ2JzMW8)  
まあ、ここにいたるまでrailsを5.0.0にあげたりうまくポスグレにつながらないとか、HTTPS化しようとして成し遂げられていないとかあって、環境整備に３時間くらいかかってしまったのですが、モノづくりのベースライン、くらいのものはもう、自動的にできてしまうんだなって思いました。