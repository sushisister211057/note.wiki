{詳解}GCP 只有dockerfile也能連接MySQL

現在教大家該如何使用docker將資料打包上存放區
並放入VM，連接到MySQL基本操作

那我們就開始吧~


---

使用VScode 開啟資料夾
裡面只有(藍色鯨魚)docker.file

dockerfile內容語法:
```
FROM mysql:latest

#標籤
LABEL name="db"
#環境
ENV MYSQL_ROOT_PASSWORD=root123
#登錄帳號設定預設
ENV MYSQL_USER=user
#登錄密碼設定預設
ENV MYSQL_PASSWORD=user123
```
**存放區先設定好容器為docker 並有存放區路徑**

指令輸入:

#新建image
`docker build -t db . (路徑存放區全名最好)`

#查看映像檔列表指令
`docker images`

#外連接3307內連接3306本地預設3306為了避開改3307
`docker run -d -p 3307:3306 {映像ID}`

#去docker容器點選容器確認連線狀況

#標籤(可略過)
`docker tag [ID] +存放區路徑+名稱(:V1)`

#推上存放區
`docker push +存放區路徑+名稱`

設定google防火牆3306在VM貼標籤(略過)


打開MySQl Workbench 點 +
![未命名](https://hackmd.io/_uploads/rk5zpvI9p.jpg)

IP : 請用VM外部IP
user name : 改(藍色鯨魚)docker.file 寫的user
password : 同上user123

![image](https://hackmd.io/_uploads/HJouHdxha.png)

![image](https://hackmd.io/_uploads/H15qBOgna.png)


連結後，會說版本不同，不用理他

出現一大串字有successfully就成功連接了



---

異常排除
========
直接複製外部IP嘗試連入MYSQL無法成功

解:

查看容器，發現只有redis
![image](https://hackmd.io/_uploads/B1uALOgh6.png)

cd 到檔案位置並ls 看裡面是否有dockerfile
![image](https://hackmd.io/_uploads/HJ8fwOg2a.png)

查看映像黨確認有沒有映像
![image](https://hackmd.io/_uploads/Sy98w_g3a.png)

輸入run指令連結指令
![image](https://hackmd.io/_uploads/HkfFwOgna.png)



---
快速指令

docker build -t {路徑}+{名稱} .
docker images
docker run -d -p 3306:3306 [映像ID]
docker push {路徑}+{名稱}

---
