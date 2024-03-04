{詳解}MYSQL連接VM(虛擬機器) google Cloud

Hi~我是Mina
本篇在說明GCP 與MySQL連線做**初期小測試**

前期先設定好VM，建議ubuntu 2204x86/64
並在VM中輸入指令執行


連接VM(虛擬機器) 
google Cloud Deploy
===============================

![image](https://hackmd.io/_uploads/BJA_rwUY6.png)
按下SSH

指令:
```
1. sudo apt-get update 
2. sudo apt-get install mysql-server
3. sudo mysql -u root -p 
(密碼輸入如果失敗改輸入4.(沒顯示密碼是正常現象))
4. sudo mysql -u root
```


顯示mysql>   代表有進入mysql

```
1. show databases; 
2. use mysql
3. UPDATE mysql.user SET plugin='mysql_native_password' WHERE user='root';
4. flush privileges; 
5. exit
```

參考影片
https://www.youtube.com/watch?v=9h3ctGFTz9w

※要注意user的名稱為root，如果有變動，指令也要一起修改
![image](https://hackmd.io/_uploads/BklKjgYYT.png)
