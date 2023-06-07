### Zabbix

> Applications

* 為大分類
* 有分成CPU、磁碟、檔案系統、網路卡、儲存等等，共17個項目

> Item

* Applications底下的細項
* 舉例 : CPU interrupt time、CPU guest time等等
* 若是別人有做好的就能用，若是沒有可以自己再加

> Triggers

* 設定如果有發生嚴重的事來觸發並通知
* 舉例 : CPU 過載、磁碟空間不足
* 發送 Email 或 Line 來通知

> 查看監控項

* Monitoring -> Hosts -> 確認要查看的主機的 Graphs 欄位

> 手動配置監控的 items 用 Triggers 偵測，並用 Gmail 發送警告訊息

1. 先將原本有 Templates 的 Host 刪除，重新生成一個沒有 Templates 的 Host 

2. Configuration -> Hosts -> 要監控主機的 Items 欄位 -> create item

   * 在生產線上 Update interval 最好設置30秒或1分鐘

   ```
   Name : CPU utilization rate
   Key : system.cpu.util[,idle]
   Type of information : Numeric(float)
   Units : %
   Update interval(回傳的頻率) : 1s
   ```

    * CPU utilization rate -> Preprocessing

```
Name : JavaScript
Parameters : return 100 - value
```

手動查詢 `zabbix_get -s 192.168.114.129 -p 10050 -k "system.cpu.util[,idle]"`

3. 點選 CPU utilization rate -> test -> Get value

4. Configuration -> Hosts -> 要監控主機的 Triggers 欄位 -> Create trigger

```
Name : CPU utilization rate > 5% in one minute
Severity : Warning
Expression : {Centos7-2:system.cpu.util[,idle].avg(1m)}>=5
```

* Expression -> Add

```
Item : Centos7-2: CPU utilization rate
Function : avg() - Average value of a period T
Last of (T) : 1m
Result : >= 5
```

5. 測試

* 在 client 端使用
```
cat /dev/urandom | md5sum
```

> Monitoring -> Dashboard 觀看狀態