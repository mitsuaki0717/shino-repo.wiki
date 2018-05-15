# EC2インスタンス
* Linuxへvolumeの追加手順
### 1. 新規volumeの追加

  1-1. EC2インスタンスを作成後EBS>ボリュームを作成

  1-2. 以下のコマンドにてファイルシステムを作成

    `sudo mkfs -t ext4 /dev/xvdf`

  1-3. 以下のコマンドにてマウントポイントを作成

    `sudo mkdir /data`

  1-4. 以下のコマンドにてボリュームをマウント

    `sudo mount /dev/xvdf /data`

  1-5. 自動マウント設定

    `sudo vi /etc/fstab`

　　以下を追記

    /dev/xvdf   /data       ext4    defaults        1   1

### 2. ルートボリュームの拡張
 