{詳解}GCP Tensorflow 串接

HI~各位好，我是Mina
現在要操作的是tensorflow 串接
主要是在VM中，建立docker並且進行連線
那我們開始吧!

要使用VM外部IP才看的到數據
實踐要執行時要記得改回內部，這樣才安全喔!

使用工具:mobaxterm、GCP VM

VM 中的SSH開啟放在旁邊
![image](https://hackmd.io/_uploads/rkw_giG56.png)


打開mobaxterm

輸入`sudo apt-get update` -> 更新套件

輸入`sudo apt-get install docker.io`-> 安裝docker

`sudo docker pull tensorflow/serving`
```
sudo docker run -it -d -v /home/green/saved_model:/models/my_model/ --entrypoint /bin/bash tensorflow/serving
```

![image](https://hackmd.io/_uploads/HJFLxjGcp.png)

![螢幕擷取畫面 2024-01-25 213708](https://hackmd.io/_uploads/BJIPTGf9p.jpg)



**成功**
![image](https://hackmd.io/_uploads/B131Bgecp.png)
![image](https://hackmd.io/_uploads/BkjZ9kGTp.png)
溫馨提醒(saved_model裡要有1 2 3 資料夾，內容要有assets資料夾、variables資料夾、fingerprint.pb、keras_metadata.pb、saved_model.pb)

![image](https://hackmd.io/_uploads/r1u_Oad5p.png)


**第一個模型數據放入1
之後如果要更新模型就放入2資料夾
放入後moba會直接辨識不用直接run**

接著
MOBA終端機 輸入

確認是否有沒有在容器中
`sudo docker ps`
![image](https://hackmd.io/_uploads/SJdz1if9p.png)

`sudo docker exec -it [ID] /bin/bash`

退出root
`exit`

產出怪怪的才暫停
`sudo docker stop [ID]`

`sudo docker ps`

cd到根目錄
`cd /`

創建資料夾路徑/tmp/tfserving (必要的)
`mkdir -p /tmp/tfserving`

到資料夾中
`cd /tmp/tfserving`


執行容器上傳到外部
```

sudo docker run -p 8501:8501 \
> --mount type=bind,source=/home/green/saved_model,target=/models/saved_model \
> -e MODEL_NAME=saved_model -t tensorflow/serving

```

下一步

設置防火牆並編輯VM
========
![image](https://hackmd.io/_uploads/B1hdIxxqT.png)

開啟防火牆

建立規則

標籤打model

![image](https://hackmd.io/_uploads/r1ASLegqT.png)

![image](https://hackmd.io/_uploads/ByyE8lxqp.png)

![image](https://hackmd.io/_uploads/By9Z8gl5p.png)


去VM 點進去編輯
網路標籤 打上model
![image](https://hackmd.io/_uploads/SyE3Iex5p.png)

**解釋**
* sudo 給予最高權限
* run 跑映像檔
* -it = -i 互動式不帶參數   -t 終端機
* -d 後端執行
* -v 對應位置
* -- entrypoint 怎麼做


---
快速指令

sudo apt-get update
sudo apt-get install docker.io
sudo docker pull tensorflow/serving

**如果有第二個檔案直接從moba docker run操作就結束了，moba自己會辨識先後順序**

sudo docker run -d -p 8501:8501 -v /home/green/saved_model/:/models/saved_model/ -e MODEL_NAME=saved_model tensorflow/serving


sudo docker ps

sudo docker exec -it [ID] /bin/bash

exit

cd /

mkdir -p /tmp/tfserving

cd /tmp/tfserving

```
sudo docker run -p 8501:8501 \
> --mount type=bind,source=/home/green/saved_model,target=/models/saved_model \
> -e MODEL_NAME=saved_model -t tensorflow/serving
```

成功(已更改為saved_model)
(http://34.31.133.11:8501/v1/models/saved_model:predict)

![image](https://hackmd.io/_uploads/B16Y1jzqT.png)


---

串接完第二次使用開啟時輸入此指令

sudo docker run -d -p 8501:8501 -v /home/green/saved_model:/models/saved_model -e MODEL_NAME=saved_model tensorflow/serving

成功

如果沒有就先看看
`sudo docker ps `

如過有在運作的就先 

`sudo docker stop`


---
改連接內部IP
==========
去VM改外部IP無
![image](https://hackmd.io/_uploads/HJAoVaocp.png)

改掉IP及saved_model自己創的名子
(http://34.31.133.11:8501/v1/models/saved_model:predict)


=========