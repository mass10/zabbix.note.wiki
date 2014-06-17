###dynamic なグラフを探す方法

mysql で繋いで `select * from zabbix.screens_items where screenid = {見たいスクリーンID} order by y` ！  

zabbix.screens_items の dynamic という列がまさにこれを示している。dynamic の値を変更すればダイナミック属性が即座に変化するのかどうかは試していない...
