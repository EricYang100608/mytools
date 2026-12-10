---
title: Kali Linux 常用指令大全

---

# Kali Linux 常用指令大全

> 適用於 Kali Linux 虛擬機、資安學習、CTF、授權滲透測試與防禦研究。

---

## 📑 目錄

1. [系統基本操作](#一系統基本操作)
2. [使用者與權限管理](#二使用者與權限管理)
3. [網路資訊與診斷](#三網路資訊與診斷)
4. [網路掃描與資產盤點](#四網路掃描與資產盤點)
5. [網站安全測試](#五網站安全測試)
6. [封包分析與網路監控](#六封包分析與網路監控)
7. [密碼安全與雜湊分析](#七密碼安全與雜湊分析)
8. [Metasploit Framework](#八metasploit-framework)
9. [防禦與系統安全](#九防禦與系統安全)
10. [檔案與系統安全檢查](#十檔案與系統安全檢查)
11. [APT 套件管理](#十一apt-套件管理)
12. [CTF 與資安工具](#十二ctf-與資安學習工具)
13. [資安學習路線](#十三資安學習路線)

---

# 一、系統基本操作

| 指令 | 功能 |
|---|---|
| `pwd` | 顯示目前路徑 |
| `ls` | 查看檔案與資料夾 |
| `ls -la` | 顯示所有檔案與詳細資訊 |
| `cd` | 切換目錄 |
| `cd ..` | 回到上一層 |
| `mkdir` | 建立資料夾 |
| `touch` | 建立檔案 |
| `cp` | 複製檔案 |
| `mv` | 移動或重新命名 |
| `rm` | 刪除檔案 |
| `cat` | 查看檔案內容 |
| `nano` | 編輯檔案 |
| `clear` | 清除終端畫面 |
| `history` | 查看歷史指令 |

### 常用範例

```bash
pwd
ls -la
cd /home
mkdir practice
touch test.txt
nano test.txt
```

---

# 二、使用者與權限管理

| 指令 | 功能 |
|---|---|
| `whoami` | 查看目前使用者 |
| `id` | 查看使用者 ID 與群組 |
| `groups` | 查看使用者群組 |
| `sudo` | 使用管理員權限 |
| `passwd` | 修改密碼 |
| `chmod` | 修改檔案權限 |
| `chown` | 修改檔案擁有者 |

### 常用範例

```bash
whoami
id
groups
ls -l
chmod 755 script.sh
```

### 權限說明

| 符號 | 意義 |
|---|---|
| `r` | 讀取 Read |
| `w` | 寫入 Write |
| `x` | 執行 Execute |

---

# 三、網路資訊與診斷

| 指令 | 功能 |
|---|---|
| `ip addr` | 查看 IP 位址 |
| `ip route` | 查看路由表 |
| `ping` | 測試網路連線 |
| `ss` | 查看網路連線與監聽埠 |
| `curl` | 發送 HTTP 請求 |
| `dig` | DNS 查詢 |
| `traceroute` | 查看網路路徑 |
| `nslookup` | DNS 查詢 |

### 常用範例

```bash
ip addr
ip route
ping -c 4 8.8.8.8
ss -tuln
dig example.com
curl -I https://example.com
```

---

# 四、網路掃描與資產盤點

## 🔍 Nmap

Nmap 是常見的網路探索與安全稽核工具。

| 指令 | 功能 |
|---|---|
| `nmap 目標` | 基本掃描 |
| `nmap -sV 目標` | 辨識服務版本 |
| `nmap -O 目標` | 嘗試辨識作業系統 |
| `nmap -p 目標` | 掃描指定連接埠 |
| `nmap -sn 網段` | 主機存活探索 |

### 範例

```bash
nmap 192.168.56.10
```

```bash
nmap -sV 192.168.56.10
```

```bash
nmap -p 22,80,443 192.168.56.10
```

```bash
nmap -sn 192.168.56.0/24
```

> ⚠️ 僅掃描自己擁有或獲得授權的設備。

---

# 五、網站安全測試

## 1. WhatWeb

用於辨識網站技術與部分伺服器資訊。

```bash
whatweb http://192.168.56.10
```

### 主要用途

- 辨識 Web Server
- 辨識網站技術
- 協助資產盤點

---

## 2. Nikto

網站伺服器安全檢查工具。

```bash
nikto -h http://192.168.56.10
```

### 主要用途

- 檢查常見設定問題
- 協助發現已知風險
- Web 伺服器安全稽核

---

## 3. Gobuster

用於授權網站的目錄與資源盤點。

```bash
gobuster dir \
-u http://192.168.56.10 \
-w /usr/share/wordlists/dirb/common.txt
```

### 主要用途

- 網站目錄盤點
- 資源暴露檢查
- CTF 練習

---

# 六、封包分析與網路監控

## 1. Wireshark

圖形化封包分析工具。

```bash
wireshark
```

### 主要用途

- TCP / UDP 封包分析
- DNS 流量分析
- HTTP 流量分析
- 網路異常調查

---

## 2. tcpdump

終端機封包擷取工具。

### 擷取封包

```bash
sudo tcpdump -i eth0
```

### 查看 DNS 流量

```bash
sudo tcpdump -i eth0 port 53
```

### 儲存封包

```bash
sudo tcpdump -i eth0 -w capture.pcap
```

---

# 七、密碼安全與雜湊分析

## 1. John the Ripper

用於授權密碼安全測試。

### 查看版本

```bash
john --version
```

### 使用字典進行測試

```bash
john --wordlist=/path/to/wordlist.txt hashes.txt
```

### 查看測試結果

```bash
john --show hashes.txt
```

---

## 2. Hashcat

常見的密碼雜湊安全稽核工具。

### 查看版本

```bash
hashcat --version
```

### 查看說明

```bash
hashcat --help
```

> ⚠️ 僅限合法授權的密碼安全測試。

---

# 八、Metasploit Framework

Metasploit 是常見的滲透測試框架，可用於漏洞研究與安全驗證。

## 啟動

```bash
msfconsole
```

## 查看說明

```text
help
```

## 搜尋模組

```text
search type:auxiliary scanner
```

## 查看模組資訊

```text
info <模組名稱>
```

## 查看模組選項

```text
show options
```

### 主要用途

- 漏洞驗證
- 安全研究
- 授權滲透測試
- CTF 練習

---

# 九、防禦與系統安全

## 1. UFW 防火牆

### 查看防火牆狀態

```bash
sudo ufw status verbose
```

### 允許 SSH

```bash
sudo ufw allow 22/tcp
```

### 允許 HTTP

```bash
sudo ufw allow 80/tcp
```

### 啟用防火牆

```bash
sudo ufw enable
```

### 刪除規則

```bash
sudo ufw delete allow 80/tcp
```

> ⚠️ 遠端操作時，請先確認 SSH 連線規則，避免失去伺服器連線。

---

## 2. 程序與連接埠檢查

### 查看所有程序

```bash
ps aux
```

### 監控系統程序

```bash
top
```

### 查看監聽連接埠

```bash
sudo ss -tulnp
```

### 查看正在執行的服務

```bash
systemctl --type=service --state=running
```

---

## 3. 登入紀錄

### 查看登入歷史

```bash
last
```

### 查看目前登入者

```bash
who
```

### 查看 SSH 日誌

```bash
sudo journalctl -u ssh
```

---

# 十、檔案與系統安全檢查

## 1. 搜尋檔案

```bash
find /var/log -type f
```

```bash
find /home -name "*.log"
```

## 2. 查看檔案雜湊

```bash
sha256sum file.txt
```

## 3. 查看系統資源

```bash
df -h
free -h
lsblk
```

### 主要用途

- 檔案完整性驗證
- 系統資源監控
- 磁碟容量檢查
- 日誌檔案盤點

---

# 十一、APT 套件管理

## 更新套件列表

```bash
sudo apt update
```

## 更新已安裝套件

```bash
sudo apt upgrade
```

## 安裝工具

```bash
sudo apt install nmap
```

## 移除工具

```bash
sudo apt remove nmap
```

## 搜尋套件

```bash
apt search wireshark
```

---

# 十二、CTF 與資安學習工具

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

---

# 十三、資安學習路線

```text
Linux 基礎
    ↓
網路基礎（TCP/IP、DNS、HTTP）
    ↓
Nmap 網路探索
    ↓
Wireshark 封包分析
    ↓
Web 安全測試
    ↓
漏洞原理與安全驗證
    ↓
防禦、日誌分析與事件調查
    ↓
CTF / 授權滲透測試
```

---

# ⚠️ 安全提醒

- 只對自己擁有或獲得授權的系統進行測試。
- 不要在未授權的網站上進行漏洞掃描。
- 進行實驗前，建議使用隔離的虛擬機環境。
- 不要在真實環境中隨意執行破壞性指令。
- 學習攻擊技術時，同時了解防禦與修補方式。

---

# 🎯 學習目標

> 透過 Kali Linux 學習網路安全、漏洞分析、系統防禦與滲透測試，建立完整的資安基礎。