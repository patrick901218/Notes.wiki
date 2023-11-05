由於第一周內容大多是在介紹AWS和如何開啟EC2，將他合到第二周的筆記來寫。

# SNS服務 > 帳單

開啟 SNS 服務 

> topic 為名稱 ( ex :　BillSNS )

## 創建訂閱者

![image](https://github.com/patrick901218/Notes/assets/79677951/2c8f9e7e-6bfb-450d-a7cf-7942e8c0b99e)

由於我們選定了 Create subscription，並且選擇了Email，看到的就是如上圖的樣子，end point則是想要送出的email，由於沒有其他要設定的，我們就按下SAVE。

## 測試寄出郵件

![image](https://github.com/patrick901218/Notes/assets/79677951/e62d7e17-2c4a-4cf5-a109-6e557b01b907)

在我們創建完subscription後，回到我們所創建的SNS服務主體，選擇publish message，則會進到上圖中的樣子，其中Subject是主旨(郵件標題)，Message body則為文章內文。隨後按下publish message，則可以發送到目的地信箱。

![image](https://github.com/patrick901218/Notes/assets/79677951/c591b386-f504-4eef-af0e-21b7b0cd3108)

若是送出成功後，則會變為pending confimation(尚未被確認)，這是由於服務尚未確定這個信箱是否確認訂閱，要是確定訂閱，則可以點擊信件中的"Confirm"，認證後則可以正常送出。

![image](https://github.com/patrick901218/Notes/assets/79677951/8bf9ad06-44f9-46b8-93d4-3473f515a9a9)

![image](https://github.com/patrick901218/Notes/assets/79677951/cf1ab148-63b1-4d6a-acff-07f595d05df7)

這時，我們再重複上述的步驟，寄出一封內文為test 1234 confirm的信件。

![image](https://github.com/patrick901218/Notes/assets/79677951/a5d8b5f2-3954-4b44-acac-3b06f3828118)

![image](https://github.com/patrick901218/Notes/assets/79677951/d3f51d92-00ce-44c1-b81d-902e8b719122)

信箱中就會收到剛剛所寄出的信件了。


##  監控(cloudwatch)

可以製作一個效能相關的SNS，使用cloudwatch功能裡的alarm-billing(cloudwatch-alarm-billing)，若是超過我們所制定的規則，那麼他就會發送email通知給訂閱者。

![image](https://github.com/patrick901218/Notes/assets/79677951/c7cc9413-1268-4dd8-80c8-0f6fa8217803)

### Step 1

選擇create alarm，會跳出下圖，選擇select metric。

![image](https://github.com/patrick901218/Notes/assets/79677951/49e43d3e-5469-4c99-9cc6-ab57405d80f0)

隨後會進入到如下圖的畫面，我們設定為超過一美金就會發出郵件，因此下面的比較式選擇大於，並在下面的數值填寫1

![image](https://github.com/patrick901218/Notes/assets/79677951/dd668312-cded-4fe0-aeae-0ab27bf4d87a)

### Step 2

選擇下一步，我們會進入到下圖的畫面，我們由於上一步已經創建了一個SNS，並且取名為BillSNS，因此我們選擇他，並確認下圖的訂閱者是不是你所想要發送的email。

![image](https://github.com/patrick901218/Notes/assets/79677951/ccffa0a8-b022-470d-8def-6dc2597ebcf0)

在下面的選項都不用調整，直接進入下一步。


### Step 3

在Step 3 中，我們會要撰寫這個Alarm的名稱，我們根據前面的操作，給了他`Bill1Dollars`的名稱。 
* description 為註解(在此處為email的內文)

![image](https://github.com/patrick901218/Notes/assets/79677951/08f21a89-6bdf-4ac4-93ff-744dcbfd3cb0)

### Step 4

若是沒問題會進入到 Step 4，他會將前面幾步(Step1~Step4)的步驟給你看，若是確認無誤，則可以點下create alarm。

![image](https://github.com/patrick901218/Notes/assets/79677951/7c20a607-1f1d-4ade-87fe-f57356c67aa4)

成功的話，會在cloudwatch-alarm-billing裡看到剛剛製作的Alarm。 (如上圖)

# keypair
![image](https://github.com/patrick901218/Notes/assets/79677951/cb024748-2a22-47c4-b89c-d9f5cf1f5443)

他會創建一個檔案到自己的電腦裡，就像SSH裡的公/私鑰，重要。

.pem是給Linux架構上去連線的

.ppk則是由putty(WINDOWS架構)上去連線。

# EC2流程

![image](https://github.com/patrick901218/Notes/assets/79677951/54ad3f42-fe5d-42ca-920d-026ecb630461)

在沒有設定網路的情況下，他會預設生成一個叫default的網路，其中包含你的ec2(虛擬機)，而內外網的連線，透過IGW(internet gateway)進行連線，外網需通過IGW，內網亦須通過IGW。

![image](https://github.com/patrick901218/Notes/assets/79677951/d5a92f31-4443-412d-a0f9-70629585d911)

將Auto-assign public設為enable，他才會自動生成一個公共IP(對外的IP)，這樣才可以連結外部網路。

![image](https://github.com/patrick901218/Notes/assets/79677951/685f9e4f-d085-4b30-839a-812d04254402)

在AWS裡，`0.0.0.0/0`代表可以來自任何地方。


## 查看ip測試環境

若要查看ip可以打開couldShell，輸入ipconfig，若是找不到指令，可以打`sudo yum install net-tools`

亦可以直接選擇instance，選擇connect。

![image](https://github.com/patrick901218/Notes/assets/79677951/21776878-3ff2-4884-926f-11c8b0b958e9)

IP會相同。

若是要新增規則，只需要去edit inbound rules裡，新增你想要的規則就好。

例如：我現在想要在自己的機器(windows)裡面ping EC2，那麼我們需要EC2對我們開放ICMP，隨後就可以在CMD裡ping對我們開放ICMP那台主機了！

## 結束

![image](https://github.com/patrick901218/Notes/assets/79677951/8bff7431-7a94-4520-be70-bf9c716762e7)

點選你的虛擬機(確認打勾的狀態)，隨後點選terminate instance，就可以將它關閉了(可能需要一兩分鐘關閉)

# Create Security Group

開啟VPC分頁下的Security-Security Groups，點選Create security group

![image](https://github.com/patrick901218/Notes/assets/79677951/99f56e0b-3001-483f-9aba-87898878cb53)

## Step 1

1. `名稱`自我設定
2. `註解`記得要打
3. `VPC`選擇default

![image](https://github.com/patrick901218/Notes/assets/79677951/bc3309c9-e765-4c55-829f-ad983358f904)

## Step 2

在inbound這邊設定進入的流量，選擇只有SSH和ICMP可以通行。

![image](https://github.com/patrick901218/Notes/assets/79677951/ee86fe90-591e-4840-aab8-fdccd3520cbf)

## Step 3

若是沒有問題，則壓下完成鍵(Create Security Group)後，回到主畫面，會看到剛才新增的security group。

![image](https://github.com/patrick901218/Notes/assets/79677951/eb87f314-62ba-42c4-bcb1-2e75c6dd0162)


# 創建EC2 server

## Step 1

名稱設定為DemoServer，Images不用調整，Instance type選擇免費的，Key pair調整成上面做過的。

![image](https://github.com/patrick901218/Notes/assets/79677951/31fd4942-c134-4661-abb0-d2c16319afc1)

## Step 2

和之前做EC2時一樣，Auto-assign public IP要調成Enable，而這時，我們的security group則可以選擇剛剛創建的`sg_public_ssh_icmp'。

![image](https://github.com/patrick901218/Notes/assets/79677951/3fd82b50-672c-440b-9381-4244b30c1fba)
![image](https://github.com/patrick901218/Notes/assets/79677951/b4786b5e-ccb8-4115-96f0-d41f5840f42a)

若是都沒有問題，則可以按下Launch。

## Step 3

一樣回到主頁，會看到他出現並變成running。

![image](https://github.com/patrick901218/Notes/assets/79677951/ca0cd814-7f2a-4491-b484-ee1e7d661515)

## Step 4

使用windows的CMD來ping看看，看能不能ping的到。

![image](https://github.com/patrick901218/Notes/assets/79677951/6bc2a4c9-4938-43ec-89bc-8b910f62e34e)

## Step 5 

我們開啟自己的linux，將key pair上傳至linux，並賦予它權限`chmod 400 xxxx.pem`

![image](https://github.com/patrick901218/Notes/assets/79677951/ea7cee2f-e783-4f0f-8971-be44756d653c)

之後使用指令`ssh -i testkey.pem ec2-user@3.237.190.77`，其中`testkey.pem`是你自己的key pair，而`ec2-user@`後面的ip則是自己要連線的ip。

`ssh -i 你的keypair ec2-user@你要連線的的ip`

![image](https://github.com/patrick901218/Notes/assets/79677951/d097bf4c-9096-401e-b8f3-b6b732bf9196)

* 官方說明 

![image](https://github.com/patrick901218/Notes/assets/79677951/f9769978-1e2a-4781-9f3f-b89196902561)

## Step 6

隨後我們可以使用scp將檔案從本機(linux)上傳至EC2，如圖。

![image](https://github.com/patrick901218/Notes/assets/79677951/45ebac02-dd7a-446a-8f8a-9cf871cfbffd)

* 指令

1. 在Linux本機上 `echo "test" > test.txt`

2. `scp -i testkey.pem test.txt ec2-user@3.237.190.77:/tmp`

3. 回到aws主機上 `cat /tmp/test.txt`

