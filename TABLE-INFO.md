## t_conf (議会情報) →だいたい AS a

| COLLUMN_NAME 	| conf_id 	| sys_tp                     	| conf_no 	| diet_tp                     	| conf_tp                    	| conf_seq 	| conf_title     	| conf_info 	| conf_dt 	| reg_dt                 	| item_cnt 	| conf_len       	|
|--------------	|---------	|----------------------------	|---------	|-----------------------------	|----------------------------	|----------	|----------------	|-----------	|---------	|------------------------	|----------	|----------------	|
| DATA_TYPE    	| int     	| text(len<=2)               	| int     	| text(len<=2)                	| text(len<=2)               	| int      	| text(len<=200) 	| text      	| date    	| time without time zone 	| int      	| int            	|
| INFO         	| 議会Id  	| 国会/県議会ID (t_dict参照) 	| 会議No  	| 衆院/参院/合同 (t_dict参照) 	| 本会議/委員会 (t_dict参照) 	| ?        	| タイトル       	|           	| 日付    	| 登録時間               	| 発言数   	| テキスト長さ？ 	|

## t_conf_item (議会発言情報) →大体 AS b
| COLLUMN_NAME | conf_id | conf_item_id | talker_id | content  | reg_dt                 | cont_len | conf_dt |
|--------------|---------|--------------|-----------|----------|------------------------|----------|---------|
| TYPE         | int     | int          | int       | text     | time without time zone | int      | date    |
| INFO         | 会議Id  | 発言Id       | 発言者Id  | 発言内容 | 登録日時               | 発言長さ | 会議日  |


## t_talker (発言者情報) →大体 AS b
| COLLUMN_NAME 	| talker_id 	| sys_tp                     	| conf_id 	| talker_name    	| talker_jname       	| parties       	| position       	| roles                    	| reg_dt                 	|
|--------------	|-----------	|----------------------------	|---------	|----------------	|--------------------	|---------------	|----------------	|--------------------------	|------------------------	|
| TYPE         	| int       	| text(len<=2)               	| int     	| text(len<=50)  	| text(len<=50)      	| text(len<=30) 	| text(len<=50)  	| text(len<=30)            	| time without time zone 	|
| INFO         	| 発言者Id  	| 国会/県議会ID (t_dict参照) 	| 議会Id  	| 発言者名(漢字) 	| 発言者名(ひらがな) 	| 政党          	| 役職名(代表等) 	| 国会上の役職名(参考人等) 	| 登録日                 	|

## t_dict
| 対象    	| ID 	| データ     	|
|---------	|----	|------------	|
| SYS_TP  	| 01 	| 国会       	|
| SYS_TP  	| 02 	| 北海道     	|
| SYS_TP  	| 03 	| 青森       	|
| SYS_TP  	| 04 	| 岩手       	|
| SYS_TP  	| 05 	| 宮城       	|
| SYS_TP  	| 06 	| 秋田       	|
| SYS_TP  	| 07 	| 山形       	|
| SYS_TP  	| 08 	| 福島       	|
| SYS_TP  	| 09 	| 茨城       	|
| SYS_TP  	| 10 	| 栃木       	|
| SYS_TP  	| 11 	| 群馬       	|
| SYS_TP  	| 12 	| 埼玉       	|
| SYS_TP  	| 13 	| 千葉       	|
| SYS_TP  	| 14 	| 東京       	|
| SYS_TP  	| 15 	| 神奈川     	|
| SYS_TP  	| 16 	| 新潟       	|
| SYS_TP  	| 17 	| 富山       	|
| SYS_TP  	| 18 	| 石川       	|
| SYS_TP  	| 19 	| 福井       	|
| SYS_TP  	| 20 	| 山梨       	|
| SYS_TP  	| 21 	| 長野       	|
| SYS_TP  	| 22 	| 岐阜       	|
| SYS_TP  	| 23 	| 静岡       	|
| SYS_TP  	| 24 	| 愛知       	|
| SYS_TP  	| 25 	| 三重       	|
| SYS_TP  	| 26 	| 滋賀       	|
| SYS_TP  	| 27 	| 京都       	|
| SYS_TP  	| 28 	| 大阪       	|
| SYS_TP  	| 29 	| 兵庫       	|
| SYS_TP  	| 30 	| 奈良       	|
| SYS_TP  	| 31 	| 和歌山     	|
| SYS_TP  	| 32 	| 鳥取       	|
| SYS_TP  	| 33 	| 島根       	|
| SYS_TP  	| 34 	| 岡山       	|
| SYS_TP  	| 35 	| 広島       	|
| SYS_TP  	| 36 	| 山口       	|
| SYS_TP  	| 37 	| 徳島       	|
| SYS_TP  	| 38 	| 香川       	|
| SYS_TP  	| 39 	| 愛媛       	|
| SYS_TP  	| 40 	| 高知       	|
| SYS_TP  	| 41 	| 福岡       	|
| SYS_TP  	| 42 	| 佐賀       	|
| SYS_TP  	| 43 	| 長崎       	|
| SYS_TP  	| 44 	| 熊本       	|
| SYS_TP  	| 45 	| 大分       	|
| SYS_TP  	| 46 	| 宮崎       	|
| SYS_TP  	| 47 	| 鹿児島     	|
| SYS_TP  	| 48 	| 沖縄       	|
| DIET_TP 	| 01 	| 衆議院     	|
| DIET_TP 	| 02 	| 参議院     	|
| DIET_TP 	| 03 	| 両院・合同 	|
| CONF_TP 	| 01 	| 本会議     	|
| CONF_TP 	| 02 	| 委員会     	|
| CONF_TP 	| 03 	| 定例会     	|
| CONF_TP 	| 04 	| 臨時会     	|
| CONF_TP 	| 05 	| その他     	|

## t_login_log
ログインログ用
使わない

## t_user
ログインユーザー情報
