---
title: UBUNTU LINUX模擬機基本指令

---

# 🐧 Ubuntu Linux Server 完整指令大全

> Linux 基礎、伺服器管理、資安攻擊與防禦實戰筆記

---

# 📑 目錄

1. 系統基本操作
2. 檔案與資料夾管理
3. 使用者與權限管理
4. APT 套件管理
5. 系統資訊查看
6. 程序管理
7. 網路基本指令
8. SSH 遠端連線
9. 防火牆 UFW
10. Nginx 網頁伺服器
11. 壓縮與解壓縮
12. 磁碟與掛載
13. 基本資安攻擊指令
14. 網路掃描 Nmap
15. Web 安全測試
16. 封包分析
17. 密碼安全測試
18. 系統防禦指令
19. SSH 安全防禦
20. 日誌分析
21. Fail2ban 防禦
22. 系統安全檢查
23. CTF 與資安工具
24. 資安學習路線

---

# 一、系統基本操作

## 1.1 常用指令

| 指令 | 功能 |
|---|---|
| `pwd` | 顯示目前所在路徑 |
| `ls` | 查看目錄內容 |
| `ls -l` | 詳細列出檔案 |
| `ls -a` | 顯示隱藏檔案 |
| `ls -la` | 顯示所有檔案與詳細資訊 |
| `cd` | 切換目錄 |
| `cd ..` | 回到上一層 |
| `cd ~` | 回到使用者家目錄 |
| `clear` | 清除終端機畫面 |
| `history` | 查看歷史指令 |
| `man` | 查看指令說明 |
| `whoami` | 查看目前使用者 |

## 1.2 常用範例

```bash
pwd
ls -la
cd /home
cd ..
cd ~
clear
history
man ls
whoami
```

---

# 二、檔案與資料夾管理

## 2.1 常用指令

| 指令 | 功能 |
|---|---|
| `mkdir` | 建立資料夾 |
| `mkdir -p` | 建立多層資料夾 |
| `touch` | 建立空白檔案 |
| `cp` | 複製檔案 |
| `cp -r` | 複製資料夾 |
| `mv` | 移動或重新命名 |
| `rm` | 刪除檔案 |
| `rm -r` | 刪除資料夾 |
| `cat` | 查看檔案內容 |
| `less` | 分頁查看檔案 |
| `head` | 查看檔案前幾行 |
| `tail` | 查看檔案後幾行 |
| `nano` | 編輯檔案 |
| `find` | 搜尋檔案 |

## 2.2 常用範例

```bash
mkdir practice
mkdir -p project/logs

touch test.txt

cp test.txt backup.txt
cp -r project project_backup

mv test.txt new.txt

cat new.txt
less new.txt

head new.txt
tail new.txt

nano new.txt
```

## 2.3 搜尋檔案

```bash
find /home -name "*.txt"
```

搜尋日誌：

```bash
find /var/log -type f
```

---

# 三、使用者與權限管理

## 3.1 常用指令

| 指令 | 功能 |
|---|---|
| `whoami` | 查看目前使用者 |
| `id` | 查看 UID 與群組 |
| `groups` | 查看使用者群組 |
| `sudo` | 使用管理員權限 |
| `adduser` | 新增使用者 |
| `passwd` | 修改密碼 |
| `chmod` | 修改檔案權限 |
| `chown` | 修改檔案擁有者 |
| `umask` | 查看預設權限遮罩 |

## 3.2 使用者操作

```bash
whoami
id
groups
```

新增使用者：

```bash
sudo adduser student
```

修改密碼：

```bash
sudo passwd student
```

## 3.3 檔案權限

```bash
ls -l
```

修改權限：

```bash
chmod 755 script.sh
```

修改擁有者：

```bash
sudo chown student:student file.txt
```

### 權限說明

| 符號 | 意義 |
|---|---|
| `r` | 讀取 Read |
| `w` | 寫入 Write |
| `x` | 執行 Execute |

---

# 四、APT 套件管理

Ubuntu 使用 APT 管理軟體套件。

## 4.1 常用指令

| 指令 | 功能 |
|---|---|
| `apt update` | 更新套件列表 |
| `apt upgrade` | 更新已安裝套件 |
| `apt install` | 安裝軟體 |
| `apt remove` | 移除軟體 |
| `apt search` | 搜尋套件 |
| `apt list --installed` | 查看已安裝套件 |

## 4.2 常用範例

```bash
sudo apt update
sudo apt upgrade
```

安裝工具：

```bash
sudo apt install nmap
sudo apt install curl
sudo apt install wget
sudo apt install net-tools
```

移除套件：

```bash
sudo apt remove nmap
```

搜尋套件：

```bash
apt search wireshark
```

---

# 五、系統資訊查看

## 5.1 常用指令

| 指令 | 功能 |
|---|---|
| `uname -a` | 查看系統資訊 |
| `hostname` | 查看主機名稱 |
| `hostnamectl` | 查看主機設定 |
| `uptime` | 查看系統運行時間 |
| `df -h` | 查看硬碟容量 |
| `du -sh` | 查看資料夾大小 |
| `free -h` | 查看記憶體 |
| `lscpu` | 查看 CPU 資訊 |
| `lsblk` | 查看磁碟裝置 |

## 5.2 常用範例

```bash
uname -a
hostname
hostnamectl
uptime
df -h
free -h
lscpu
lsblk
```

查看資料夾大小：

```bash
du -sh /var/log
```

---

# 六、程序管理

## 6.1 常用指令

| 指令 | 功能 |
|---|---|
| `ps aux` | 查看所有程序 |
| `top` | 即時查看程序 |
| `htop` | 互動式程序監控 |
| `kill PID` | 終止程序 |
| `pkill` | 依名稱終止程序 |
| `systemctl` | 管理系統服務 |

## 6.2 常用範例

```bash
ps aux
top
```

終止程序：

```bash
kill PID
```

強制終止（謹慎使用）：

```bash
kill -9 PID
```

查看服務：

```bash
systemctl status ssh
```

---

# 七、網路基本指令

## 7.1 常用指令

| 指令 | 功能 |
|---|---|
| `ip addr` | 查看 IP 位址 |
| `ip route` | 查看路由表 |
| `ping` | 測試網路連線 |
| `ss` | 查看網路連線 |
| `curl` | 發送 HTTP 請求 |
| `wget` | 下載檔案 |
| `dig` | DNS 查詢 |
| `traceroute` | 查看網路路徑 |

## 7.2 查看 IP

```bash
ip addr
```

查看路由：

```bash
ip route
```

測試網路：

```bash
ping -c 4 8.8.8.8
```

查看監聽連接埠：

```bash
ss -tuln
```

查看 DNS：

```bash
dig example.com
```

測試網站：

```bash
curl -I https://example.com
```

---

# 八、SSH 遠端連線

SSH 用於安全地遠端管理 Linux 伺服器。

## 8.1 安裝 SSH

```bash
sudo apt update
sudo apt install openssh-server
```

查看 SSH 狀態：

```bash
sudo systemctl status ssh
```

啟動 SSH：

```bash
sudo systemctl start ssh
```

設定開機啟動：

```bash
sudo systemctl enable ssh
```

## 8.2 SSH 連線

```bash
ssh 使用者@IP位址
```

範例：

```bash
ssh ubuntu@192.168.56.10
```

---

# 九、防火牆 UFW

UFW 是 Ubuntu 常用的簡易防火牆管理工具。

## 9.1 常用指令

| 指令 | 功能 |
|---|---|
| `ufw status` | 查看防火牆狀態 |
| `ufw enable` | 啟用防火牆 |
| `ufw disable` | 停用防火牆 |
| `ufw allow` | 允許連線 |
| `ufw deny` | 拒絕連線 |
| `ufw delete` | 刪除規則 |
| `ufw status numbered` | 顯示規則編號 |

## 9.2 基本設定

查看狀態：

```bash
sudo ufw status verbose
```

允許 SSH：

```bash
sudo ufw allow 22/tcp
```

允許 HTTP：

```bash
sudo ufw allow 80/tcp
```

允許 HTTPS：

```bash
sudo ufw allow 443/tcp
```

啟用防火牆：

```bash
sudo ufw enable
```

查看規則：

```bash
sudo ufw status numbered
```

刪除規則：

```bash
sudo ufw delete allow 80/tcp
```

> ⚠️ 遠端管理伺服器時，請先確認 SSH 規則，避免失去連線。

---

# 十、Nginx 網頁伺服器

## 10.1 安裝 Nginx

```bash
sudo apt update
sudo apt install nginx
```

查看狀態：

```bash
sudo systemctl status nginx
```

啟動：

```bash
sudo systemctl start nginx
```

停止：

```bash
sudo systemctl stop nginx
```

重啟：

```bash
sudo systemctl restart nginx
```

## 10.2 網站目錄

```text
/var/www/html
```

查看網站檔案：

```bash
ls -la /var/www/html
```

測試網站：

```bash
curl http://localhost
```

---

# 十一、壓縮與解壓縮

## 11.1 TAR

壓縮：

```bash
tar -czvf backup.tar.gz project/
```

解壓縮：

```bash
tar -xzvf backup.tar.gz
```

## 11.2 ZIP

安裝工具：

```bash
sudo apt install zip unzip
```

壓縮：

```bash
zip -r backup.zip project/
```

解壓縮：

```bash
unzip backup.zip
```

---

# 十二、磁碟與掛載

## 12.1 常用指令

| 指令 | 功能 |
|---|---|
| `lsblk` | 查看磁碟 |
| `df -h` | 查看磁碟空間 |
| `mount` | 掛載裝置 |
| `umount` | 卸載裝置 |
| `fdisk -l` | 查看分割區 |

## 12.2 常用範例

```bash
lsblk
df -h
sudo fdisk -l
```

> ⚠️ 分割磁碟與格式化操作可能造成資料遺失，請先備份。

---

# 十三、基本資安攻擊指令

> 本章以授權環境的資訊蒐集、服務辨識與安全測試為主。

## 13.1 網路資訊蒐集

查看自己的 IP：

```bash
ip addr
```

查看路由：

```bash
ip route
```

查看服務監聽埠：

```bash
ss -tulnp
```

測試本機服務：

```bash
curl -I http://localhost
```

---

## 13.2 網路掃描 Nmap

安裝：

```bash
sudo apt install nmap
```

基本掃描：

```bash
nmap 192.168.56.10
```

服務版本辨識：

```bash
nmap -sV 192.168.56.10
```

掃描指定連接埠：

```bash
nmap -p 22,80,443 192.168.56.10
```

掃描授權實驗網段：

```bash
nmap -sn 192.168.56.0/24
```

> ⚠️ 僅掃描自己擁有或獲得授權的設備。

---

# 十四、Web 安全測試

## 14.1 WhatWeb

辨識網站使用的技術。

安裝：

```bash
sudo apt install whatweb
```

使用：

```bash
whatweb http://192.168.56.10
```

---

## 14.2 Nikto

網站伺服器安全檢查工具。

安裝：

```bash
sudo apt install nikto
```

使用：

```bash
nikto -h http://192.168.56.10
```

用途：

- 檢查常見設定問題
- 協助發現已知風險
- Web 伺服器安全稽核

---

## 14.3 Gobuster

用於授權網站的目錄盤點。

安裝：

```bash
sudo apt install gobuster
```

使用：

```bash
gobuster dir \
-u http://192.168.56.10 \
-w /usr/share/wordlists/dirb/common.txt
```

> ⚠️ 只在授權網站或自己的 CTF 環境執行。

---

# 十五、封包分析

## 15.1 Wireshark

安裝：

```bash
sudo apt install wireshark
```

啟動：

```bash
wireshark
```

用途：

- TCP / UDP 封包分析
- DNS 流量分析
- HTTP 流量分析
- 網路異常調查

---

## 15.2 tcpdump

安裝：

```bash
sudo apt install tcpdump
```

擷取封包：

```bash
sudo tcpdump -i eth0
```

查看 DNS 流量：

```bash
sudo tcpdump -i eth0 port 53
```

儲存封包：

```bash
sudo tcpdump -i eth0 -w capture.pcap
```

---

# 十六、密碼安全測試

## 16.1 John the Ripper

用於授權的密碼安全稽核。

安裝：

```bash
sudo apt install john
```

查看版本：

```bash
john --version
```

查看說明：

```bash
john --help
```

查看已取得授權的測試結果：

```bash
john --show hashes.txt
```

> ⚠️ 請勿用於未經授權的帳號或密碼資料。

---

## 16.2 Hashcat

查看版本：

```bash
hashcat --version
```

查看說明：

```bash
hashcat --help
```

用途：

- 雜湊安全稽核
- 密碼強度測試
- CTF 練習

---

# 十七、系統防禦指令

## 17.1 查看監聽連接埠

```bash
sudo ss -tulnp
```

用途：

- 找出正在監聽的服務
- 檢查不必要的網路服務
- 協助排查可疑連線

---

## 17.2 查看執行中的服務

```bash
systemctl --type=service --state=running
```

查看特定服務：

```bash
systemctl status nginx
systemctl status ssh
```

---

## 17.3 查看程序

```bash
ps aux
```

依名稱搜尋程序：

```bash
ps aux | grep nginx
```

查看資源使用：

```bash
top
```

---

## 17.4 檔案雜湊驗證

```bash
sha256sum file.txt
```

用途：

- 驗證檔案完整性
- 比對下載檔案
- 安全事件調查

---

# 十八、SSH 安全防禦

## 18.1 查看 SSH 日誌

```bash
sudo journalctl -u ssh
```

查看最近的 SSH 日誌：

```bash
sudo journalctl -u ssh --since "today"
```

---

## 18.2 查看登入紀錄

```bash
last
```

查看目前登入者：

```bash
who
```

查看失敗登入紀錄（若系統提供該檔案）：

```bash
sudo lastb
```

---

## 18.3 SSH 安全建議

- 使用 SSH 金鑰登入
- 避免使用弱密碼
- 僅開放必要的連接埠
- 定期更新系統
- 監控異常登入
- 使用防火牆限制存取範圍

> 修改 SSH 設定前，請先備份設定檔並確認語法。

---

# 十九、日誌分析

Linux 系統日誌可以協助發現錯誤、異常登入與服務問題。

## 19.1 Journalctl

查看系統日誌：

```bash
sudo journalctl
```

查看本次開機日誌：

```bash
sudo journalctl -b
```

查看最近的錯誤：

```bash
sudo journalctl -p err -b
```

查看 SSH 日誌：

```bash
sudo journalctl -u ssh
```

查看 Nginx 日誌：

```bash
sudo journalctl -u nginx
```

---

## 19.2 日誌檔案

常見位置：

```text
/var/log/
```

查看目錄：

```bash
sudo ls -la /var/log
```

查看系統日誌：

```bash
sudo tail -n 50 /var/log/syslog
```

> 注意：不同 Ubuntu 版本與服務設定可能使用不同日誌位置。

---

# 二十、Fail2ban 防禦

Fail2ban 可以根據日誌中的特定模式，協助封鎖可疑連線。

## 20.1 安裝

```bash
sudo apt update
sudo apt install fail2ban
```

查看狀態：

```bash
sudo systemctl status fail2ban
```

啟動：

```bash
sudo systemctl start fail2ban
```

設定開機啟動：

```bash
sudo systemctl enable fail2ban
```

查看 Jail 狀態：

```bash
sudo fail2ban-client status
```

查看 SSH Jail：

```bash
sudo fail2ban-client status sshd
```

> ⚠️ 啟用前應確認設定與日誌來源，避免誤封鎖合法使用者。

---

# 二十一、系統安全檢查

## 21.1 Lynis

Lynis 是 Linux 系統安全稽核工具。

安裝：

```bash
sudo apt install lynis
```

執行系統稽核：

```bash
sudo lynis audit system
```

用途：

- 系統安全設定檢查
- 權限與服務檢查
- 安全強化建議

---

## 21.2 查看 SUID 檔案

SUID 檔案可能具有特殊權限，應定期檢查是否合理。

```bash
sudo find / -perm -4000 -type f 2>/dev/null
```

> 請先了解檔案用途，不要任意修改或刪除系統檔案。

---

## 21.3 檢查可疑監聽服務

```bash
sudo ss -tulnp
```

搭配：

```bash
ps aux
```

用途：

- 比對監聽埠與程序
- 找出不必要的服務
- 協助調查異常程序

---

# 二十二、CTF 與資安學習工具

| 工具 | 主要用途 |
|---|---|
| Nmap | 網路探索 |
| Wireshark | 封包分析 |
| tcpdump | 封包擷取 |
| Burp Suite | Web 安全測試 |
| Gobuster | 網站目錄盤點 |
| Nikto | Web 伺服器檢查 |
| Metasploit | 滲透測試框架 |
| John the Ripper | 密碼安全測試 |
| Hashcat | 雜湊安全稽核 |
| Ghidra | 逆向工程 |
| GDB | 程式除錯 |
| CyberChef | 資料轉換與分析 |
| Lynis | 系統安全稽核 |
| Fail2ban | 可疑連線防禦 |

---

# 二十三、資安攻擊與防禦對照

| 攻擊／測試方向 | 防禦方向 |
|---|---|
| Nmap 網路掃描 | 檢查不必要的開放埠 |
| Web 技術辨識 | 更新 Web Server 與套件 |
| 目錄盤點 | 限制敏感檔案存取 |
| 封包分析 | 監控異常網路流量 |
| SSH 登入測試 | 使用金鑰與限制存取 |
| 密碼安全測試 | 使用強密碼與安全驗證 |
| 服務辨識 | 停用不必要服務 |
| 日誌分析 | 建立監控與警報機制 |

---

# 二十四、資安學習路線

```text
Linux 基礎
    ↓
檔案與權限
    ↓
網路基礎
    ↓
SSH 與伺服器管理
    ↓
Nmap 網路探索
    ↓
Wireshark 封包分析
    ↓
Web 安全測試
    ↓
漏洞原理與安全驗證
    ↓
日誌分析
    ↓
防火牆與系統防禦
    ↓
CTF 與授權滲透測試
```

---

# 二十五、實驗環境建議

## 建議使用

- Ubuntu Server 虛擬機
- Kali Linux 虛擬機
- 私有虛擬網路
- 授權的測試伺服器
- CTF 練習環境

## 實驗前檢查

```bash
ip addr
ip route
ping -c 4 192.168.56.10
ss -tuln
```

## 安全注意事項

- 僅對獲得授權的目標進行測試。
- 不要對陌生網站進行未經授權的掃描。
- 避免在正式伺服器執行破壞性操作。
- 修改系統設定前，先備份。
- 遠端操作時，確認 SSH 與防火牆規則。
- 使用隔離的虛擬機環境進行實驗。

---

# 🎯 學習目標

> 透過 Ubuntu Linux Server，學習系統管理、網路安全、漏洞分析、日誌監控與防禦技術，建立完整的資安基礎。

---

# 📌 常用指令快速複習

```bash
# 系統
pwd
ls -la
whoami
uname -a

# 網路
ip addr
ip route
ss -tulnp
ping -c 4 8.8.8.8

# 套件
sudo apt update
sudo apt upgrade

# SSH
sudo systemctl status ssh
ssh user@IP

# 防火牆
sudo ufw status verbose
sudo ufw allow 22/tcp

# 網站
sudo systemctl status nginx
curl http://localhost

# 掃描
nmap -sV 192.168.56.10

# 日誌
sudo journalctl -u ssh
last

# 防禦
sudo lynis audit system
sudo fail2ban-client status
```

---

# ✅ 完成

Ubuntu Linux Server
    +
網路管理
    +
資安測試
    +
系統防禦
    =
完整 Linux 資安學習基礎