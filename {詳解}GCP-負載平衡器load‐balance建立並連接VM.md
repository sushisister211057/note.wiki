{詳解}GCP 負載平衡器load-balance建立並連接VM

東東解說影片參考
https://www.youtube.com/watch?v=hO4kmNJvroU&list=PLvYsUzEf9kaP39bS21SKn4Onp3KQRbFsA&index=9

---

前情提要:要push好存放區、貼好標籤的VM、建立執行個體群組
![image](https://hackmd.io/_uploads/B1eClVjc6.png)


順序>存放區>VM>執行個體群組group>負載平衡loadbalance

**指令環境外操作**

打包(不一定上傳存放區直接去docker images 複製就好)
```
docker build -t us-central1-docker.pkg.dev/wildgreen-411520/line/linebot .
```
連接(不一定可直接接PUSH)
```
docker run -d -p 5000:5000 us-central1-docker.pkg.dev/wildgreen-411520/line/linebot  
```
OR
```
docker run -d -p 5000:5000 +ID前幾碼 
```
上傳
```
docker push us-central1-docker.pkg.dev/wildgreen-411520/line/linebot
```


---
負載平衡器load-balance
=====================
選擇**應用程式負載平衡器 (HTTP/S)**

![image](https://hackmd.io/_uploads/B1t8gGs5T.png)

```
負載平衡器名稱
load-balancer-1
```

前端設定
==========

```
名稱front-end-1
通訊協定https
通訊port接443  (對外)
憑證建立 centr1
google代管憑證
網域輸入plant.wwg.solutions
(GODaddy認證的)
```

![image](https://hackmd.io/_uploads/rkIGMGi5p.png)

![image](https://hackmd.io/_uploads/B1EefMi56.png)


---
後端設定
========
```
建立後端服務
名稱back-end-1
通訊協定http
通訊port接5000  (對內，外面有些預設80)
```

![image](https://hackmd.io/_uploads/HJes5GocT.png)

![image](https://hackmd.io/_uploads/SkUGiGocp.png)

```
選擇後端名稱+[連接地區]
通訊port 5000 (對內，外面有些預設80)
```
如果沒建，去VM執行個體群組新增
建立執行個體群組(在最下面教學)

![111](https://hackmd.io/_uploads/By2O2Lo9p.png)


健康檢查
========
![image](https://hackmd.io/_uploads/BkN_sMj56.png)
其餘預設

按下建立

load-balancer-1建好後
點後端instance-group-1
![image](https://hackmd.io/_uploads/H1lrCGi96.png)




按下編輯把建立好的VM放進去
![image](https://hackmd.io/_uploads/SkRvRMj56.png)

前端的部分會給新的IP，放入GODADDY
![image](https://hackmd.io/_uploads/SJXhAzs96.png)

![image](https://hackmd.io/_uploads/Hkd4kQjcp.png)

點選憑證確認(等待時間十分鐘)
![image](https://hackmd.io/_uploads/By9Kymica.png)

測試網址
https://plant.wwg.solutions/

OK

結束

---

後端設定需要的:
建立執行個體群組
=============
![image](https://hackmd.io/_uploads/r18wZVjqp.png)
![image](https://hackmd.io/_uploads/BkyUl8oca.png)

**MONDOGODB(官網) 跟外部IP要一樣**
![image](https://hackmd.io/_uploads/rkuiXGpcp.png)


---

點VM 測試SSH 可觀看LINE狀態
=========================
`sudo docker ps (看ID)`

`sudo docker logs -f [ID]`

![image](https://hackmd.io/_uploads/SJGDYQp9a.png)

按line指令可查看當前狀態


---


