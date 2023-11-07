本周將

# Bill

可以去Bill裡選擇View your Bill觀看你的帳單。


# 補充說明 subnets

為了將以後的虛擬機都能夠自動申請IP，我們要將此調為yes。

![image](https://github.com/patrick901218/Notes/assets/79677951/233dc7a1-5b18-4509-a705-c43a1aaaae15)

將此處打勾`Enable auto-assign public IPv4 address`。

![image](https://github.com/patrick901218/Notes/assets/79677951/767af1c0-b491-45e3-a3db-be1ccd6f2f27)

這樣子，以後建立的虛擬機，他就可以自動分配IP。

# EC2 - Private for mysql

創建一個EC2 名字為`db-testvpc-private`，網路設定為上次做的`testvpc`，subnet則為`testvpc-private`，並且，要創建一個新的security group，他要給ssh和mysql/Aurora使用。

![image](https://github.com/patrick901218/Notes/assets/79677951/b616861d-9a1f-4946-8fc0-a33b7c6271e8)

這時，我們會有兩台EC2，一台為上次做的testvpc-test1(更名為`www-testvpc-public`)，一台為剛剛新增的`db-testvpc-private`。

![image](https://github.com/patrick901218/Notes/assets/79677951/d7abfafc-d14c-4d6c-96d0-bb79c71d2c32)

首先，先從自己的虛擬機連上名為`www-testvpc-public`的EC2，在開啟一個新的視窗，將自己的keypair上傳至`www-testvpc-public`那台EC2上。

![image](https://github.com/patrick901218/Notes/assets/79677951/6e3a78e0-81c8-4e8b-839f-62acfdee48bd)

![image](https://github.com/patrick901218/Notes/assets/79677951/98490910-bd8c-4b62-9636-af0b56f849ad)

隨後，我們可以連結至那台`db-testvpc-private`上(使用`www-testvpc-public`內網連結)，如下圖

![image](https://github.com/patrick901218/Notes/assets/79677951/85d4a26f-7697-40fc-b02d-7400eb665de1)

## 補充說明 內網

只要使用內網那台(private)，是不能往外網連結的，由於我們沒有設置IGW給他連通外網。

![image](https://github.com/patrick901218/Notes/assets/79677951/a073cd1d-6911-4492-828f-7313e7a41f5e)

## 補充說明 查看路由表

在內網，由於路由表的內定遮罩不符合，因此只會選擇192.168.1.1來連通，但封包不會往外丟出，只會在內網連通。

![image](https://github.com/patrick901218/Notes/assets/79677951/0ab4a978-0c43-416d-8544-ca481a357309)

# NAT Gateway

* VPC - NAT Gateway

由於我們要讓內網的連結到外網去(下載、更新軟體等操作，但外網不能直接存取)，因此進行下列設定。

1. 選擇testvpc_public
2. Connect type 選擇 public
3. 選擇Allocate Elastic IP(會花錢)

![image](https://github.com/patrick901218/Notes/assets/79677951/cf0398a9-c9f4-41a8-a606-2f4f14806baf)

上述步驟做好以後創建，會出現在列表中。

![image](https://github.com/patrick901218/Notes/assets/79677951/17998049-0085-43d4-b252-920b96ecfa5b)

但上述步驟都做好後，內網還是無法連結外網，因此我們要創建內定路由表。

![image](https://github.com/patrick901218/Notes/assets/79677951/34d2b4c9-6d05-4f6a-8764-4940c9ca30d3)

之後要編輯路由，進入後選擇`0.0.0.0/0`(所有流量)，會經由NAT(NAT GW)來傳輸，按下儲存，路由表就創建好了。

![image](https://github.com/patrick901218/Notes/assets/79677951/2828a504-fa13-4467-85bd-236ebd54f59f)

## 套用

我們已經編輯完路由表，但我們還沒有將他套用至內網，因此我們要來套用他。(subnet associations)

![image](https://github.com/patrick901218/Notes/assets/79677951/51203aac-4880-4636-bf1b-e62a4ef5b701)

> 選下面的

![image](https://github.com/patrick901218/Notes/assets/79677951/6c408a31-2ab3-427d-9479-6a316f248140)

![image](https://github.com/patrick901218/Notes/assets/79677951/adffb971-a471-4d7e-8699-f29f65c57b60)

## 測試結果

全部都測試好之後，我們的內網(`db-testvpc-private`)，就可以ping上外網了。

![image](https://github.com/patrick901218/Notes/assets/79677951/0f7d7294-7047-42ca-ba4a-096646a5ecf1)

## 刪除路由表

若是直接刪除會不能刪除，因此我們需要先將他的依賴關係取消。

![image](https://github.com/patrick901218/Notes/assets/79677951/7a3e6175-c72f-4a57-9960-1e0c47dd5362)

和剛剛套用的步驟一樣的地方，但這時我們選擇上方的edit subnet assosications，會發現裡面原本我們有套用的`testvpc-private`，我們將它取消勾選，並按存取。

![image](https://github.com/patrick901218/Notes/assets/79677951/170870b4-a039-4e99-9159-2931bd9c766a)

這時，我們要刪除，只需在同個地方按下刪除，隨後的輸入框裡打入`delete`，即可按下刪除。

![image](https://github.com/patrick901218/Notes/assets/79677951/4ac97def-03ed-4c23-add2-cd66c0b258d4)

## 刪除NAT GW

和刪除路由表同樣的步驟，但可以直接刪除。

![image](https://github.com/patrick901218/Notes/assets/79677951/bfcc3686-2b61-4898-b705-2b852f61b59e)

## 測試連線

在刪除完NAT GW和路由表後，我們這時再來測試`ping 8.8.8.8`，會出現ping不了的狀況。

![image](https://github.com/patrick901218/Notes/assets/79677951/47e116a2-df93-462c-ade7-7cdabf549f7c)

# 安裝DB

在內網的主機上安裝db。

1. 安裝 `sudo dnf install mariadb105-server`
2. 開啟 `sudo systemctl start mariadb`
3. (可做可不做) 在每次開機時主動開啟Db`sudo systemctl enable mariadb`
4. 檢查狀態 `sudo systemctl status mariadb`

![image](https://github.com/patrick901218/Notes/assets/79677951/41684d81-01c0-4cdf-bb2d-7701c606d9f0)

5. DB安全設置`sudo mysql_secure_installation`

* root > enter
* socket > n
* change root pw > Y > 123456 > 123456
* anonymous user > Y
* Disallow root login remotely > n
* database and access to it > Y
* Reload privilege tables now? > Y

## 測試DB安裝

登入root 帳號 ： `mysql -u root -p`
密碼為自己設定的，此處為`123456`

![image](https://github.com/patrick901218/Notes/assets/79677951/41dfb693-e9dc-4ac3-a7df-5ee76f22474b)

若是能登入，則成功。

## create db user

![image](https://github.com/patrick901218/Notes/assets/79677951/161a151a-f4a5-45da-8366-c1e60b7ea975)

首先先登入mysql，隨後創建使用者帳號。帳號為user，密碼為user。

![image](https://github.com/patrick901218/Notes/assets/79677951/b666c570-9eb5-417e-894f-c3c3ea19ac3e)

創建指令為 `CREATE USER user@'%' IDENTIFIED BY 'user';` ， 其中@前方的user為帳號，BY'user'為密碼，'%'則代表anywhere。

在之後要給予他權限，權限指令為`GRANT ALL PRIVILEGES ON * . * TO 'user'@'%;''，此處指令為授予user所有的權限(更改，修改，登入等等)。

隨後更新權限，更新指令為`FLUSH PRIVILEGES;`。

![image](https://github.com/patrick901218/Notes/assets/79677951/227e9d0d-2f9e-47ed-ab09-6216729316ff)

這樣，我們就創建了一個使用者。

## 測試db user

我們先前創建了一個db user，隨後我們要測試，這時，我們就要去另一台EC2(`www-testvpc-public`)上，下載maria db客戶端，指令為`sudo yum install mariadb105`。

![image](https://github.com/patrick901218/Notes/assets/79677951/426813d1-bbf9-4d24-9fd4-1b8c19046cf2)

安裝完以後，我們要來測試，指令是`mysql -u user -p -h 192.168.1.160`，其中user後的-p為後面要打的密碼user，192.168.1.160則是那台資料庫的IP。

![image](https://github.com/patrick901218/Notes/assets/79677951/e2ff17f3-4d19-4ea6-a93a-eca3270c7582)

測試成功後會跳出如上圖一樣的提示。