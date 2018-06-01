## EC2インスタンス
* Linuxへvolumeの追加手順
### 1. 新規volumeの追加

  1-1. EC2インスタンスを作成後EBS>ボリュームを作成

  1-2. 以下のコマンドにてファイルシステムを作成

`$ sudo mkfs -t ext4 /dev/xvdf`

  1-3. 以下のコマンドにてマウントポイントを作成

`$ sudo mkdir /data`

  1-4. 以下のコマンドにてボリュームをマウント

`$ sudo mount /dev/xvdf /data`

  1-5. 自動マウント設定

`$ sudo vi /etc/fstab`

　　以下を追記

    /dev/xvdf   /data       ext4    defaults        1   1

### 2. ルートボリュームの拡張
 
  2-1. EC2インスタンスを作成後EBS>ボリュームを選択し、対象のボリュームを右クリックメニューより「ボリュームの変更」をクリック

  2-2. 任意のサイズにディスクサイズを変更し「変更」ボタンをクリック

  2-3. 対象のEC2インスタンスへSSHで接続

  2-4. 以下のコマンドにてディスクが拡張されていることを確認

`$ sudo fdisk -l`

`$ sudo df -h`

  2-5. 以下のコマンドにてパーティションを拡張

`$ sudo growpart /dev/xvda 1`

  2-6. 以下のコマンドにてファイルシステムを拡張

`$ sudo resize2fs /dev/xvda1`

`$ sudo df -h`

## Lambda
### 1. Lambdaを使ってEC2インスタンスの起動と停止

Lambda関数を作成し以下のPythonにて起動と停止が可能

Pythonでのコードは以下のリンクを参照

https://github.com/mitsuaki0717/shino-repo/blob/master/EC2-Start

https://github.com/mitsuaki0717/shino-repo/blob/master/EC2-Stop

スケジュールはCloudWatchにて実行する

CloudWatchにてルールを作成しLambdaのトリガーに設定する。

cronの設定方法は以下

「分 時 日 月 曜日 年」の順で記載

時間はUTC標準時間となる為9時間引いた時間を記載する。

`30 0 ? * MON-FRI *`

詳細は以下のURLを確認

https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/events/ScheduledEvents.html

## ELB

  1-1. ターゲットグループの作成

  以下の赤枠を設定し保存

![](https://user-images.githubusercontent.com/24668632/40639237-db4e04c6-634a-11e8-83df-791194d91572.png)

  2-1. ELBの作成

  [ロードバランサの作成]>[Application Load Balancer]>[作成]

  以下の赤枠を設定し[次の手順:セキュリティ設定の構成]をクリック

  ※サブネットは最低2つ選択すること

![](https://user-images.githubusercontent.com/24668632/40639807-e185af94-634d-11e8-8b9f-28cb134dea5f.png)

証明書を登録する場合

以下の項目を入力する

ACMに登録済みの場合、[ACM から証明書を選択する (推奨)]を選択

自己証明書を登録する場合、[IAM に証明書をアップロードする]を選択

![](https://user-images.githubusercontent.com/24668632/40693437-574b2840-63f2-11e8-93e1-98ef426b4f9f.png)

### Auto Scaling

  1-1. 起動設定の作成

[EC2]>[AUTO ACALING]>[起動設定]をクリック

スケーリングさせる対象のインスタンスタイプを選択する。

マイAMIからカスタムイメージを選択する

![](https://user-images.githubusercontent.com/24668632/40829649-09edf5b8-65bf-11e8-83c7-21b9dd7fb49a.png)
![](https://user-images.githubusercontent.com/24668632/40829888-d0d7d752-65bf-11e8-9beb-a15a35e33ff2.png)
![](https://user-images.githubusercontent.com/24668632/40830060-445a7c98-65c0-11e8-9e46-8dcf793656bd.png)

  1-2. AutoScalingグループの作成

![](https://user-images.githubusercontent.com/24668632/40830596-cd8b41cc-65c1-11e8-8a59-09a8c8483e1b.png)

ライフサイクルフックの作成
![](https://user-images.githubusercontent.com/24668632/40831087-0264e1c2-65c3-11e8-93b9-cae191b6dc66.png)

### Route53

  以下のURLを参考にドメインの取得と証明書の発行

https://qiita.com/sk565/items/2da1fc0c5fc676f54994

### 自己証明書作成

`$ sudo yum list installed | grep httpd`

`$ sudo yum list available | grep ssl`

`$ sudo yum install mod_ssl.x86_64 openssl`

`$ ls -l /etc/httpd/modules/ | grep ssl`

`$ cat /etc/httpd/conf.modules.d/00-ssl.conf`

`$ sudo openssl genrsa -out ca.key 2048`

`$ sudo openssl req -new -key ca.key -out ca.csr`

Country Name (2 letter code) [XX]:JP

State or Province Name (full name) []:Tokyo

Locality Name (eg, city) [Default City]:Nakano-ku

Organization Name (eg, company) [Default Company Ltd]:shinohara

Organizational Unit Name (eg, section) []:

Common Name (eg, your name or your server's hostname) []:compute.amazonaws.com

Email Address []:localhost@test.com

Please enter the following 'extra' attributes

to be sent with your certificate request

A challenge password []:

An optional company name []:

`$ sudo openssl x509 -req -days 365 -in ca.csr -signkey ca.key -out ca.crt`

`$ sudo cp -p ca.crt /etc/pki/tls/certs/`

`$ sudo cp -p ca.key /etc/pki/tls/private/`

`$ sudo cp -p ca.csr /etc/pki/tls/private/`

`$ sudo restorecon -RvF /etc/pki/`

`$ sudo vi /etc/httpd/conf.d/ssl.conf`

Listen 443

<VirtualHost *:443>

    SSLEngine on

    SSLCertificateFile /etc/pki/tls/certs/ca.crt

    SSLCertificateKeyFile /etc/pki/tls/private/ca.key

    <Directory /home/vagrant/www/public>

        AllowOverride All

    </Directory>

    DocumentRoot /var/www/html

    ServerName www.myserver.test

</VirtualHost>

`$ sudo vi /etc/httpd/conf.modules.d/00-rewrite.conf`

<IfModule mod_rewrite.c>

  RewriteEngine On

  RewriteCond %{HTTPS} off

  RewriteCond %{HTTP_HOST} www.myserver.test

  RewriteCond %{REQUEST_URI} ^/redmine/.*$ [OR]

  RewriteCond %{REQUEST_URI} ^/jenkins/.*$

  RewriteRule ^.*$ https://%{HTTP_HOST}%{REQUEST_URI} [R,L]

</IfModule>


`$ sudo service httpd configtest`

`$ sudo systemctl restart httpd`

`$ sudo systemctl enavle httpd`

### DataPipeline
### Strage Gateway
### CloudFront