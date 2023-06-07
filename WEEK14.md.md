

### Ansible

### Ansible

* 基於 SSH 來做維護和管理

1. 分別設定3台虛擬機的 hostname 為centos7-1、centos7-2、centos7-3

   ```sh
   hostnamectl set-hostname centos7-1
   bash
   ```

2. 生成金鑰(公私鑰)

   ```sh
   ssh-keygen
   ```

3. 查看各虛擬機的 IP

   ```sh
   ifconfig
   ```

4. 編輯 /etc/hosts 檔案

   ```sh
   vim /etc/hosts
   ```

   ```sh
   192.168.114.128 centos7-1
   192.168.114.129 centos7-2
   192.168.114.130 centos7-3
   ```

5. 將本地用戶的公鑰複製到遠程主機上的指定用戶帳號中

   * 另外兩台虛擬機

   ```sh
   ssh-copy-id root@centos7-2
   ssh-copy-id root@centos7-3
   ```

6. 遠端登入 centos7-2、centos7-3

   ```sh
   ssh root@centos7-2
   ssh root@centos7-3
   ```

![image](https://github.com/patrick901218/Notes/assets/79677951/150c14b4-96f6-41e4-9ca4-4bd25f9fed37)

7. 新增網路位置到 /etc/ansible/hosts

```
[server1]
192.168.114.129

[server2]
192.168.114.130

[servers]
192.168.114.129
192.168.114.130
```
8. 檢查有無回應 `ansible servers -m ping`

![image](https://github.com/patrick901218/Notes/assets/79677951/bc0826e1-489b-4f6b-b5f9-f48a1531127b)

> 第一台虛擬機關機中

9. 列出 ansible 有支援的模組

```
ansible-doc -l
```

10. 指定 server1 執行 ifconfig 的指令並回傳結果

* command 只能執行簡單的指令
* 並不是所有指令都能用command，例如 > 、 | 就沒辦法使用 command

```
ansible server1 -m command -a "ifconfig"
```

![image](https://github.com/patrick901218/Notes/assets/79677951/e631703a-1313-4015-9d8b-d5f82644526d)

* 也可以執行只擷取ens33

```
ansible servers -m command -a "ifconfig ens33"
```

* 執行 Shell指令

    * 可執行較複雜的指令
    * 可使用 | 功能

```
ansible servers -m shell -a "ifconfig ens33 | grep inet"
```

![image](https://github.com/patrick901218/Notes/assets/79677951/cb2f3b63-990c-43ae-9e92-a6292ce23331)


11. 查看 Shell 指令的用法

```
ansible-doc -s shell
```

12. 查詢當前資料夾 pwd

```
ansible servers -m shell -a "pwd"
```

13. 切換到 tmp 資料夾

```
ansible servers -m shell -a "chdir=/tmp pwd"
```

14. 檢查檔案 /tmp/a 是否存在，如果存在則執行 ls -l 命令

```
ansible servers -m shell -a "creates=/tmp/a ls -l"
```

15. 在 /var/log 資料夾中執行命令 ls -l | grep log

```
ansible servers -m shell -a "chdir=/var/log cmd='ls -l | grep log'"
```

![image](https://github.com/patrick901218/Notes/assets/79677951/0bef3fdf-995c-4023-adc5-a3adb73483d3)
