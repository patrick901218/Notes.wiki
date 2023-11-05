# 觀念


## keypair
![image](https://github.com/patrick901218/Notes/assets/79677951/cb024748-2a22-47c4-b89c-d9f5cf1f5443)

他會創建一個檔案到自己的電腦裡，就像SSH裡的公/私鑰，重要。

.pem是給Linux架構上去連線的

.ppk則是由putty(WINDOWS架構)上去連線。

## EC2流程

![image](https://github.com/patrick901218/Notes/assets/79677951/54ad3f42-fe5d-42ca-920d-026ecb630461)

在沒有設定網路的情況下，他會預設生成一個叫default的網路，其中包含你的ec2(虛擬機)，而內外網的連線，透過IGW(internet gateway)進行連線，外網需通過IGW，內網亦須通過IGW。