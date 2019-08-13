# 国会議事録DB CoreServerへのアクセスについて

## 1. Value-Domainへのログイン

https://www.value-domain.com/login.php

ここにアクセス

ユーザー名: `********`

Password: `************`

## 2. CoreServerのコンパネにアクセス

1. ｢コアサーバー (1)｣

    ![](https://i.imgur.com/BS06ioU.png)

    (https://www.value-domain.com/coresv.php)

2. ｢新コントロールパネル｣

    ![](https://i.imgur.com/nDXgBgt.png)

    (https://cp.coreserver.jp/)

## 3. IP登録
1. サイドパネルから｢サイト設定｣

    ![](https://i.imgur.com/Orkfxf9.png)

2. 二列目のサイドパネルから｢ツール/セキュリティ｣

    ![](https://i.imgur.com/KeQAoa7.png)

3. ｢SSH接続IP許可｣

    ![](https://i.imgur.com/thjq1P5.png)

4. 許可

    ![](https://i.imgur.com/xpj9wlE.png)

## 4. SSH接続
クライアントはなんでもいいです｡SSHがまともに使えれば｡
**IP許可してないと繋がりません**

* sshpassインストール済みシェル用コピペ
    `sshpass -p *********** ssh ********@b38.coreserver.jp`
* 通常SSHコマンド用コピペ
    `ssh ********@b38.coreserver.jp`

|Host|b38.coreserver.jp|
|:--|:--|
|User|********|
|Pass|***********|
|Port|22|