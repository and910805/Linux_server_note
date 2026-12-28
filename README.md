# Linux 伺服器原理｜DNS、郵件與網站架構筆記

**共同整理　李軒豪、Eric Chuang**　·　2022 年課程筆記

一台電腦輸入網址後，名稱怎麼變成 IP？網站收到請求後，哪台機器負責回應？這份筆記以分工的 Linux 主機說明名稱解析、郵件收送、網站服務與資料庫之間的關係。

## 依角色查找筆記

| 角色 | 負責的事 | 章節 |
| --- | --- | --- |
| 主機 A | 名稱解析與 DNS 服務 | [正向解析](#dns-正向解析) · [反向解析](#dns-反向解析) · [Unbound](#unbound) |
| 主機 B | 郵件收送與網域識別 | [郵件伺服器](#email-server) · [SPF](#spf) · [DKIM](#dkim) · [Dovecot](#dovecot) |
| 主機 C | 提供網頁及處理動態內容 | [網頁伺服器](#web-server) · [HTTPD](#httpd) · [動態網頁](#動態網頁) |
| 主機 D | 分配網站請求 | [HAProxy](#負載平衡haproxy) |
| 資料庫 | 支援動態網站的資料存取 | [資料庫筆記](#db) |

## 先了解課堂環境

實驗另有 bastion 管理主機與 workstation 工作站。閱讀時可先按角色畫出自己的對照表，再往下看每台機器的設定。筆記中的主機名稱、網段、帳號與設定值僅供理解課堂脈絡，請勿直接套用到正式系統。套件版本與服務預設值也可能已變更。

> 公開版以文件範例網域和示意位址取代原實驗環境的資料。課程內容跨多堂實驗，範例中的服務角色會隨單元調整。設定片段用來說明概念，實際環境的網路與權限需另行規劃。

## dns setup notes

### universal

- change resolv.conf to new dns server

```bash
vim /etc/resolv.conf
```

### file: /etc/resolv.conf

```apacheconf
ip = 192.0.2.10 
#dns server
```

### workstation

```bash
# 使用授權的課程帳戶
```

### servera

```bash
$yum install bind-chroot.x86_64 # install bind
$systemctl start named # start bind
$systemctl enable named # enable bind
$systemctl status named # check bind status
$firewall-cmd --list-all # check firewall status
$firewall-cmd --permanent --add-service=dns # add dns service to firewall
$firewall-cmd --reload # reload firewall
$firewall-cmd --list-all # check firewall status ps: dns should be added
$systemctl restart named-chroot # restart bind
$vim /etc/named.conf # edit named.conf
```

### file: /etc/named.conf

```bash
options : listen-on port 53 { 192.0.2.10 }; #ip of servera
options : allow-query{any;}; # allow any ip to query#考試是會規定只有一個server可以使用
#讓slave那台server對外，達到安全
```

使用host指令查看dns server是否正常

```bash

$host www.example.org

```

### servera

編輯 `named.conf` 檔案，增加新的 zone

```bash
$systemctl restart named-chroot #restart bind
$vim /etc/named.zones # or edit named.rfc1912.zones
```

### file: /etc/named.zones

```apacheconf
zone "example.org" IN {
    type master;
    file "example.org.zone";
    };
```

>上面的 `example.org` 是我們要設定的網域名稱，`example.org.zone` 是我們要設定的網域名稱的 zone 檔案。</br>
>名子可以自己取，但是要注意的是，檔案的副檔名要是 `.zone`。

### servera

```bash
cd /var/named
cp named.empty example.org.zone #這裡用複製的方式可以避免打錯字，然後後面的檔案名稱要跟上面的 zone 檔案名稱一樣
chgrp named example.org.zone #修改檔案的群組
vim example.org.zone #編輯 zone 檔案
```

### file: /var/named/example.org.zone

```bash
$TTL 3600 #TTL是指定這個檔案的資料的有效時間，也就是說，如果你的網域名稱的 IP 有變動，那麼這個檔案的資料就會在 3600 秒後失效，會需要重新請求 DNS server。
$ORIGIN example.org. #若以下網址沒有以 . 結束，將會自動接上 $ORIGIN。
@ IN SOA dns.example.org. hostmaster.example.org. (
    2022103101 ; serial #這個是指定這個檔案的版本，每次修改完這個檔案後，都要將這個數字加一，這樣才能讓 DNS server 知道這個檔案有更新。
    3H ; refresh #slave 每隔這段時間就會確認 master’s Serial。
    15 ; retry #slave 無法連結 master 時，要隔多久重試。
    1W ; expire #slave 無法連結 master 時，要等多久才會判斷 master 已經死亡。
    1D ; minimum #代表這份 noze file 中所有 record 的內定 TTL 值，也就是這份資料的暫存時間不會超過這個時間。
    )
        NS @
        A 192.0.2.10
www     IN A    192.0.2.11
mail    IN A    192.0.2.11
mail    IN MX   10 mail.example.org.
```


### servera

```bash
$systemctl restart named-chroot #restart bind
$systemctl status named-chroot #check bind status
```

### workstation

```bash
$host www.example.org #check dns server
```

如果成功的話，會看到類似這樣的結果，這樣就代表 dns server 已經設定完成了。

```bash
www.example.org has address 
```

***

## DNS 正向解析

### servera

```bash
$vim /var/named/example.org.zone #編輯 zone 檔案
```

### file: /var/named/example.org.zone

```bash
$TTL 3600 #TTL是指定這個檔案的資料的有效時間，也就是說，如果你的網域名稱的 IP 有變動，那麼這個檔案的資料就會在 3600 秒後失效，會需要重新請求 DNS server。
$ORIGIN example.org. #若以下網址沒有以 . 結束，將會自動接上 $ORIGIN。
@ IN SOA dns.example.org. hostmaster.example.org. (
    2022103101 ; serial #這個是指定這個檔案的版本，每次修改完這個檔案後，都要將這個數字加一，這樣才能讓 DNS server 知道這個檔案有更新。
    3H ; refresh #slave 每隔這段時間就會確認 master’s Serial。
    15 ; retry #slave 無法連結 master 時，要隔多久重試。
    1W ; expire #slave 無法連結 master 時，要等多久才會判斷 master 已經死亡。
    1D ; minimum #代表這份 noze file 中所有 record 的內定 TTL 值，也就是這份資料的暫存時間不會超過這個時間。
    )
        NS @
        A 192.0.2.10
www IN  A 192.0.2.11
db  IN  A 192.0.2.12
mail IN A 192.0.2.13
```

### servera

```bash
$systemctl restart named-chroot #restart bind
$systemctl status named-chroot #check bind status
```

### workstation

```bash
$host www.example.org #check dns server
$host example.org #check dns server
```

***

## DNS 反向解析

### servera

現在要去 `/etc/named.conf` 設定反向解析的設定檔。

```bash
$vim /etc/named.conf
```

### file: /etc/named.conf

```apacheconf
zone "2.0.192.in-addr.arpa" IN {
    #注意 這裡的IP要反過來寫
    type master;
    file "example.rr.file";
};
```

### servera

```bash
$cp /var/named/named.empty /var/named/example.rr.file #複製一個空的檔案
$chgrp named /var/named/example.rr.file #修改檔案的群組
$vim /var/named/example.rr.file #編輯反查檔案
```

### file: /var/named/example.rr.file

```bash
$TTL 3H
$ORIGIN 2.0.192.in-addr.arpa. #注意 這裡的IP要反過來寫
@       IN SOA example.org. example.org. (
        2021103101 ; serial
        3H ; refresh
        15 ; retry
        1W ; expire
        1D ; minimum
        )
        NS example.org.
10      IN PTR dns.example.org.
11      IN PTR www.example.org.
12      IN PTR db.example.org.
13      IN PTR mail.example.org.
```

### servera

```bash
$systemctl restart named-chroot #restart bind
$systemctl status named-chroot #check bind status
```

### workstation

測試反向解析

```bash
$host db.example.org
>> db.example.org has address 192.0.2.12
$host 192.0.2.12 #用反向解析查詢網域名稱
>> 12.2.0.192.in-addr.arpa domain name pointer db.example.org.
```

**小記**

> 考試的時候好像會需要再用server b 開一個dns server，然後把server c 的dns server改成server b的ip。

***
## Slave主僕伺服器
### serverb
```bash
$yum install bind-chroot.x86_64 # install bind
$systemctl start named # start bind
$systemctl enable named # enable bind
$systemctl status named # check bind status
$firewall-cmd --list-all # check firewall status
$firewall-cmd --permanent --add-service=dns # add dns service to firewall
$firewall-cmd --reload # reload firewall
$firewall-cmd --list-all # check firewall status ps: dns should be added
$systemctl restart named-chroot # restart bind
$vim /etc/named.conf # edit named.conf
```
### file: /etc/named.conf #serverb

```bash
options : listen-on port 53 { 192.0.2.11; }; #ip of servera
options : allow-query{any;}; # allow any ip to query
zone "example.org" IN {#正查
    type slave;
    file "example.org.zone";
    masters{192.0.2.10; };
    };
zone "2.0.192.in-addr.arpa" IN {#反查
    type slave;
    file "example.rr.zone";
    masters{192.0.2.10; };
    };
```
### file: /etc/named.conf #servera
```bash
zone "2.0.192.in-addr.arpa" IN {
    #注意 這裡的IP要反過來寫
    type master;
    file "example.rr.file";
    allow-transfer{192.0.2.11}#serverb的ip
};
zone "example.org" IN {
    type master;
    file "example.org.zone";
    allow-transfer{192.0.2.11}#serverb的ip
    };
```
### Serverb
```bash
$systemctl restart named-chroot
```
### workstation
```bash
$vim /etc/resolv.conf
改成b的ip
$host 192.0.2.10
```
## Unbound

`bind` 跟 `unbound` 都是 dns server，但是 `bind` 會有一些問題，所以我們會用 `unbound` 來取代 `bind。`

### workstation

先把 workstation 的 dns server 改成 serverc 的 ip

```bash
$vim /etc/resolv.conf #編輯 resolv.conf
```

### file: /etc/resolv.conf

```apacheconf
nameserver 192.0.2.12
```

### workstation

檢查是否有改成功

```bash
$hose www.example.org
>> www.example.org has address ip
```

### server c

安裝 unbound

```bash
$yum install unbound #安裝 unbound
$systemctl start unbound #啟動 unbound
$systemctl enable unbound #設定 unbound 開機自動啟動
$systemctl status unbound #檢查 unbound 狀態
$firewall-cmd --permanent --add-service=dns #開啟防火牆的 dns 服務
$firewall-cmd --reload #重新載入防火牆
$unbound-control-setup #設定 unbound
```

更改 unbound 的設定檔

```bash
$vim /etc/unbound/unbound.conf
```

### file: /etc/unbound/unbound.conf

```apacheconf
interface: 192.0.2.12 #設定 unbound 的 ip#49
access-control: 192.0.2.0/24 allow #允許的IP#255
forward-zone:#874
    name: "example.org"
    forward-addr:192.0.2.10 
    #(servera的ip)
```

### server c

```bash
$unbound-checkconf #檢查設定檔
$systemctl restart unbound #restart unbound
$systemctl status unbound #check unbound status
$unbound-control dump_cache #查看 unbound 的 cache
$unbound-control dump_cache | grep example.org #查看 example.org 的 cache
$unbound-control flush_cache #清除 unbound 的 cache
$unbound-control dump_cache > test.dnsdump #清除 unbound 的 cache
#導出的位置可以換成其他地方
$unbound-control load_cache < test.dnsdump #導入 unbound 的 cache
```

> Tips: 如果覺得沒有清除成功，可以用 `systemctl restart unbound` 來重啟 unbound。

### workstation

用 `dig` 測試 unbound 是否有正常運作

```bash
$dig www.example.org
```

成功的話會顯示

```bash
; 範例輸出省略工具版本資訊

```

這樣開頭的字串。

#### 正向查詢

```bash
$dig www.example.org
```

***

## Email Server

課堂使用 Postfix 與 Dovecot。前者處理郵件傳送與投遞，後者讓使用者讀取信箱內容。先區分郵件網域、收信主機與郵件用戶端，就比較容易看懂郵件在哪一步出現問題。

| 元件 | 觀察重點 |
| --- | --- |
| MX 記錄 | 收件網域指定哪台主機負責接收郵件 |
| 位址記錄 | 這台郵件主機的名稱能否解析 |
| Postfix | 是否接受指定網域，郵件如何進入佇列與信箱 |
| Dovecot | 用戶端看到的信箱位置與投遞位置是否一致 |

### serverb

安裝 `postfix`

```bash
$yum install postfix #安裝 postfix
$systemctl start postfix #啟動 postfix
$systemctl enable postfix #設定 postfix 開機自動啟動
$systemctl status postfix #檢查 postfix 狀態
```

### servera

開一個網址為 `mail.example.org` 的網站，並且把 `mail.example.org` 的 A 記錄指向 `serverb` 的 ip。

```bash
$vim /var/named/example.org.zone #編輯 zone 檔
```

### file: /var/named/example.org.zone

```bash
$TTL 3H
$ORIGIN example.org.
@       IN SOA @ example.org. (
                        2022111301 ; serial
                        3H ; refresh
                        1H ; retry
                        1W ; expire
                        1D ) ; minimum
        NS      @
        A       192.0.2.10

www     IN A    192.0.2.11
mail    IN A    192.0.2.11
mail    IN MX   10 mail.example.org.
```

### servera

```bash
$systemctl restart named #restart named
```

### serverb

```bash
$host mail.example.org #檢查 dns 是否有設定成功
$vim /etc/postfix/main.cf #編輯 postfix 的設定檔
```

### file: /etc/postfix/main.cf

```apacheconf
myhostname = mail.example.org #設定主機名稱#95
mydomain = example.org #設定 domain#102
myorigin = $mydomain #設定 origin#117
inet_interfaces = $myhostname #設定網路介面#133
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain #設定目的地
mynetworks = 127.0.0.0/8 # 課堂示例僅列本機回送網段
```


## Postfix 更改變數

修改設定前先保留原始組態與當前有效值。將主機名稱、網域、收件範圍分開核對，避免把允許接收的目的網域和允許轉送郵件的來源混在一起。測試時只用授權的實驗信箱，不在筆記記錄信箱識別和密碼。

## SPF

SPF 讓收件端依寄件網域的 DNS 政策，判斷連線來源是否被授權。這項檢查針對郵件傳送過程使用的身分，不能單靠 SPF 結果判斷信件內容是否可信。

## DKIM

寄件端使用私鑰為選定的標頭與信件內容簽章，收件端從 DNS 取得對應的公鑰來驗證。閱讀實驗結果時，請分清楚簽章所屬網域與選擇器，並確認哪些欄位受到簽章保護。私鑰只保留在受管理的寄件環境。

## dovecot

IMAP 可讓用戶端在伺服器上同步郵件和資料夾，POP3 則偏重收取郵件。實驗時先對照服務的監聽設定、信箱位置與存取權限，再用測試信箱確認投遞和收信。公開版省略實際登入紀錄。

## web server

- workstation
- servera (dns server)
- serverc (web server)

## httpd

### serverc

```bash
$yum install httpd #安裝 httpd
$systemctl start httpd #啟動 httpd
$systemctl status httpd #檢查 httpd 狀態
$systemctl enable httpd #設定 httpd 開機自動啟動
```

### servera

```bash
$vim /var/named/example.org.zone #編輯 example.org.zone
```

### file: /var/named/example.org.zone

```apacheconf
$TTL 3H
$ORIGIN example.org.
@       IN SOA @ example.org. (
                        2022112201 ; serial
                        3H ; refresh
                        1H ; retry
                        1W ; expire
                        1D ) ; minimum
        NS      @
        A       192.0.2.10

mail    IN A    192.0.2.11
mail    IN MX   10 mail.example.org.
        IN TXT  "v=spf1 a mx ip4:192.0.2.0/24 ~all"

www     IN A    192.0.2.12
#192.0.2.12 是 web server 的 IP
```

### servera

```bash
$systemctl restart named #restart named
$systemctl status named #檢查 named 狀態
```

### serverc

```bash!
$host www.example.org #需指到12
$firewall-cmd --permanent --add-service=http #設定防火牆
$firewall-cmd --permanent --add-service=https #設定防火牆
$firewall-cmd --reload #重新載入防火牆
$cd /var/www/html/
$vim index.html #編輯 index.html
    Hello!
$vim /etc/httpd/conf/httpd.conf
    可以在這裡改更目錄
    Listen 192.0.2.12:80#45
    ServerAdmin demo@example.org#89
```
### servera
```bash
$vim /etc/named.conf 
$copy =>zone"example.org"
$cd /var/named
# 依照第二個測試站的實際網域，建立獨立的 DNS 區域檔
$chgrp named example.org.zone
$vim example.org.zone 記得去改成family
$systemctl restart named-chroot
```

### serverc

```bash
$host www.example.org #要找的到and lab-demo
$cd /var/www/html
$mkdir lab-demo#資料夾名稱
$mkdir family
$cd lab-demo
$vim index.html
    lab-demo
$cd ../family
$vim index.html
    family
$cd /etc/httpd/conf.d
$vim lab-demo.conf
```
### /etc/http/conf.d/lab-demo.conf 
```
<Directory /var/www/html/lab-demo>
    AllowOverride None
    Require all granted
</Directory>
<VirtualHost *:80>
    DocumentRoot /var/www/html/lab-demo
    ServerAdmin demo@example.org
    ServerName www.example.org
    Errorlog "logs/lab-demo_error.log"
    CustomLog "logs/lab-demo_access.log"combined
</VirtualHost>
```
### serverc
```bash
$cp lab-demo.conf family.conf
$vim  family.conf
    修改成family
$systemctl restart httpd

```
### workstation

```bash
$curl http://www.example.org #測試 httpd
```

或是開firefox瀏覽器，輸入網址 http://www.example.org

### serverc

```bash
vim /etc/httpd/conf/httpd.conf #編輯 httpd.conf
```

### file: /etc/httpd/conf/httpd.conf

```apacheconf
ServerAdmin demo@example.org
```
### serverc

```bash
$systemctl restart httpd #restart httpd
$systemctl status httpd #檢查 httpd 狀態
```


如果在 `/var/www/html/` 目錄以外的地方建立html檔案，需要修改 `/etc/httpd/conf/httpd.conf` 的路徑設定，跟SELinux的設定。


## 動態網頁


serverc
```bash
$yum install php
$yum install php*
$vim /etc/httpd/conf/httpd.conf 
    index.php index.html #167
$systemctl restart httpd #restart httpd
$cd /var/www/html/lab-demo
$vim index.php
```
```php
<?php
    phpinfo()
?>
```
## nginx 裝在serverc要記得關httpd
```bash
systemctl stop httpd
systemctl disable httpd
yum install nginx
systemctl restart nginx
systemctl enable nginx
cd /usr/share/nginx/html#放網站的位置
```
兩個資料夾根目錄設定 
vim /etc/nginx/nginx.conf
```nginx
server{
    listen 80;
    server_name www.example.org;
    root /var/www/html/lab-demo;
}
server{
    listen 80;
    server_name www.example.org;
    root /var/www/html/family;
}
```
```bash
systemctl restart nginx
```
## HTTPS 憑證

憑證用來協助瀏覽器確認服務身分。將網站名稱、虛擬主機和憑證中的主體替代名稱放在一起檢查。

1. 確認用戶端瀏覽的名稱由憑證涵蓋。
2. 核對伺服器提供的憑證鏈和有效期限。
3. 確認 HTTPS 對應到預期的網站，並檢查 HTTP 重新導向目的地。

憑證與私鑰用途不同。文件可以說明憑證的角色和維護週期，私人金鑰、帳戶識別與連線資料應留在受控環境。

## varnish  反向代理 
### serverc
```bash
$yum install varnish
$systemctl restart varnish
$cd /etc/httpd/conf
$vim httpd.conf
    Listen 8888#45
$cd ../conf.d
$mv lab-demo.conf lab-demo.bak
$mv family.conf family.bak
$cd /var/www/html
$vim index.html
    hello!
$semanage port -a -t http_port_t -p tcp 8888
$systemctl stop nginx
$systemctl restart httpd
$firewall-cmd --add-port=8888/tcp
#上網http://www.example.org:8888
$cd /etc/systemd/system/
$mkdir varnish.service.d
$cd varnish.service.d
$vim httpport.conf
    [Service]
    ExecStart=
    ExecStart=/usr/sbin/varnishd -a :80 -f /etc/varnish/default.vcl -s malloc,256m
$systemctl daemon-reload#重載設定
$systemctl restart varnish
$firewall-cmd --permanent --add-service=http
$firewall-cmd --reload
$setsebool -P varnishd_connect_any on#這個bool打開
$cd /etc/varnish
$vim default.vcl
    8888 #18
$systemctl restart varnish#可以www.example.org查查看
$firewall-cmd --remove-port=8888/tcp
```
## 負載平衡haproxy

### serverb
```bash
$yum isntall haproxy
$cd /etc/haproxy
$vim haproxy.cfg
    bind *:80#68
    default_backend 改lab-demo#73
    
    backend lab-demo
        balance roundrobin
        server www1 192.0.2.12
        server www2 192.0.2.13
$systemctl restart haproxy
$firewall-cmd --permananent --add-service=http
$firewall-cmd --reload
```
### servera
```bash
cd /var/named
vim lab-demo
改www 11
```
### serverc
```bash
$firewall-cmd --permanent --add-source=192.0.2.11 --zone=internal
$firewall-cmd --permanent --add-service=http --zone=internal
$firewall-cmd --reload
```
### serverd
```bash
$vim /etc/resolv.conf
    改10
$yum install httpd
$systemctl restart httpd
$cd /var/www/html
$vim index.html
        123456
$firewall-cmd --permanent --add-source=192.0.2.11 --zone=internal
$firewall-cmd --permanent --add-service=http --zone=internal
$firewall-cmd --reload    
```
### serverb
```bash
$curl http://192.0.2.13/#可以去做測試
```
## DB

資料庫單元記錄 MariaDB 的基本操作、帳號權限與備份還原。以一份虛構的課程清單為例，先建立測試資料，再比較每個操作前後的筆數和內容。

| 操作 | 課堂練習 | 如何確認 |
| --- | --- | --- |
| INSERT | 新增一堂「網頁原理」 | 清單增加一列 |
| SELECT | 只看課程名稱 | 回傳值符合條件，原資料不變 |
| UPDATE | 將該課程改名為「網站服務原理」 | 只變更目標資料列 |
| DELETE | 移除本次建立的測試課程 | 筆數回到原本的數量 |

### 帳號與權限

依用途分開資料庫管理、應用程式和唯讀查詢角色。先列出各角色需要的資料表與操作，再逐項核對有效權限。課堂使用的登入資料已從本頁範例移除。

### 備份與還原

備份前先記錄資料庫版本、資料表清單與測試資料筆數。將備份還原到獨立的測試環境，核對結構、字元編碼、筆數與代表性查詢，最後以應用程式確認資料可正常讀取。
