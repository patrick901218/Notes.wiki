## DOCKER 架站

> 利用 Docker 架設網頁伺服器

1. 下載鏡像檔

```
docker run -it --name web centos:7.9.2009 bash
```

2. 安裝 httpd

```
yum install httpd -y
```

3. 切換到另一個Terminal，將一個名為 "web" 的容器，轉換成一個新的映像檔並命名為 "centos:web"

```
docker commit web centos:web
```


***

* 第七周 

1. 開啟docker 

```
systemctl start docker
```

2. 確認本機8000端口使用與否

```
netstat -tunlp | grep 8000
```

3. 創建一個(centos)Docker容器，啟動Apache Web Server，並將主機的8000端口映射到容器的80端口

> -d 將容器設置為在後台運行

> -p 8000:80: 將主機（Host）的8000端口映射到容器的80端口
```
docker run -d -p 8000:80 centos:web /usr/sbin/apachectl -DFOREGROUND
```

4. 在瀏覽器連結本機IP以及 8000 port

![image](https://github.com/patrick901218/Notes/assets/79677951/7808f9bb-9eaf-42d0-857c-206b5bb0e0d8)

**  1. 將自己網頁內容丟到容器中 or  2. 使用映射法

### 1. 將自己網頁內容丟到容器中

1. 進入正在運行的容器中
    * 522C為此處正在運行的容器，因此進入522C

![image](https://github.com/patrick901218/Notes/assets/79677951/8e91d26a-cf68-497d-8f77-1625226e74bc)

```
docker exec -it 522c bash
```

2. 進入容器中的/var/www/html資料夾

3. 在資料夾創建hi.htm(不限檔名，不限內容，此處簡單寫個hi)

```
echo "Hello" > hi.htm
```

4. 在剛剛開啟的瀏覽器上進入hi.htm

![image](https://github.com/patrick901218/Notes/assets/79677951/ad11f24b-3d74-47db-b98a-409ccbb39fe6)

### 2. 使用映射

1. 在主機創建資料夾 ex myweb

```
mkdir myweb
```

2. 進入資料夾，創建檔案hi.htm，並增添訊息"hi 123"

```
cd myweb
echo "hi 123" > hi.htm
```

3. 確認路徑 `pwd`

4. 啟動 Docker，在後台運行伺服器，該伺服器將監聽容器內部的80端口，並且將允許外部用戶端透過主機的8000端口訪問，將映射容器內部的/var/www/html目錄到主機上的/home/user/myweb目錄

```
docker run -dp 8000:80 -v /home/user/myweb:/var/www/html --name web1 centos:web /usr/sbin/apachectl -DFOREGROUND
```

5. 在瀏覽器上輸入自己的IP位址和端口，就可以找到hi.htm的內容

![image](https://github.com/patrick901218/Notes/assets/79677951/b1ca29f5-9ea7-497c-a24d-89683673ebce)

6. 只要修改port和名稱，即可創造出具有功能的機器

* 如

```
docker run -dp 8001:80 -v /home/user/myweb:/var/www/html --name web2 centos:web /usr/sbin/apachectl -DFOREGROUND
```

```
docker run -dp 8002:80 -v /home/user/myweb:/var/www/html --name web3 centos:web /usr/sbin/apachectl -DFOREGROUND
```

![image](https://github.com/patrick901218/Notes/assets/79677951/9fee14aa-921b-4434-858a-2faf48e9dfa8)

* 知道了這個特性之後，就可以利用腳本來實現一次創建多個網頁

### 腳本創建網頁

1. 創建腳本 create_docker_httpd.sh &

```
gedit create_docker_httpd.sh &
```

2. 內部腳本

```
#!/usr/bin/bash

for i in {1..5}
do
    portno=`expr 8000 + $i`
    docker run -d -p $portno:80 -v /home/user/myweb:/var/www/html centos:web /usr/sbin/apachectl -DFOREGROUND
done
```

3. 給與腳本權限

```
chmod +x create_docker_httpd.sh
```

4. 執行

```
./create_docker_httpd.sh
```

>> 執行結果

![image](https://github.com/patrick901218/Notes/assets/79677951/8fd9dd1a-87ea-4880-bae7-c778314db51e)

> 前面會失敗是因為我前面已經創建過了，若是為空，依舊可以創建

### 負載均衡器(Load balancer)

* 使用haproxy

1. 安裝haproxy

```
yum install haproxy openssl-devel -y
```

2. 切換到 /etc/haproxy/ 的資料夾內

```
cd /etc/haproxy/ 
```

3. 編輯 haproxy.cfg 檔

```
gedit haproxy.cfg &
```

  * 將原先的內容全部刪除，改成以下的設定，IP和埠號要更改成自己的

```
   defaults
     mode http
     timeout client 10s
     timeout connect 5s
     timeout server 10s
     timeout http-request 10s
   
   frontend myfrontend
     bind 0.0.0.0:8080
     default_backend myservers
   
   backend myservers
     balance roundrobin
     server server1 192.168.114.128:8001
     server server2 192.168.114.128:8002
     server server3 192.168.114.128:8003
     server server4 192.168.114.128:8004
     server server5 192.168.114.128:8005
```

4. 開啟haproxy

```
systemctl start haproxy
```

5. 創建五個資料夾(myweb1~myweb5)

```
mkdir myweb{1..5}
```

6. 到每個資料夾創建hi.htm，內容則是web1~....~web5

7. 修改之前的腳本

```
gedit create_docker_httpd.sh &
```

```
#!/usr/bin/bash

for i in {1..5}
do
    portno=`expr 8000 + $i`
    docker run -d -p $portno:80 -v /home/user/myweb$i:/var/www/html centos:web /usr/sbin/apachectl -DFOREGROUND
done
```

8. 執行腳本

```
./create_docker_httpd.sh 
```

![image](https://github.com/patrick901218/Notes/assets/79677951/e0e48efd-e177-4c5f-b40a-56cc6fc69ff8)

9. 執行結果

![image](https://github.com/patrick901218/Notes/assets/79677951/f96a4c71-4dd5-47c2-9f18-6ea6edb7028c)

### Docker Hub

* docker images 列出所有鏡像檔
* docker rmi centos:test 刪除所有名為"test"的鏡像檔

1. 先到 Docker Hub 註冊

2. 在終端機登入

```
docker login
```

3. 給予要上傳的鏡像檔新的名稱

* 如 58b 是要上傳的鏡像檔

```
docker tag 58b patrick901218/centos:web
```

4. 將鏡像檔備份到雲端

```
docker push patrick901218/centos:web
```