{詳解}GCP 建立VM並外部IP對接測試

大家好，我是Mina
建立好VM後要如何知道他有沒有連線成功呢?
本文要操作:
建立完VM，使用docker打包上雲，對外IP連線測試
以下開始!

第一次使用連線所需要指令(曾經連線過可跳過直接前往正文)
https://cloud.google.com/sdk/docs/install

搜尋 CTRL+F
Google Cloud CLI installer
下載

權限認證
`gcloud auth configure-docker`


gcloud auth configure-docker+存放區憑證

`gcloud auth configure-docker us-central1-docker.pkg.dev`

---

正文

前情提要:
可在無compose.yml(粉色鯨魚)操作

dockerfile 內文:
![image](https://hackmd.io/_uploads/Hks2lY95T.png)

先到存放區建立映像檔連結(略過)

指令
離開容器後操作(X  root)

打包
```
docker build -t us-central1-docker.pkg.dev/wildgreen-411520/line/linebot .
```
連接
```
docker run -d -p 5000:5000 us-central1-docker.pkg.dev/wildgreen-411520/line/linebot  
```
上傳
```
docker push us-central1-docker.pkg.dev/wildgreen-411520/line/linebot
```

![image](https://hackmd.io/_uploads/rkNz7Fc5a.png)

按下5000測試有沒有東西

![image](https://hackmd.io/_uploads/ryvrXY9qp.png)
本地連線成功

下一步

VM設定
容器名 : DOCKER IMAGES 檔名

![image](https://hackmd.io/_uploads/SyFOOX0ta.png)

**開機磁碟
cos-stable-109-17800-66-65**
![image](https://hackmd.io/_uploads/SJswit59T.png)


**設定防火牆
0.0.0.0/0**

標籤叫 default
![image](https://hackmd.io/_uploads/HJz59XRK6.png)


再去VM 加入標籤 default

![image](https://hackmd.io/_uploads/SkIZo70Ka.png)

解析
default 是剛剛設置的5000 port
http-server 80 port
https-server 443 port

點選外部IP
![image](https://hackmd.io/_uploads/HJL_oXCFa.png)

**http去掉S :端口 加上PORT**
http://34.135.112.122:5000/

成功
![image](https://hackmd.io/_uploads/B1yAiXRY6.png)

連線成功