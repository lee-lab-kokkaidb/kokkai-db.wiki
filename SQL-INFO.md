## t_conf (議会情報)

| COLLUMN_NAME | conf_id | sys_tp       | conf_no | diet_tp      | conf_tp      | conf_seq | conf_title     | conf_info | conf_dt | reg_dt                 | item_cnt | conf_len |
|--------------|---------|--------------|---------|--------------|--------------|----------|----------------|-----------|---------|------------------------|----------|----------|
| DATA_TYPE    | int     | text(len<=2) | int     | text(len<=2) | text(len<=2) | int      | text(len<=200) | text      | date    | time without time zone | int      | int      |
| INFO         | 議会Id  | ?            | 会議No  | ?            | ?            | ?        | タイトル       |           | 日付    | 登録時間               | 発言数   | ？       |

## t_conf_item (議会発言情報)
| COLLUMN_NAME | conf_id | conf_item_id | talker_id | content  | reg_dt                 | cont_len | conf_dt |
|--------------|---------|--------------|-----------|----------|------------------------|----------|---------|
| TYPE         | int     | int          | int       | text     | time without time zone | int      | date    |
| INFO         | 会議Id  | 発言Id       | 発言者Id  | 発言内容 | 登録日時               | 発言長さ | 会議日  |

## t_dict
ソート用？不明

## t_login_log
ログインログ用
使わない

## t_talker (発言者情報)
| COLLUMN_NAME | talker_id | sys_tp       | conf_id | talker_name    | talker_jname       | parties       | position       | roles                    | reg_dt                 |
|--------------|-----------|--------------|---------|----------------|--------------------|---------------|----------------|--------------------------|------------------------|
| TYPE         | int       | text(len<=2) | int     | text(len<=50)  | text(len<=50)      | text(len<=30) | text(len<=50)  | text(len<=30)            | time without time zone |
| INFO         | 発言者Id  | ?            | 議会Id  | 発言者名(漢字) | 発言者名(ひらがな) | 政党          | 役職名(代表等) | 国会上の役職名(参考人等) | 登録日                 |

## t_user
ログインユーザー情報