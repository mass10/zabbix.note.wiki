##■はじめに

###環境

- CentOS 6.5  
- ZABBIX AGENT 2.2.2

zabbix_agentd をインストールする手順です。

##■手順

###ZABBIX 公式からリポジトリをインストールします。

    # rpm -ivh http://repo.zabbix.com/zabbix/2.2/rhel/6/x86_64/zabbix-release-2.2-1.el6.noarch.rpm

###zabbix-agent をインストールします。

    # yum install zabbix-agent

###サーバーからのアクセスを許可します。

    # vim /etc/zabbix/zabbix_agentd.conf

↓サーバーのIPアドレスを記述する(もし必要なら 127.0.0.1 を残しても構わない)

    Server=127.0.0.1, 192.168.40.129
    ServerActive=192.168.40.129

↓自分のホスト名を記述する。(サーバーに登録する際にこれを使用する)

    Hostname=test.example.jp

###ポートを解放します。

netfilter で INPUT 10050 を解放。最初に位置を確認します。
```
# service iptables status
```

位置を明示して新しいルールを挿入します。必ず、INPUT チェインの REJECT よりも手前(=上位)に挿入してください。順序には意味があります。
```
# iptables --insert INPUT 挿入位置 --protocol tcp --destination-port 10050 --jump ACCEPT
```

必ず永続化します。
```
# service iptables save
```

###zabbix-agent を起動します。

    # service zabbix-agent start

##■その他

###自動起動に設定

    # chkconfig zabbix-agent on

ログを確認

    # tailf /var/log/zabbix/zabbix_agentd.log
