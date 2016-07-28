Railsで自動的にポスグレ上に作られたスキーマを紹介します。  
自動生成されるテーブルはいろいろあるのですが、「reserves」というテーブルで翌朝の予約を管理します。  
というかRailsコマンドライン上、「reserves」テーブルのスキーマ以外は意識してませんでしたが、”普通要るでしょ？”というものがセットされてきました。  
psqlはポスグレのコマンドラインインタフェースで、\dと打つとテーブル一覧が、 \d テーブル名と打つと項目定義を参照することができます。  
ちょっと項目説明しましょうか。  
### id
　予約レコードの一意識別キー。シーケンスです。
### visitdate
　訪問日です。基本、翌日ですね。
### registno
　対象者の診察券ナンバーのつもり。予約リクエストに必要。型のcharacter varyingとはようするにString型、VarCharと思ってください。
### birthdate
　対象者の生年月日です。予約リクエストに必要。  
  
以下はpsqlでテーブル設計を参照したものです。

	pi@raspberrypi:~/rails/enetprereserve/db/migrate $ psql -U enet
	psql (9.4.8)
	"help" でヘルプを表示します.
	
	enet=> \d
                  リレーションの一覧
	 スキーマ |         名前         |     型     | 所有者 
	----------+----------------------+------------+--------
	 public   | ar_internal_metadata | テーブル   | enet
	 public   | reserves             | テーブル   | enet
	 public   | reserves_id_seq      | シーケンス | enet
	 public   | schema_migrations    | テーブル   | enet
	(4 行)
	
	enet=> \d reserves
	                                    テーブル "public.reserves"
	     列     |             型              |                        修飾語                         
	------------+-----------------------------+-------------------------------------------------------
	 id         | integer                     | not null default nextval('reserves_id_seq'::regclass)
	 visitdate  | date                        | 
	 registno   | character varying           | 
	 birthdate  | date                        | 
	 created_at | timestamp without time zone | not null
	 updated_at | timestamp without time zone | not null
	インデックス:
	    "reserves_pkey" PRIMARY KEY, btree (id)
	
	enet=> 