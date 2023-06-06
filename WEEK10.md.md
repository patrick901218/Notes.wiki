### JUMPSERVER

* system Users
    * create-common user

```
Name : user        # 跟虛擬機上的Username一樣
Protocol : SSH
Username : user
passward : user
```

* Asset permissions
    * create

```
Name : MaryForCentos7-2
User : Mary
user group : Default
Asset : centos7-2        # 要打勾進行綁定
Nodes : Default
System user : user
```

![image](https://github.com/patrick901218/Notes/assets/79677951/868f9d3a-4e66-46cc-8b78-0eae1a693b7b)

> 換成mary登入
* Web Terminal
    * centos7-2

```
Web Cll
```

![image](https://github.com/patrick901218/Notes/assets/79677951/6f62c175-40fd-4a31-a1e0-6089d6194d4c)

> 換回admin登入
> 可以管理上一個使用者(Mary)進行過的操作

![image](https://github.com/patrick901218/Notes/assets/79677951/820ff223-e822-4bb9-a675-f700ec9aa8f9)

![image](https://github.com/patrick901218/Notes/assets/79677951/34e22684-e674-4cfe-a479-fc5efc3693a7)

* Command Fliters

```
Console -> Assets -> Command Filters
Name : ForMary
User : Mary
Nodes : Default
Asset : centos7-2
System user : user
```

點選 ForMary

Command Filter rules -> create

```
content : rm
		  reboot
Action : Deny
```

> JumpServer 管理 Win7

1. 先在Win7內的cmd中確認IP(IPv4)

2. 控制台 -> 系統安全性 -> 系統 -> 系統內容 -> 遠端桌面 -> 允許來自任何版本遠端桌面連線

3. 控制台 -> 系統安全性 -> Windows防火牆 -> 關閉防火牆

4. 在本地端啟動遠端桌面連線 -> 輸入IP

```
帳號 : smallko
密碼 : smallko
```

5. 使用 admin 登入 JumpServer

6. Console -> Assets -> Create

```
Hostname : win7
IP : 169.254.98.25  # 要改用自己的win7的IP
Platform : Windows
Protocols : rdp 3389
Nodes : Default
```

7. Console -> System Users -> Common user -> Create

```
RDP
Name : smallko
Protocol : RDP
Username : smallko
login mode : Automatic managed
Password : smallko
```

8. Console -> Permissions -> Asset Permissions -> Create

```
Name : MaryForWin7
User : mary
Asset : win7
Nodes : Default
System user : smallko
```

9. 換成 mary 登入

10. web terminal -> win7