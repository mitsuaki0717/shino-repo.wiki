
#### ・Oracleユーザ作成
`# groupadd oinstall`

`# groupadd dba`

`# useradd -g oinstall -G dba oracle`

`# passwd oracle`

/etc/sysctl.confへ以下を追記

fs.file-max = 6815744

kernel.sem = 250 32000 100 128

net.ipv4.ip_local_port_range = 9000 65500

net.core.rmem_default = 262144

net.core.rmem_max = 4194304

net.core.wmem_default = 262144

net.core.wmem_max = 1048576

反映

`# sysctl -p`


/etc/security/limits.confへ以下を追記

oracle           hard    nofile          65536

oracle           hard    nproc           16384

oracle           soft    stack           10240

`# mkdir -p /opt/oracle`

`# chown -R oracle:oinstall /opt/oracle`

`# chmod -R 775 /opt/oracle`

