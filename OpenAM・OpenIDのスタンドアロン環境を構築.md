環境
OS:CentOS7.4
Hostname:test-Cent.test.com

●FQDNを設定
hostnamectl set-hostname test-Cent.test.com
# vi /etc/sysconfig/network
HOSTNAME=test-Cent.test.com

●openamユーザーの作成
# useradd -s /sbin/nologin openam

●Openjdkをインストール
# yum install java-1.8.0-openjdk

●tomcatのインストール
# yum install wget
# wget http://ftp.riken.jp/net/apache/tomcat/tomcat-8/v8.0.47/bin/apache-tomcat-8.0.47.zip
# unzip apache-tomcat-8.0.47.zip -d /opt
# ln -s /opt/apache-tomcat-8.0.47 /opt/tomcat
# vi /etc/security/limits.conf
以下を追記
openam soft nofile 65536
openam hard nofile 131072
# yum install httpd mod_ssl
# vi /etc/httpd/conf.d/openam.conf
以下を追記 
Proxypass / ajp://localhost:8009/
# systemctl enable httpd
# systemctl restart httpd

●OpenAMをダウンロード&デプロイ
# wget http://download.forgerock.org/downloads/openam/OpenAM-14.0.0-SNAPSHOT_20161122.war -O /opt/tomcat/webapps/openam.war

# vi /opt/tomcat/bin/setenv.sh
以下を追記
#!/bin/sh

JAVA_OPTS="-server -Xmx1024m"

export JAVA_OPTS

# chown -R openam. /opt/tomcat/
# chmod +x /opt/tomcat/bin/*.sh

●tomcatを起動
# sudo -u openam /opt/tomcat/bin/startup.sh


参考URL
https://qiita.com/advent-calendar/2016/openam-alone