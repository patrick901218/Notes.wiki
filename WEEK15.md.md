### Ansible

* 列出ansible中的主機

```
ansible servers --list-hosts
```

* 主機上執行 id user | grep group 查找使用者所屬的群組信息

```
ansible servers -m shell -a "id user | grep group"
```

* 查找名為 "ens33" 的網絡詳細信息。

```
ansible servers -m shell -a "ifconfig | grep -A 5 ens33"
```

* 將hi寫入一個a.txt中
    * 使用 > 就要使用 shell
```
ansible servers -m shell -a "echo hi > /tmp/a.txt"
```

* 檢查檔案
    * 在tmp資料夾執行，檢查是否存在檔案/etc/passwd。如果該檔案存在則不會執行命令，因為使用了creates。這有助於避免重複執行，如果該檔案不存在，則執行 echo hi

```
ansible servers -m shell -a "chdir=/tmp creates=/etc/passwd echo hi"
```

    * 在tmp資料夾執行，並檢查是否存在檔案/etc/passwd。如果該檔案存在，則執行 echo hi

``` 
ansible servers -m shell -a "chdir=/tmp removes=/etc/passwd echo hi"
```

* 在遠程主機上執行本地主機上的腳本文件。通過指定腳本的路徑和參數，您可以在遠程主機上執行腳本並處理相應的操作

```
ansible server1 -m script -a "./a.sh"
```

```
ansible server1 -m script -a "./b.sh"
```

    * b . sh

```
result=`ifconfig | grep -A 5 ens33 | grep inet | grep -v inet6 | awk '{print $2}'`
echo $result
```

* 遠端安裝

```
ansible server1 -m yum -a "name=httpd state=latest"
```

* 遠端查詢是否安裝

```
ansible server1 -m shell -a "rpm -qa | grep httpd"
```

* 遠端移除
```
ansible server1 -m yum -a "name=httpd state=absent"
```

* 遠端複製
    * backup=yes 若是檔案已經存在則會進行備份
```
ansible server1 -m copy -a "src=/root/1.txt dest=/tmp/hi.txt backup=yes mode=664 owner=user group=user"
```

* 從遠端抓檔案到本地

```
ansible server1 -m fetch -a "src=/etc/passwd dest=/root"
```

* 創建了一個名為test.txt的檔案，並將其所有者設為"user"，所屬群組設置為"user"，檔案權限設為666。

```
ansible server1 -m file -a "path=/tmp/test.txt owner=user group=user mode=666"
```

* 修改資料夾屬性

```
ansible server1 -m file -a "path=/tmp/testdir mode=700"
```

![image](https://github.com/patrick901218/Notes/assets/79677951/c9fcc225-8d90-4841-b335-9f5522e5d0a9)

* 創建了一個1.txt的連結，連結到 /tmp/testdir 目錄。

```
ansible server1 -m file -a "src=/tmp/testdir name=/root/1.txt state=link"
```

* 遠端開啟 Httpd Server

```
ansible server1 -m service -a "name=httpd state=started"
```

* 本地訪問目標 IP 地址

```
192.168.114.130
```

![image](https://github.com/patrick901218/Notes/assets/79677951/5ae97f1d-ac92-454f-bab0-19d5e88fac5d)

* 新增群組

```
ansible server1 -m group -a "name=testgroup"
```

* 群組新增使用者

```
ansible server1 -m user -a "name=testuser group=testgroup uid=1100 comment='peter' home=/home/testuser"
```

* 刪除使用者

```
ansible server1 -m user -a "name=testuser state=absent"
```

* 刪除群組

```
ansible server1 -m group -a "name=testgroup state=absent"
```

* 測試使用者有沒有存在(2個方法)

```
ansible server1 -m user -a "id user"
```

```
ansible server1 -m user -a "getent passwd user"
```

* 同時安裝

```
ansible server1 -m yum -a "name=httpd,vsftpd state=present"
```

* 同時查詢兩個套件是否安裝成功

    * && 第一個成功才會執行第二個
    * || 第一個成功則不會執行第二個
    * ; 兩個都會執行

```
ansible server1 -m shell -a "rpm-qa | grep httpd; rpm -qa | grep vsftp"
```

> Pratice

* 將埠號改成8080

1. 將檔案拷貝回本地

```
ansible server1 -m fetch -a "src=/etc/httpd/conf/httpd.conf dest=/root"
```

2. 編輯 httpd.conf > port 改成 8080

```
vim 192.168.114.130/etc/httpd/conf/httpd.conf
```

`listen 8080`

3. 將檔案複製回去

```
ansible server1 -m copy -a "src=/root/192.168.114.130/etc/httpd/conf/httpd.conf dest=/etc/httpd/conf/httpd.conf"
```

![image](https://github.com/patrick901218/Notes/assets/79677951/239aa8f6-7cc0-4a55-82bf-7417b9a3f56d)

4. 遠端重啟 server1 的 httpd

```
ansible server1 -m service -a "name=httpd state=restarted"
```

5. 查看 server1 的 8080 port

```
curl 192.168.114.130:8080
```

![image](https://github.com/patrick901218/Notes/assets/79677951/5fdbd3f2-5603-4856-984f-29117c338348)
