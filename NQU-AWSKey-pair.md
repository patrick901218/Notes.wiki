# 觀念


## keypair
![image](https://github.com/patrick901218/Notes/assets/79677951/cb024748-2a22-47c4-b89c-d9f5cf1f5443)

他會創建一個檔案到自己的電腦裡，就像SSH裡的公/私鑰，重要。

.pem是給Linux架構上去連線的

.ppk則是由putty(WINDOWS架構)上去連線。

## EC2流程

![image](https://github.com/patrick901218/Notes/assets/79677951/54ad3f42-fe5d-42ca-920d-026ecb630461)

在沒有設定網路的情況下，他會預設生成一個叫default的網路，其中包含你的ec2(虛擬機)，而內外網的連線，透過IGW(internet gateway)進行連線，外網需通過IGW，內網亦須通過IGW。

![image](https://github.com/patrick901218/Notes/assets/79677951/d5a92f31-4443-412d-a0f9-70629585d911)

將Auto-assign public設為enable，他才會自動生成一個公共IP(對外的IP)，這樣才可以連結外部網路。

![image](https://github.com/patrick901218/Notes/assets/79677951/685f9e4f-d085-4b30-839a-812d04254402)

在AWS裡，`0.0.0.0/0`代表可以來自任何地方。


### 查看ip測試環境

若要查看ip可以打開couldShell，輸入ipconfig(若是找不到指令，可以打`sudo yum install net-tools`)

亦可以直接選擇instance，選擇connect。

![image](https://github.com/patrick901218/Notes/assets/79677951/21776878-3ff2-4884-926f-11c8b0b958e9)

IP會相同。

若是要新增規則，只需要去edit inbound rules裡，新增你想要的規則就好。

例如：我現在想要在自己的機器(windows)裡面ping EC2，那麼我們需要EC2對我們開放ICMP，隨後就可以在cmd裡ping 規則對我們開放ICMP的那台EC2了！

### 結束

![image](https://github.com/patrick901218/Notes/assets/79677951/8bff7431-7a94-4520-be70-bf9c716762e7)

點選你的虛擬機(確認打勾的狀態)，隨後點選terminate instance，就可以將它關閉了(可能需要一兩分鐘關閉)
