# pythonでwebスクレイピングするまで1
最終的にはpythonから任意のwebページを好きに動かすことを目標に、いろいろ作って寄り道して遊びつつやっていきます。
## スクレイピングまでの段取り
上岡さんが示した通り、なんらかでhtmlソースを取ってきて、beautifulsoupに突っ込み、beautifulsoupのapiを使ってごにょごにょしていけばよさそうです。  
[上岡さんソースGitHub](https://github.com/shushi-PMH/ARFOH/blob/master/enet_handler.py)  
[参考Qiita記事](http://qiita.com/itkr/items/513318a9b5b92bd56185)

さて、何気なく言った、'htmlソースを取ってきて'から寄り道してみましょう。
beautifulsoup研究はこの次に。
pythonは2.x系で。前置きはこれくらい。
## pythonで任意のwebページのhtmlソースを取ってくる
pythonのhttpクライアントモジュールはいくつかあって、ざっと調べた限りでは

+ httplib
+ urllib
+ requests

を使う方法があるみたい。  
[参考はてぶ](http://orangain.hatenablog.com/entry/scraping-in-python)  
いろいろあるならば、なるべくシンプルなコードで使え、便利なメソッドを備えてるやつ、つまりあとあと楽そうなものを確かめたいじゃないですか。ので、調べながら以下を観点にコードを書いてみることにしました。

+ httpアクセスまでの楽さ、手順の短さ
+ 取得したデータの整形などの取り回しやすさ
+ 本当はGET、POSTなどの楽さも見るべきか？？

こんな感じです。   
`test_urllib.py`

    # -*- coding: utf-8 -*-
    import urllib2
    
    request = urllib2.Request('http://www.yahoo.co.jp/')
    response = urllib2.urlopen(request)
    html = response.read()
    
    print html     

`test_requests.py`

    # -*- coding: utf-8 -*-
    
    import requests
    
    response = requests.get('http://www.yahoo.co.jp/')
    html = response.text
    
    print html

まあ、単純な世界では差はない。   
で、また触れていないhttplibはどうかと調べていたら、これはPythonのHttpクライアントの中でも最も基底クラスのような位置づけで、urllibはhttplibを呼び出しているし、そもそもhttplibの直接使用は進められていない点、requestsはurllibよりも高いレベルという位置づけっていうことが[pythonドキュメント](http://docs.python.jp/2/library/httplib.html)に書いてあるのを見つけたので、上記では差が見えないつつも、このあとはrequestsを使っていくことにします。　　
というわけで、次回はこれらhttpクライアントよりもさらに上位レベルである、mechanizeなどのブラウザエミュレーションとかを見て行ったりしてみます。