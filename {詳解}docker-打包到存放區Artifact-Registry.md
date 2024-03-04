{詳解}docker 打包到存放區Artifact Registry

本文說明使用docker打包>存放>cloudrun 的操作過程
後面附有快速指令

docker打包並使用cloudrun
================
開啟VSCOD

要記得離開容器，沒有顯示root

**打包compose**

`docker compose build`

![image](https://hackmd.io/_uploads/SySbw9y96.png)

查看docker有哪些映像檔images
`docker images `

![image](https://hackmd.io/_uploads/HyKDPcJc6.png)

到存放區


Artifact Registry 存放區
========================

建立一個存放區
![image](https://hackmd.io/_uploads/rJe2d5J5p.png)


![image](https://hackmd.io/_uploads/BJjlt5kcp.png)

![image](https://hackmd.io/_uploads/HJyzF9yqa.png)

Artifact Registry 存放區複製路徑
![image](https://hackmd.io/_uploads/HJ38KC15T.png)


回到VSCODE

tag標記(docker tag IMAGEID )

docker tag {ID} 存放路徑 名稱
```
docker tag a22a34905696 us-central1-docker.pkg.dev/wildgreen-411520/line/aaa 
```

OR(V1)  ←V1 是標籤的意思(可任意取名)

docker tag {ID} 存放路徑 名稱 :V1
```
docker tag a22a34905696 us-central1-docker.pkg.dev/wildgreen-411520/line/aaa:V1 
```

將檔案PUSH到存放區

```
docker push  us-central1-docker.pkg.dev/wildgreen-411520/line/aaa  `
```

Cloud Run 
==================
打開後建立服務

![image](https://hackmd.io/_uploads/BJ1PcqkcT.png)

![image](https://hackmd.io/_uploads/SygRcqyqp.png)

通訊port 一定設80!!檔案也要80才能接上
![image](https://hackmd.io/_uploads/SJ9Wi5y96.png)

例如:
![image](https://hackmd.io/_uploads/S1svj5J5T.png)

其他都選預設  

按下建立，會產生網址，直接貼到google測試

![image](https://hackmd.io/_uploads/ryq7q5y5a.png)

完成~~~



---

指令
docker compose build
docker images
設定及複製Artifact Registry 存放區路徑

docker tag a22a34905696 us-central1 docker.pkg.dev/wildgreen-411520/line/aaa 

docker push  us-central1-docker.pkg.dev/wildgreen-411520/line/aaa

---

