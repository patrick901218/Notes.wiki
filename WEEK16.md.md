
### ansible playbooks

* setup : 收集主機的訊息

```
ansible server1 -m setup 
```

![image](https://github.com/patrick901218/Notes/assets/79677951/f5bdb9c9-eae4-44e5-a53f-930a5685ec59)

```
ansible server1 -m setup | grep -A 3 -i "IP"
```

```
ansible server1 -m setup | grep -A 3 -i "os"
```

```
ansible server1 -m setup | grep -A 3 -i "memory"
```

* ansible 的腳本檔

## ex 1 : print Hello World

1. 編輯 `hello.yml` 檔案

```
vim hello.yml
```

```
---
- hosts: server1
  remote_user: root
  
  tasks:
    - name: hello world
      command: /usr/bin/wall hello world
```

![image](https://github.com/patrick901218/Notes/assets/79677951/5ccacb0c-099b-4bd6-9b09-46347c6c5761)

2. 執行腳本

    * -C 代表檢查

```
ansible-playbook -C hello.yml
```

## ex 2 : 自動產生網頁

1. 創建 `a.html` 網頁

```
echo "Hi" > a.html
```

2. 編輯 `test.yml` 檔案

```
vim test.yml
```

```
---
- hosts: server1
  remote_user: root
  tasks:
    - name: create new file
      file: name=/tmp/newfile state=touch
    - name: create new user
      user: name=test2 system=yes shell=/sbin/nologin
    - name: install package 
      yum: name=httpd
    - name: copy html 
      copy: src=a.html dest=/var/www/html
    - name: start service 
      service: name=httpd state=started
```

3. 執行腳本檔

```
ansible-playbook test.yml
```

## ex 3 : 忽略腳本中的錯誤

1. 編輯 `test3.yml` 檔案

    * 通常中間有錯就會停止執行腳本，就算後面程式是對的也不會繼續執行
    * 但在後方加入  || /bin/true 可讓腳本就算出錯也能繼續執行

```
vim test3.yml 
```

```
---
- hosts: server1
  remote_user: root
  tasks:
    # 省略前方的 tasks
    - name: show date
      command: date
    - name: run a shell script
      shell: /usr/bin/somecommand || /bin/true
    - name: show hostname
      command: hostname
```

2. 執行腳本

```
ansible-playbook -C test3.yml
```

> 忽視錯誤訊息

## ex 4 : Notify and Handler

* 針對不同的環境可以貼合，假設有機器已經裝了httpd並啟動伺服器，我們使用把設定檔案給機器並啟動時，就會因為它已經啟動了，所以不做更改，這邊就需要使用Notify and Handler，在完成特定事件後，強制觸發某個程序。

* 把遠端的httpd的port從80改成8080，使用playbook的方式完成

1. 創建 mytest4 資料夾並進入
```
mkdir mytest4
cd mytest4
```
2. 檢查 Client 端的 port
```
ansible server1 -m shell -a "netstat -tunlp | grep httpd"
```

3. 編輯 Client 端的 /etc/httpd/conf/httpd.conf
    * Listen 80 改為 Listen 8080

```
vim /etc/httpd/conf/httpd.conf
```

4. 編輯test4.yml檔案

```
gedit test4.yml
# 或是使用
vim test4.yml
```

```
- hosts: server1
  remote_user: root
  tasks:
    - name: copy html 
      copy: src=/etc/httpd/conf/httpd.conf dest=/etc/httpd/conf
      notify: restart httpd
      name: restart httpd
      service: name=httpd state=started
```

5. 執行剛剛寫的檔案後，觀察port是否變成8080

```
ansible-playbook -C test4.yml

ansible server1 -m shell -a "netstat -tunlp | grep httpd"
```

## ex 5 : 3 way to setup param

> `input_param.yml` : 輸入指令時裝入參數的寫法

```
---
- hosts: server1
  remote_user: root
  tasks:
  - name: install new package
    yum: name={{ pkgname }}  # 這邊放入變數

  handlers:
    - name: restart httpd
      service: name=httpd state=started
```

`-e` : 指定environment

ansible-playbook -e pkgname=vsftpd test.yml

> `custom_param.yml` : 自定義變數，變數定義在文件vars裡面

![image](https://github.com/patrick901218/Notes/assets/79677951/118d1742-209d-48bc-9804-f8c7537917b6)

```
---
- hosts: server1
  remote_user: root
  vars:
  - pkgname1: vsftpd
  - pkgname2: httpd
  tasks:
  - name: install new package
    yum: name={{ pkgname1 }}
  - name: install new package
    yum: name={{ pkgname2 }}

  handlers:
    - name: restart httpd
      service: name=httpd state=started
```

> 3. 在host裡面設定參數

共三種，三種的優先順序為`自定義var>指令輸入>設定在hosts裡面`(順序排列)

## ex 6 : install muti package

```
- hosts: server1
  vars:
  - pkgname1: vsftpd
  - pkgname2: joe
  tasks:
  - name: install muti package
    yum: 
      name:
        - {{ pkgname1 }}
        - {{ pkgname2 }}
      state: present
```