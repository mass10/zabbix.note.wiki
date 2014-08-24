##■はじめに

####環境

- CentOS 6.5
- ZABBIX SERVER 2.2.3
- Apache HTTP Server 2.2.15
- MySQL Server 5.1.73

##■準備

####SELinux

即座に permissive に変更します。

    # setenforce 0

このままでは reboot すると元に戻ってしまうため、永続的に permissive にするにはファイルを変更します。

    # vi /etc/selinux/config

**SELinux の設定は、より適切な方法があります。ここでは ZABBIX を動作させるために簡単な方法を採用しています。**

####Netfilter

ポートを解放します。下記のコマンドで現状の設定を確認します。

(2014-08-24 訂正。service ~ status の方が better。理由: iptables が有効になっていない状態(=stopped)で iptables コマンドを打つと、iptables の状態が変化してしまうため。どういうことなのか理解していないため、説明できない... おいおい追記...)     

~~# iptables --list -nvx --line-numbers~~       

```
# service iptables status
```

挿入位置を明示してルールを追加します。必ず(INPUT チェイン内の) REJECT よりも上位に挿入してください。

    # iptables --insert INPUT 位置 --protocol tcp --destination-port 80 --jump ACCEPT
    # iptables --insert INPUT 位置 --protocol tcp --destination-port 10050 --jump ACCEPT
    # iptables --insert INPUT 位置 --protocol tcp --destination-port 10051 --jump ACCEPT

永続化しておきます。(これをしないと reboot 時にルールが消えます)

    # service iptables save

※IPv6 はここでは考慮していません。

##■インストール

ZABBIX のドキュメンテーションにある通りですが簡単にまとめたものを記録します。   

####必須パッケージのインストール

公式 rpm リポジトリをインストールします。

    # rpm -ivh http://repo.zabbix.com/zabbix/2.2/rhel/6/x86_64/zabbix-release-2.2-1.el6.noarch.rpm

Apache HTTP Server、MySQL(Server、Client)、Zabbix Server をインストールします。

    # yum install httpd
    # yum install mysql-server mysql
    # yum install zabbix-server zabbix
    # yum install zabbix-web-mysql zabbix-web

####データベースを作成

以降の操作を行うためにはサービスが起動している必要があります。

    # service mysqld start

データベースとユーザーを作成します。ZABBIX が利用します。

    # mysql -uroot  
    
    mysql> create database zabbix character set utf8 collate utf8_bin;
    mysql> grant all privileges on zabbix.* to zabbix@localhost identified by 'zabbix';
    mysql> exit

スキーマ、および基本データを登録します。

    # cd /usr/share/doc/zabbix-server-mysql-2.2.3/create
    # mysql -uroot zabbix < schema.sql
    # mysql -uroot zabbix < images.sql
    # mysql -uroot zabbix < data.sql

####ZABBIX SERVER の設定

/etc/zabbix/zabbix_server.conf を開いて下記のようにそれぞれの項目を設定します。これは接続先のデータベース情報です。

    DBHost=localhost  
    DBName=zabbix  
    DBUser=zabbix  
    DBPassword=zabbix  

ZABBIX SERVER を起動します。

    # service zabbix-server start

##■frontend(Web インターフェイス)のコンフィギュレーション

####httpd を起動

    # service httpd start

ウェブブラウザで http://IPアドレス/zabbix を開くと ZABBIX のコンフィギュレーション画面が用意されています。画面の指示に従って Web インターフェイスのコンフィギュレーションを進めます。

####1. Welcome

[next >>] をクリックします。

####2. Check of pre-requisites

ここでは ZABBIX の自動テストが行われます。  
  
もし timezone のエラーが出ていれば /etc/php.ini を変更します。

    date.timezone = Asia/Tokyo

php.ini を変更した時は必ず httpd を 再起動しなければなりません。

    # service httpd restart

[retry] をクリックすると、前回 Fail だった項目が再テストされます。Fail が無ければ [next >>] をクリックします。この他に Fail があれば画面上のメッセージに従って設定を変更します。

####3. Configure DB connection

接続先のデータベース情報を入力します。

> databasename: zabbix  
> user: zabbix  
> password: zabbix  

[test connection] をクリックして [OK] ならば [next >>] をクリックします。

####4. Zabbix server details

変更せずに [next >>] をクリックします。

####5. Pre-Installation summary

ここは確認のみです。異常が無ければ [next >>] をクリックします。

####6.Install

表示内容を確認します。異常が無ければ [Finish] をクリックします。

####ログイン

Admin/zabbix でログインします。

##■その他

####自動起動

    # chkconfig zabbix-server on
    # chkconfig httpd on
    # chkconfig mysqld on



###公式マニュアル

[Zabbix Documentation/2.2/Installation](https://www.zabbix.com/documentation/2.2/manual/installation)

  