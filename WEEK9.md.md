### Dockerfile 

> 包含了從基礎映像開始構建Docker映像所需的所有步驟。

> 這樣可以確保映像是可重現的，因為任何人都可以使用相同的Dockerfile來構建相同的映像。

1. 創建test-Dockerfile資料夾並進入

```
mkdir test-dockerfile
cd test-dockerfile
```

2. 創建Dockerfile檔案

* 格式 : D要大寫

```
gedit Dockerfile
```

```
FROM centos:7.9.2009
RUN yum -y install httpd
EXPOSE 80
ADD index.html /var/www/html
```

3. 創建首頁

```
echo "patrick" > index.html
```

4. 執行Docker

```
systemctl start docker
```

5. 執行建構

* `.` 代表 剛才建立的 Dockerfile
```
docker build -t patrick:httpd .
```

6. 查看鏡像檔

```
docker images
```

7. 執行鏡像檔

```
docker run -d -p 8888:80 patrick:httpd /usr/sbin/apachectl -DFOREGROUND
```

8. 顯示正在執行的docker容器

```
docker ps
```

9. 在瀏覽器上輸入你的IP位置和port

![image](https://github.com/patrick901218/Notes/assets/79677951/6ba6fe8a-5ef9-405b-9c16-81749b6b59d2)

### Docker-Compose 

> 用於管理多個 Docker 容器的應用程序

> 提供一個方便的方式來管理和運行多個 Docker 容器，使得在多個容器之間建立聯繫變得更加容易和自動化

1. 下載stable release的docker-compose binary

```
curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```

2. 給予執行權限

```
chmod +x /usr/local/bin/docker-compose
```
3. 測試安裝是否完成

```
docker-compose --version
```

4. 若是安裝成功，卻沒有跳出安裝完成

```
ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
```

5. 建立 test-dockercompose 資料夾

```
mkdir test-dockercompose
cd test-dockercompose
```

6. 建立 docker-compose.yml 檔案

```
gedit docker-compose.yml
```

```
version: '3'
services:
  web:
    image: "patrick:httpd"
    ports: 
      - "8899:80"
    command: "/usr/sbin/apachectl -DFOREGROUND"
```

7. 執行 docker-compose

```
docker-compose up -d
```

8. 查看運行中的 docker-compose

```
docker-compose ps
```

9. 在瀏覽器上打入自己的IP和port(8899)

![image](https://github.com/patrick901218/Notes/assets/79677951/5c65904b-7f53-44d8-8c3e-67e17d610105)

10. 停止 docker-compose

> 要在docker-compose up的資料夾才能使用

```
docker-compose down
```

![image](https://github.com/patrick901218/Notes/assets/79677951/22a4107d-8536-4767-b288-c39da70ae80d)

### JUMPSERVER

* 開源的基於Web的SSH控制台，提供集中和安全的遠程服務器和設備訪問

* 可紀錄帳號密碼，用於管理機器

* 可記錄每個帳號分別做過的事和時間，可錄影

* 可設定讓某些危險指令無法使用，例如 rm -f

* 可製作防火牆，只允許從 jumpserver 連入

1. 下載安裝 

```
git clone --depth=1 https://github.com/wojiushixiaobai/Dockerfile.git

cd Dockerfile

cp config_example.conf .env

docker-compose -f docker-compose-network.yml -f docker-compose-redis.yml -f docker-compose-mariadb.yml -f docker-compose-init-db.yml up -d

docker exec -i jms_core bash -c './jms upgrade_db'

netstat -tunlp | grep 80
#確認80 port 沒被占用
docker-compose -f docker-compose-network.yml -f docker-compose-redis.yml -f docker-compose-mariadb.yml -f docker-compose.yml up -d
```

2. 查看IP後在瀏覽器輸入自己IP

![image](https://github.com/patrick901218/Notes/assets/79677951/d6cc6341-509e-4d2e-af94-5e5f4450eaf5)

```
初次登錄
用戶名 : admin
密碼 : admin

更改後
用戶名 : admin
密碼 : 123456
```

![image](https://github.com/patrick901218/Notes/assets/79677951/476ebb6b-2280-4e2b-86bb-7a1a059e8438)

> 系統介紹

* Administrator(系統管理者) : 進行管理配置設定、稽核，所有權力他都有

* Audlit(稽核者) : 查看誰做了什麼事

* User(一般使用者)

  * 創建新使用者

    ```
    Name : patrick             # 可以不用跟虛擬機上的名字一樣
    Username : patrick
    Email : patrick@abc.com
    
    Password : 123456      # 要6位數
    MFA : Disable          # MFA : 多重認證
    System roles : User
    Is active : open
    ```

* Assets(資產) : 需要管理的東西

  * 創建新資產

    ```
    Hostname : centos7-2
    IP(HOST) : 192.168.198.133   # 需要被管理的虛擬機IP而非jumpserver所在的虛擬機IP
    Platform : Linux             # 可管理不同作業系統，例如Windows、路由器、交換機等等 
    Protocols : ssh 22埠         # 進行遠端登入的埠號
    Node : Default               # 一般節點
    ```

* System Users

  * create

    ```
    Name : user
    Protocol : SSH
    Username : user
    passward : user
    ```

* Asset permissions

  * create

    ```
    Name : Centos7-2
    ```

  