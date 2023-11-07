第三周內容介紹regions、IAM、ASG、ELB、VPC、EBS、subnet、routes、網頁伺服器

# Region

有些服務針對區域性的，有些服務針對全球性。具體可以看圖，如果是`global`則是全球服務。

![image](https://github.com/patrick901218/Notes/assets/79677951/73ca209e-1640-4564-93d3-18b46ab41ca0)

# IAM

所設定的服務套用到全球(針對全球性的)。

![image](https://github.com/patrick901218/Notes/assets/79677951/79d854ca-9877-45ca-b947-79b7544482dc)

如圖中右上角，所選地區為`global`。

# ASB(Auto Scaling Group)

自動負載均衡器，當請求同時進入時，會平衡他們所需的效能。

# VPC

## NACL(Network Access Control List)

主要針對的是`subnet`，且是無狀態的保護，不會記錄是否已經有通過的紀錄，每次通過都需檢查。(針對網路)

![image](https://github.com/patrick901218/Notes/assets/79677951/324a7a81-09a8-4d57-a799-1f9766e09257)

## SG(security Group)

同樣是針對subnet，但他是有狀態的保護，會記錄流量，下一次進入就不需要檢查。(針對虛擬機)

## NAT GW

讓私網的電腦可以上網，如：更新網路，更新軟體，上傳資料庫等等。

私網 >> NAT GW >> IGW >> 網路

![image](https://github.com/patrick901218/Notes/assets/79677951/b69d1124-18ed-4288-a80a-5bd91e1263de)

## 創建新的VPC

> VPC > Your VPCs >Create VPC

![image](https://github.com/patrick901218/Notes/assets/79677951/510a69f8-1900-4729-bf32-01fc947c0267)

### 完成畫面

![image](https://github.com/patrick901218/Notes/assets/79677951/673c0551-e7b3-4478-ba4f-3b96d0535078)

## 創建子網路(Subnet)

將Subnets的public和private設置在不同地區，可以降低風險。

![image](https://github.com/patrick901218/Notes/assets/79677951/47ffb7de-0fdb-473e-a100-ef77dd81650b)

* Availability Zone放置在不同地區(演示中public放置於1a,private放置於1b)

![image](https://github.com/patrick901218/Notes/assets/79677951/027aa4cd-4700-4d52-8bb9-e2f6553584de)

* 生成結果如下：

![image](https://github.com/patrick901218/Notes/assets/79677951/a0a6905c-0378-4384-9053-6d17631a16f0)

現在所生成的VPC/subnet，並不能直接向外網連結，預設為private，若是要向外網連結，還需要通過IGW，由於我們設定的IP都為192.168.X.X/XX，因此我們需要去查詢routing table，去創建一個IGW，使我們的subnet-public能向外網連結。

![image](https://github.com/patrick901218/Notes/assets/79677951/6a0b5c58-9dc2-4e3f-8d89-0df7990d5b77)

##  創建IGW(Internet Gateway)

直接進入VPC底下的IGW創建一個名稱為testvpc-igw(名稱指定給testvpc用的igw)，做好後會長這樣。

![image](https://github.com/patrick901218/Notes/assets/79677951/72040ea8-89e7-4d32-9a8c-c5917effaa57)

這是外面的樣子。

![image](https://github.com/patrick901218/Notes/assets/79677951/11af4d82-266b-4126-a1f1-f0ba74b269fa)

這時候我們要按下attach to a VPC，讓我們創建出來的IGW裡的VPC ID可以為我們剛剛生成的testVPC。

![image](https://github.com/patrick901218/Notes/assets/79677951/65cf80f9-b48f-405d-b897-357c20c62652)

按下確認以後，回到IGW的頁面，會長成這樣(VPC ID已經attach到了)。

![image](https://github.com/patrick901218/Notes/assets/79677951/d7f5717a-f23b-451b-b957-ba861146e2d8)

## Route tables

首先，先將依屬於testvpc的route table更名(如果多了會很亂，因此要先改名)。

![image](https://github.com/patrick901218/Notes/assets/79677951/12ee338f-b38c-4d75-a162-b2f04a3bb7db)

隨後，我們進入testvpc的rt裡，編輯它的路由。

![image](https://github.com/patrick901218/Notes/assets/79677951/b256391f-cd93-457c-9162-45aa904a802c)

由於我們是要創建一個可以通過IGW連結外網的rt，因此我們加入IGW。

![image](https://github.com/patrick901218/Notes/assets/79677951/9e2fc337-a93a-4001-b0c1-3537e8eba034)

最後就會長成這樣。

![image](https://github.com/patrick901218/Notes/assets/79677951/80267c46-7edb-4a21-8fba-ba9febf95c99)

在之後，還需要做一個步驟，這樣子，`testvpc-public`，就可以通過`IGW`所連結外網了。

![image](https://github.com/patrick901218/Notes/assets/79677951/ece4c1e7-6801-4efa-9055-221b8d8cc724)

若是都做好了，那麼rt就差不多配置好了。

## 測試vpc連結

首先，創立一個EC2(`testvpc-test1`)，鏡像使用`Amazon Linux 2023 AMI`，instance則不用調整，key pair則是使用自己的，由於我們要使用ssh和http測試，因此網路設定如下圖。

![image](https://github.com/patrick901218/Notes/assets/79677951/a6fb1547-986b-4fcf-8dfa-5faf9cb251d4)
![image](https://github.com/patrick901218/Notes/assets/79677951/eab39a7d-ea0e-4317-b3db-5242b2f33b80)

拉到底下Advanced detail，在`userdata`的地方打上

```
#!/bin/bash
yum update -y
yum install -y httpd.x86_64
systemctl start httpd.service
systemctl enable httpd.service
echo “Hello World from $(hostname -f)” > /var/www/html/index.html
```

* userdata 是用來讓虛擬機開機時執行以下指令的(腳本)

以上設定都完成後按下launch，啟動機器。

待機器跑完，將機器的IP網址貼上搜尋欄，如`http://3.235.127.171`，這時如果成功架設，則會跳出下圖，代表成功。

![image](https://github.com/patrick901218/Notes/assets/79677951/30b95727-d1b9-4868-bc27-9819f77cc3f4)

這時，我們使用SSH嘗試連線，由於剛才EC2的設定(SSH、HTTP)，應該兩個都能成功連線。如下圖

![image](https://github.com/patrick901218/Notes/assets/79677951/6d364564-0e34-4bda-9d55-a5227439c1b7)

若是你想要使用windows ping上本機器，則需加入ICMP，並將他開放，再次測試，就能成功。

![image](https://github.com/patrick901218/Notes/assets/79677951/5ae7ec13-ecda-415d-8736-1ada7e71ee54)
![image](https://github.com/patrick901218/Notes/assets/79677951/ff7e5d4d-9f40-4369-9848-8cc06a8f0b28)

### 補充說明 新增網頁

若是我們要在EC2上的網頁伺服器新增網頁，就如同在linux上執行，只要將你想新增的內容加入`/var/www/html`資料夾裡，名稱命名為`xxx.htm`或`xxx.html`，就可以完成，但，在此處由於我們不是超級使用者，因此我們需要將指令視為字串，並將它執行，如下圖

![image](https://github.com/patrick901218/Notes/assets/79677951/8aa92218-d1c2-4800-ae29-a5dfc6e63e09)

``` sudo bash -c 'echo "hi" > hi.htm'```

![image](https://github.com/patrick901218/Notes/assets/79677951/c5bd5e11-22e3-4ffb-8bf5-d3daa3d2208c)


### 補充說明 EC2

由於我們是使用免費的來練習，因此我們若是將虛擬機stop後再start，他的IP會改變，內部的資料則不會改變。但若是選擇`terminate`，他裡面的資料則會消失。
