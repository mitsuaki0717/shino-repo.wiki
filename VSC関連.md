●ディスクグループ作成
・新規ディスク有効化
/opt/VRTS/bin/vxdisksetup -i xtremio0_3 (1000GB)
/opt/VRTS/bin/vxdisksetup -i xtremio0_4 (400GB)
/opt/VRTS/bin/vxdisksetup -i xtremio0_5

・新規ディスクグループを作成
/opt/VRTS/bin/vxdg -s init BUKKEN_ORAAREA ORAAREA=xtremio0_3
/opt/VRTS/bin/vxdg -s init BUKKEN_ARCAREA ARCAREA=xtremio0_4

・ボリューム作成
/opt/VRTS/bin/vxassist -g BUKKEN_ORAAREA make vol1 maxsize
/opt/VRTS/bin/vxassist -g BUKKEN_ARCAREA make vol1 400g

・ファイルシステム作成
/opt/VRTS/bin/mkfs -t vxfs /dev/vx/rdsk/BUKKEN_ORAAREA/vol1
/opt/VRTS/bin/mkfs -t vxfs /dev/vx/rdsk/BUKKEN_ARCAREA/vol1

/opt/VRTS/bin/mount -t vxfs /dev/vx/dsk/BUKKEN_ARCAREA/vol1 /mnt

●サービスグループ作成
・サービスグループ登録
/opt/VRTS/bin/hagrp -add sg1
/opt/VRTS/bin/hagrp -modify sg1 SystemList BKNDBN01 0 BKNDBN02 1
/opt/VRTS/bin/hagrp -modify sg1 AutoStartList BKNDBN01

・リソース追加1(NIC)
/opt/VRTS/bin/hares -add sg1_NIC_bond0 NIC sg1
/opt/VRTS/bin/hares -modify sg1_NIC_bond0 Device bond0
/opt/VRTS/bin/hares -modify sg1_NIC_bond0 NetworkHosts "10.2.122.254"
/opt/VRTS/bin/hares -modify sg1_NIC_bond0 Enabled 1

・リソース追加1(vIP)
/opt/VRTS/bin/hares -add sg1_vIP_bond0 IP sg1
/opt/VRTS/bin/hares -modify sg1_vIP_bond0 Device bond0
/opt/VRTS/bin/hares -modify sg1_vIP_bond0 Address "10.2.122.12"
/opt/VRTS/bin/hares -modify sg1_vIP_bond0 NetMask "255.255.255.0"
/opt/VRTS/bin/hares -modify sg1_vIP_bond0 Enabled 1
/opt/VRTS/bin/hares -link sg1_vIP sg1_NIC_bond0

・リソース追加1(shareDisk1)
/opt/VRTS/bin/haconf -makerw
/opt/VRTS/bin/hares -modify sg1_mount_ARCAREA MountPoint "/oraarchive/bukken/arch"
/opt/VRTS/bin/haconf -dump -makero



要検討
サービスグループのオプション
・AutoFailOver
・AutoRestart


●本番
group sg1 (
        SystemList = { BKNDBN01 = 0, BKNDBN02 = 1 }
        AutoStartList = { BKNDBN01 }
        )

        NIC sg1_NIC_bond0 (
                Device = bond0
                NetworkHosts = { "10.2.122.254" }
                )

        IP sg1_vIP_bond0 (
                Device = bond0
                Address = "10.2.122.12"
                NetMask = "255.255.255.0"
                )

        DiskGroup sg1_dg_ORAAREA (
                DiskGroup = BUKKEN_ORAAREA
                StartVolumes = 0
                StopVolumes = 0
                )

        DiskGroup sg1_dg_ARCAREA (
                DiskGroup = BUKKEN_ARCAREA
                StartVolumes = 0
                StopVolumes = 0
                )

        Volume sg1_vol_ORAAREA (
                DiskGroup = BUKKEN_ORAAREA
                Volume = vol1
                )

        Volume sg1_vol_ARCAREA (
                DiskGroup = BUKKEN_ARCAREA
                Volume = vol1
                )

        Mount sg1_mount_ORAAREA (
                MountPoint = "/ora_common/oradata/BKNDB"
                BlockDevice = "/dev/vx/dsk/BUKKEN_ORAAREA/vol1"
                FSType = vxfs
                FsckOpt = "-n"
                )

        Mount sg1_mount_ARCAREA (
                MountPoint = "/oraarchive/bukken/arch"
                BlockDevice = "/dev/vx/dsk/BUKKEN_ARCAREA/vol1"
                FSType = vxfs
                FsckOpt = "-n"
                )

以下を追記
※●の項目は要確認
=======================================
        Netlsnr sg1_Lisner (
                Owner = oracle
                Home = "/u01/app/oracle/product/12.1.0/dbhome_1"
                TnsAdmin = "/u01/app/oracle/product/12.1.0/dbhome_1/network/admin"
                )

        Oracle sg1_Oracle (
                Sid = BKNDB
                Owner = oracle
                Home = "/u01/app/oracle/product/12.1.0/dbhome_1"
                )


        sg1_Lisner requires sg1_Oracle
        sg1_Oracle requires sg1_mount_ORAAREA
        sg1_Oracle requires sg1_mount_ARCAREA
        sg1_Oracle requires sg1_vIP_bond0
=======================================
        sg1_mount_ORAAREA requires sg1_vol_ORAAREA
        sg1_mount_ARCAREA requires sg1_vol_ARCAREA
        sg1_vIP_bond0 requires sg1_NIC_bond0
        sg1_vol_ORAAREA requires sg1_dg_ORAAREA
        sg1_vol_ARCAREA requires sg1_dg_ARCAREA



●ステージング
group sg1 (
        SystemList = { STGBKNDBN01 = 0, STGBKNDBN02 = 1 }
        AutoStartList = { STGBKNDBN01 }
        )

        NIC sg1_NIC_bond0 (
                Device = bond0
                NetworkHosts = { "10.2.124.254" }
                )

        IP sg1_vIP_bond0 (
                Device = bond0
                Address = "10.2.124.12"
                NetMask = "255.255.255.0"
                )

        sg1_vIP_bond0 requires sg1_NIC_bond0


mkdir -p /oraarchive/bukken/arch
chown oracle.oinstall -R /oraarchive
mkdir -p /ora_common/oradata/BKNDB
chown oracle.oinstall -R /ora_common/oradata

ディスク /dev/sda: 897.0 GB, 896998047744 バイト
ディスク /dev/sde: 1099.5 GB, 1099511627776 バイト
ディスク /dev/sdq: 1099.5 GB, 1099511627776 バイト
ディスク /dev/sdw: 1099.5 GB, 1099511627776 バイト
ディスク /dev/sdk: 1099.5 GB, 1099511627776 バイト
ディスク /dev/sdf: 429.5 GB, 429496729600 バイト
ディスク /dev/sdl: 429.5 GB, 429496729600 バイト
ディスク /dev/sdr: 429.5 GB, 429496729600 バイト
ディスク /dev/sdx: 429.5 GB, 429496729600 バイト
ディスク /dev/sdg: 214.7 GB, 214748364800 バイト
ディスク /dev/sdm: 214.7 GB, 214748364800 バイト
ディスク /dev/sdy: 214.7 GB, 214748364800 バイト
ディスク /dev/sds: 214.7 GB, 214748364800 バイト

/opt/VRTS/bin/hagrp -switch sg1 -to BKNDBN02
/opt/VRTS/bin/hagrp -switch sg1 -to BKNDBN01

/opt/VRTS/bin/hastatus -sum

サービスグループのフリーズ
/opt/VRTS/bin/haconf -makerw
/opt/VRTS/bin/hagrp -freeze sg1 -persistent
/opt/VRTS/bin/haconf -dump -makero

サービスグループのアンフリーズ
/opt/VRTS/bin/haconf -makerw
/opt/VRTS/bin/hagrp -unfreeze sg1 -persistent
/opt/VRTS/bin/haconf -dump -makero

=======================
=   main.cf変更手順   =
=======================
1.VCSを停止
※oracleのインスタンスが停止状態でディスクを切り離してもいい状態であることを確認する。
/opt/VRTS/bin/hastop -all
2.メインコンフィグのバックアップ
cp /etc/VRTSvcs/conf/config/main.cf /var/tmp/main.cf_bk
3.コンフィグの編集
cd /etc/VRTSvcs/conf/config
vi main.cf
コンフィグを編集
4.構文チェック
※構文に問題がない場合は何も出力されない
/opt/VRTS/bin/hacf -verify .
5.VCSの起動
node1、node2の順番で以下のコマンドを実施
/opt/VRTS/bin/hastart


main.cfに以下を追記
※●の項目は要確認
=======================================
        Netlsnr sg1_Lisner (
                Owner = oracle
                Home = "/u01/app/oracle/product/12.1.0/dbhome_1"
                TnsAdmin = "/u01/app/oracle/product/12.1.0/dbhome_1/network/admin"
                )

        Oracle sg1_Oracle (
                Sid = BKNDB
                Owner = oracle
                Home = "/u01/app/oracle/product/12.1.0/dbhome_1"
                )

※構文エラーの為不可
VCS WARNING V-16-1-12128 Resource sg1_NIC_bond0 is None and must not have children
VCS ERROR V-16-1-12095 Aborting hacf: errors encountered

        sg1_Lisner requires sg1_Oracle
        sg1_Oracle requires sg1_vIP_bond0
        sg1_vIP_bond0 requires sg1_NIC_bond0
        sg1_NIC_bond0 requires sg1_mount_ORAAREA
        sg1_NIC_bond0 requires sg1_mount_ARCAREA
        sg1_mount_ORAAREA requires sg1_vol_ORAAREA
        sg1_mount_ARCAREA requires sg1_vol_ARCAREA
        sg1_vol_ORAAREA requires sg1_dg_ORAAREA
        sg1_vol_ARCAREA requires sg1_dg_ARCAREA


リソースの依存関係を変更
        sg1_Oracle requires sg1_Lisner
        sg1_Lisner requires sg1_mount_ORAAREA
        sg1_Lisner requires sg1_mount_ARCAREA
        sg1_mount_ORAAREA requires sg1_vol_ORAAREA
        sg1_mount_ARCAREA requires sg1_vol_ARCAREA
        sg1_vol_ORAAREA requires sg1_dg_ORAAREA
        sg1_vol_ARCAREA requires sg1_dg_ARCAREA
        sg1_dg_ORAAREA requires sg1_vIP_bond0
        sg1_dg_ARCAREA requires sg1_vIP_bond0
        sg1_vIP_bond0 requires sg1_NIC_bond0



=======================================

========================
=   設定変更後の確認   =
========================
1.コマンドでのフェイルオーバー
/opt/VRTS/bin/hagrp -switch sg1 -to BKNDBN02
状態を確認
/opt/VRTS/bin/hastatus -sum
ローカルから接続確認(vIPへ)

2.node2を再起動(BKNDBN02)
shutdown -r now
node1にサービスグループが移動することを確認
/opt/VRTS/bin/hastatus -sum

3.node1を再起動(BKNDBN01)
shutdown -r now
node2にサービスグループが移動することを確認
/opt/VRTS/bin/hastatus -sum

4.コマンドでのフェイルバック
/opt/VRTS/bin/hagrp -switch sg1 -to BKNDBN01
状態を確認
/opt/VRTS/bin/hastatus -sum
ローカルから接続確認(vIPへ)

※フラグクリア
サービスグループ内のリソースの障害フラグをリセットする
/opt/VRTSvcs/bin/hares -clear <リソース名> -sys <システム名>
/opt/VRTSvcs/bin/hares -clear sg1_Lisner -sys BKNDBN01

※VCSにOracleを組み込む際の注意点
プライマリとセカンダリの構成を合わせるためoracleのインストールディレクトリ
をプライマリからセカンダリにコピーすること。

プライマリサーバのインストールディレクトリを圧縮しセカンダリサーバへ
コピーする。
その後圧縮したファイルをセカンダリのインストールディレクトリに解凍して置き換える。

cd /var/tmp
tar cfvz oracle_archive.tar.gz /u01/app
scp oracle_archive.tar.gz root@10.2.124.11:/var/tmp

cd /var/tmp
ll
mv oracle_archive.tar.gz /u01
cd /u01
mv app app_bk
tar zxvf oracle_archive.tar.gz
cd /u01/u01
ll
mv app /u01/


