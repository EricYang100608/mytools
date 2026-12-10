---
title: 紅藍隊攻防演練：SSH 服務建置、日誌監控與 UFW 防火牆設定操作手冊
tags: [Linux, ' Cybersecurity', ' Kali', ' Ubuntu', ' UFW', ' Nmap', ' SSH', ' CheatSheet']

---

---
title: 紅藍隊攻防演練：SSH 服務建置、日誌監控與 UFW 防火牆設定操作手冊
tags:
  - Linux
  - Cybersecurity
  - Kali
  - Ubuntu
  - UFW
  - Nmap
  - SSH
  - Red Team
  - Blue Team
  - CheatSheet
robots: noindex, nofollow
---

#  紅藍隊虛擬機攻防演練操作手冊

> 本手冊適用於合法授權的虛擬機實驗環境。
>
> 實驗架構：
>
> - 🔴 紅隊：Kali Linux
> - 🔵 藍隊：Ubuntu Server
> - 🖥️ 虛擬化平台：VirtualBox / VMware
> - 🌐 實驗網路：隔離式虛擬網路
>
> **安全原則：**
>
> 所有掃描、登入測試與攻擊模擬，必須在自己擁有或獲得明確授權的環境中執行。

---

##  目錄

- [一、實驗環境與網路架構](#一實驗環境與網路架構)
- [二、網路基礎診斷](#二網路基礎診斷)
- [三、SSH 服務建置](#三ssh-服務建置)
- [四、系統日誌監控](#四系統日誌監控)
- [五、紅隊 Nmap 探測](#五紅隊-nmap-探測)
- [六、SSH 遠端連線測試](#六ssh-遠端連線測試)
- [七、UFW 防火牆設定](#七ufw-防火牆設定)
- [八、藍隊防禦與硬化](#八藍隊防禦與硬化)
- [九、Linux 基本攻防指令](#九linux-基本攻防指令)
- [十、實驗驗證與故障排除](#十實驗驗證與故障排除)
- [十一、終端機實用技巧](#十一終端機實用技巧)
- [十二、實驗檢查清單](#十二實驗檢查清單)

---

#  一、實驗環境與網路架構

## 1.1 實驗角色

| 角色 | 作業系統 | 主要用途 |
|---|---|---|
| 🔴 紅隊 | Kali Linux | 網路探測、安全測試與攻擊模擬 |
| 🔵 藍隊 | Ubuntu Server | SSH 服務、防火牆、日誌監控與防禦 |
| 🖥️ 虛擬平台 | VirtualBox / VMware | 建立隔離實驗環境 |

---

## 1.2 建議網路架構

```text
┌──────────────────────────────┐
│       虛擬化平台              │
│   VirtualBox / VMware        │
└──────────────┬───────────────┘
               │
        隔離式實驗網路
               │
      ┌────────┴────────┐
      │                 │
┌─────▼─────┐     ┌─────▼─────┐
│ Kali Linux│     │  Ubuntu   │
│  🔴 紅隊  │     │  🔵 藍隊  │
│           │     │           │
│ 探測測試   │     │ SSH服務   │
│ Nmap      │     │ UFW       │
│           │     │ 日誌監控   │
└───────────┘     └───────────┘
```

> ⚠️ **網路安全提醒**
>
> 建議使用 Host-Only 或其他隔離式實驗網路。
> 避免將未完成安全設定的測試伺服器直接暴露於公用網路。

---

# 🛠️ 二、網路基礎診斷

在開始攻防演練前，必須確認 Kali 與 Ubuntu 之間的網路連線正常。

## 2.1 查詢 Ubuntu Server IP 位址

```bash
hostname -I
```

### 指令解說

| 指令 | 說明 |
|---|---|
| `hostname` | 主機名稱與相關資訊工具 |
| `-I` | 顯示主機配置的 IP 位址 |

### 其他查詢方式

```bash
ip addr
```

```bash
ip -br addr
```

---

## 2.2 查詢 Kali Linux IP 位址

```bash
ip a
```

### 指令解說

| 指令 | 說明 |
|---|---|
| `ip` | Linux 網路管理工具 |
| `a` | `address` 的縮寫 |
| `ip a` | 顯示所有網路介面與 IP 位址 |

### 簡潔顯示

```bash
ip -br addr
```

---

## 2.3 查看路由表

```bash
ip route
```

### 用途

- 確認預設閘道。
- 確認網路介面。
- 判斷封包可能經過的路由。

---

## 2.4 從 Kali 測試 Ubuntu 連通性

```bash
ping -c 4 <Ubuntu_IP>
```

### 範例

```bash
ping -c 4 10.0.2.15
```

### 參數解說

| 參數 | 說明 |
|---|---|
| `ping` | 測試網路連通性 |
| `-c 4` | 傳送 4 個 ICMP 封包 |
| `<Ubuntu_IP>` | Ubuntu Server IP 位址 |

### 成功範例

```text
64 bytes from 10.0.2.15:
icmp_seq=1 ttl=64 time=0.5 ms
```

### 失敗可能原因

- IP 位址錯誤。
- 虛擬機網路模式不同。
- 防火牆阻擋 ICMP。
- 網路介面尚未啟用。

> 💡 注意
>
> Ping 失敗不一定代表 TCP 服務無法連線。
> 部分防火牆會封鎖 ICMP，但允許 SSH 等特定服務。

---

## 2.5 查看網路介面狀態

```bash
ip link
```

### 查看特定介面

```bash
ip link show eth0
```

> `eth0` 僅為範例，實際介面名稱可能是 `ens33`、`enp0s3` 等。

---

#  三、SSH 服務建置

SSH（Secure Shell）提供加密的遠端管理連線。

## 3.1 更新 APT 套件庫

```bash
sudo apt update
```

### 指令解說

| 指令 | 說明 |
|---|---|
| `sudo` | 以授權的管理權限執行 |
| `apt` | Debian / Ubuntu 套件管理工具 |
| `update` | 更新套件索引 |

> `apt update` 不會直接升級所有已安裝套件。

---

## 3.2 安裝 OpenSSH Server

```bash
sudo apt install -y openssh-server
```

### 指令解說

- `install`：安裝套件。
- `-y`：自動確認安裝提示。
- `openssh-server`：SSH 伺服器套件。

---

## 3.3 啟動 SSH 並設定開機自啟

```bash
sudo systemctl enable --now ssh
```

### 指令解說

| 指令 | 說明 |
|---|---|
| `systemctl` | 管理 systemd 服務 |
| `enable` | 設定開機自動啟動 |
| `--now` | 立即啟動服務 |
| `ssh` | SSH 服務名稱 |

---

## 3.4 檢查 SSH 服務狀態

```bash
sudo systemctl status ssh
```

### 查看簡潔狀態

```bash
systemctl is-active ssh
```

```bash
systemctl is-enabled ssh
```

### 預期結果

```text
active
```

---

## 3.5 確認 SSH Port 監聽狀態

```bash
sudo ss -tulpn | grep ':22'
```

### 參數解說

| 參數 | 說明 |
|---|---|
| `-t` | 顯示 TCP Socket |
| `-u` | 顯示 UDP Socket |
| `-l` | 顯示監聽中的 Socket |
| `-p` | 顯示程序資訊 |
| `-n` | 使用數字顯示連接埠 |
| `grep ':22'` | 過濾 Port 22 |

### 更精確的查詢方式

```bash
sudo ss -ltnp 'sport = :22'
```

---

## 3.6 查看 SSH 版本

```bash
ssh -V
```

### 查看伺服器版本

```bash
sudo sshd -T | head
```

> 實際可用指令與輸出可能依 OpenSSH 版本而異。

---

#  四、系統日誌監控

藍隊需要觀察 SSH 登入、驗證失敗與系統事件。

## 4.1 監控 auth.log

```bash
sudo tail -f /var/log/auth.log
```

### 指令解說

| 指令 | 說明 |
|---|---|
| `tail` | 顯示檔案末端內容 |
| `-f` | 持續追蹤新增日誌 |
| `/var/log/auth.log` | 常見的 Ubuntu 身份認證日誌 |

---

## 4.2 使用 journalctl 監控 SSH

```bash
sudo journalctl -u ssh -f
```

### 查看最近 SSH 日誌

```bash
sudo journalctl -u ssh --since "1 hour ago"
```

### 查看今天的 SSH 日誌

```bash
sudo journalctl -u ssh --since today
```

### 顯示最近 50 筆紀錄

```bash
sudo journalctl -u ssh -n 50
```

---

## 4.3 搜尋登入成功紀錄

```bash
sudo grep "Accepted" /var/log/auth.log
```

### 搜尋登入失敗紀錄

```bash
sudo grep "Failed password" /var/log/auth.log
```

### 搜尋無效使用者

```bash
sudo grep "Invalid user" /var/log/auth.log
```

### 搜尋 SSH 相關事件

```bash
sudo grep -i "ssh" /var/log/auth.log
```

> ⚠️ 注意
>
> 不同 Ubuntu 版本、日誌設定與服務配置可能造成紀錄位置不同。
> 請依實際環境確認。

---

## 4.4 離開日誌監控

```text
Ctrl + C
```

### 功能

中斷目前前景執行的監控程序。

---

## 4.5 查看登入紀錄

```bash
last
```

### 查看失敗登入紀錄

```bash
sudo lastb
```

> `lastb` 通常需要管理權限，且必須存在相應的失敗登入紀錄檔。

---

## 4.6 查看目前登入使用者

```bash
who
```

```bash
w
```

---

#  五、紅隊 Nmap 探測

Nmap 用於在授權環境中進行網路與服務探測。

## 5.1 掃描單一 Port

```bash
nmap -p 22 <Ubuntu_IP>
```

### 範例

```bash
nmap -p 22 10.0.2.15
```

---

## 5.2 TCP SYN 掃描

```bash
sudo nmap -sS -p 22 <Ubuntu_IP>
```

### 參數解說

| 參數 | 說明 |
|---|---|
| `-sS` | TCP SYN 掃描 |
| `-p 22` | 掃描 TCP Port 22 |
| `<Ubuntu_IP>` | 目標 IP 位址 |

> ⚠️ **安全說明**
>
> SYN 掃描不代表一定不會留下紀錄。
> 防火牆、IDS/IPS、核心網路日誌與其他監控工具可能偵測或記錄掃描行為。

---

## 5.3 探測服務版本

```bash
nmap -sV -p 22 <Ubuntu_IP>
```

### 參數解說

| 參數 | 說明 |
|---|---|
| `-sV` | 服務版本偵測 |
| `-p 22` | 指定掃描 Port |

---

## 5.4 掃描常見服務 Port

```bash
nmap -sS -p 22,80,443 <Ubuntu_IP>
```

### 常見服務

| Port | 常見服務 |
|---|---|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |
| 53 | DNS |
| 3306 | MySQL |
| 5432 | PostgreSQL |

> 以上為常見預設用途，實際服務可能使用不同 Port。

---

## 5.5 掃描 Port 範圍

```bash
nmap -sS -p 20-80 <Ubuntu_IP>
```

### 狀態解讀

| 狀態 | 說明 |
|---|---|
| `open` | Port 可連線，且有服務監聽 |
| `closed` | Port 可到達，但沒有服務監聽 |
| `filtered` | 受到封包過濾影響，無法確定狀態 |

---

## 5.6 偵測作業系統（實驗用途）

```bash
sudo nmap -O <Ubuntu_IP>
```

> 作業系統偵測可能需要較高權限，且結果不一定準確。

---

## 5.7 儲存掃描結果

```bash
nmap -sV -p 22 <Ubuntu_IP> -oN nmap_result.txt
```

### 查看結果

```bash
cat nmap_result.txt
```

---

#  六、SSH 遠端連線測試

## 6.1 SSH 登入

```bash
ssh <username>@<Ubuntu_IP>
```

### 範例

```bash
ssh vboxuser@10.0.2.15
```

---

## 6.2 指定 SSH Port

```bash
ssh -p 22 <username>@<Ubuntu_IP>
```

---

## 6.3 啟用詳細除錯輸出

```bash
ssh -v <username>@<Ubuntu_IP>
```

### 進階除錯

```bash
ssh -vv <username>@<Ubuntu_IP>
```

```bash
ssh -vvv <username>@<Ubuntu_IP>
```

> 詳細除錯資訊可能包含連線與驗證相關細節。
> 請避免將敏感資訊公開分享。

---

## 6.4 登出 SSH

```bash
exit
```

或：

```text
Ctrl + D
```

---

## 6.5 查看 SSH 主機金鑰指紋

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

> 實際金鑰檔案可能依伺服器設定而不同。
> 初次連線時，應透過可信任管道確認主機指紋。

---

# 七、UFW 防火牆設定

UFW（Uncomplicated Firewall）是 Ubuntu 常見的防火牆管理工具。

> ⚠️ **重要**
>
> 啟用防火牆前，請先建立必要的 SSH 允許規則。
> 若透過遠端 SSH 操作，錯誤設定可能造成連線中斷。

---

## 7.1 查看 UFW 狀態

```bash
sudo ufw status verbose
```

### 查看編號規則

```bash
sudo ufw status numbered
```

---

## 7.2 允許 SSH Port 22

```bash
sudo ufw allow 22/tcp
```

### 以服務名稱允許

```bash
sudo ufw allow ssh
```

---

## 7.3 設定預設政策

```bash
sudo ufw default deny incoming
```

```bash
sudo ufw default allow outgoing
```

### 政策解說

| 政策 | 說明 |
|---|---|
| `deny incoming` | 預設拒絕傳入連線 |
| `allow outgoing` | 預設允許傳出連線 |

> 實際網路需求可能需要額外規則，例如 DNS、NTP 或管理網路。

---

## 7.4 啟用 UFW

```bash
sudo ufw enable
```

### 停用 UFW

```bash
sudo ufw disable
```

> 不建議為了方便而長期停用防火牆。
> 實驗時應確認停用範圍與網路隔離狀態。

---

## 7.5 允許特定來源 IP 的 SSH

```bash
sudo ufw allow from <Kali_IP> to any port 22 proto tcp
```

### 範例

```bash
sudo ufw allow from 10.0.2.10 to any port 22 proto tcp
```

> 請將 `<Kali_IP>` 替換成實際 Kali 位址。

### 安全意義

只允許指定來源 IP 嘗試連線到 SSH。

> ⚠️ 注意
>
> IP 限制不是完整的身份驗證機制。
> 若來源 IP 可被偽造、共享或網路配置改變，仍需搭配 SSH 認證與其他安全措施。

---

## 7.6 允許 HTTP / HTTPS

如果 Ubuntu Server 需要提供網頁服務：

```bash
sudo ufw allow 80/tcp
```

```bash
sudo ufw allow 443/tcp
```

---

## 7.7 刪除防火牆規則

### 查看規則編號

```bash
sudo ufw status numbered
```

### 依編號刪除

```bash
sudo ufw delete <規則編號>
```

### 範例

```bash
sudo ufw delete 2
```

> 刪除前請確認規則編號，避免誤刪 SSH 放行規則。

---

## 7.8 重設 UFW

```bash
sudo ufw reset
```

> ⚠️ **危險操作**
>
> 此操作會移除現有 UFW 規則。
> 請在實驗環境使用，並先確認不會造成遠端管理中斷。

---

## 7.9 啟用 UFW 日誌

```bash
sudo ufw logging medium
```

### 關閉 UFW 日誌

```bash
sudo ufw logging off
```

### 查看核心日誌中的 UFW 訊息

```bash
sudo journalctl -k | grep UFW
```

---

## 7.10 驗證防火牆效果

從 Kali 執行：

```bash
sudo nmap -sS -p 20-80 <Ubuntu_IP>
```

### 結果解析

| 結果 | 說明 |
|---|---|
| `22/tcp open` | SSH Port 可連線 |
| `closed` | 目標可到達，但無服務監聽 |
| `filtered` | 封包過濾可能影響探測結果 |

> `filtered` 不一定能單獨證明是 UFW 攔截。
> 請搭配防火牆規則、日誌與其他測試判斷。

---

#  八、藍隊防禦與硬化

本階段針對 SSH 與 Ubuntu Server 進行基礎安全強化。

---

## 8.1 備份 SSH 設定檔

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
```

### 查看 SSH 設定

```bash
sudo nano /etc/ssh/sshd_config
```

> 修改設定前，建議保留一個可用的管理連線，並確認備份存在。

---

## 8.2 檢查 SSH 設定語法

```bash
sudo sshd -t
```

### 重新載入 SSH 設定

```bash
sudo systemctl reload ssh
```

> 建議先執行語法檢查，再重新載入服務。

---

## 8.3 停用 Root 直接 SSH 登入

編輯：

```bash
sudo nano /etc/ssh/sshd_config
```

確認或設定：

```text
PermitRootLogin no
```

檢查設定：

```bash
sudo sshd -t
```

重新載入：

```bash
sudo systemctl reload ssh
```

> 請先確認存在可用的非 Root 管理帳號，避免失去管理權限。

---

## 8.4 使用 SSH 金鑰認證

### Kali 產生金鑰

```bash
ssh-keygen -t ed25519
```

### 將公鑰傳送到 Ubuntu

```bash
ssh-copy-id <username>@<Ubuntu_IP>
```

### 使用金鑰登入

```bash
ssh <username>@<Ubuntu_IP>
```

> SSH 金鑰認證可降低密碼遭猜測的風險，但仍需妥善保護私鑰與管理金鑰權限。

---

## 8.5 檢查 SSH 金鑰權限

```bash
chmod 700 ~/.ssh
```

```bash
chmod 600 ~/.ssh/authorized_keys
```

> 請確認檔案擁有者與實際使用者一致。

---

## 8.6 停用不必要的服務

### 列出執行中的服務

```bash
systemctl list-units --type=service --state=running
```

### 查看開機自啟服務

```bash
systemctl list-unit-files --type=service --state=enabled
```

### 停止不需要的服務

```bash
sudo systemctl stop <service_name>
```

### 停用開機自啟

```bash
sudo systemctl disable <service_name>
```

> 停用前請確認服務用途與相依性，避免影響系統正常運作。

---

## 8.7 檢查目前監聽的 Port

```bash
sudo ss -tulpn
```

### 只查看 TCP 監聽 Port

```bash
sudo ss -ltnp
```

### 防禦重點

- 確認是否存在不必要的服務。
- 確認服務監聽的網路介面。
- 檢查未授權的服務。
- 搭配防火牆限制存取範圍。

---

## 8.8 更新系統套件

```bash
sudo apt update
```

```bash
sudo apt upgrade
```

### 查看可升級套件

```bash
apt list --upgradable
```

> 建議在更新前確認備份與服務相容性。

---

#  九、Linux 基本攻防指令

本章包含系統管理、資產盤點、日誌分析與防禦檢查指令。

所有安全測試應在合法授權環境執行。

---

## 🔴 9.1 紅隊：網路資訊收集

### 查看本機 IP

```bash
ip a
```

### 查看路由

```bash
ip route
```

### 查看 DNS 設定

```bash
resolvectl status
```

### 測試指定 Port

```bash
nc -vz <Ubuntu_IP> 22
```

### 查看服務版本

```bash
nmap -sV -p 22 <Ubuntu_IP>
```

---

## 🔴 9.2 紅隊：服務探測

### 掃描指定 Port

```bash
nmap -p 22 <Ubuntu_IP>
```

### 掃描多個常見服務

```bash
nmap -sV -p 22,80,443 <Ubuntu_IP>
```

### 探測常見 TCP Port

```bash
nmap -sS --top-ports 100 <Ubuntu_IP>
```

> 僅對授權的實驗主機進行掃描。

---

## 🔵 9.3 藍隊：系統資訊盤點

### 查看系統版本

```bash
cat /etc/os-release
```

### 查看核心版本

```bash
uname -a
```

### 查看主機名稱

```bash
hostname
```

### 查看目前使用者

```bash
whoami
```

### 查看使用者 ID

```bash
id
```

---

## 🔵 9.4 藍隊：使用者與權限檢查

### 查看目前使用者

```bash
who
```

```bash
w
```

### 查看使用者清單

```bash
cat /etc/passwd
```

### 查看 sudo 權限

```bash
sudo -l
```

> `sudo -l` 可能顯示敏感權限資訊，請妥善保護輸出內容。

### 查看群組

```bash
groups
```

---

## 🔵 9.5 藍隊：程序監控

### 查看程序

```bash
ps aux
```

### 即時監控程序

```bash
top
```

### 查看程序樹

```bash
pstree
```

### 查詢指定程序

```bash
pgrep -a <process_name>
```

### 查看程序詳細資訊

```bash
ps -fp <PID>
```

---

## 🔵 9.6 藍隊：檔案與權限檢查

### 查看目前目錄

```bash
pwd
```

### 列出檔案

```bash
ls -lah
```

### 查看檔案權限

```bash
stat <filename>
```

### 搜尋檔案

```bash
find /var/log -type f
```

### 搜尋特定文字

```bash
grep -R "Failed password" /var/log
```

> 搜尋系統檔案時，請留意權限、效能與敏感資料暴露問題。

---

## 🔵 9.7 藍隊：日誌分析

### 查看最近登入

```bash
last
```

### 搜尋 SSH 失敗登入

```bash
sudo grep "Failed password" /var/log/auth.log
```

### 搜尋成功登入

```bash
sudo grep "Accepted" /var/log/auth.log
```

### 查看 SSH 日誌

```bash
sudo journalctl -u ssh --since today
```

### 即時追蹤日誌

```bash
sudo journalctl -u ssh -f
```

---

## 🔵 9.8 藍隊：檢查網路連線

### 查看目前 Socket

```bash
ss -tunap
```

### 查看監聽 Port

```bash
sudo ss -lntup
```

### 查看路由表

```bash
ip route
```

### 查看 DNS 狀態

```bash
resolvectl status
```

---

#  十、實驗驗證與故障排除

## 10.1 SSH 無法連線

### 檢查服務狀態

```bash
sudo systemctl status ssh
```

### 檢查 Port

```bash
sudo ss -ltnp | grep ':22'
```

### 檢查 UFW

```bash
sudo ufw status verbose
```

### 測試網路連通性

```bash
ping -c 4 <Ubuntu_IP>
```

### 檢查 SSH 詳細資訊

```bash
ssh -vv <username>@<Ubuntu_IP>
```

---

## 10.2 UFW 啟用後無法 SSH

### 查看目前規則

```bash
sudo ufw status numbered
```

### 允許 SSH

```bash
sudo ufw allow 22/tcp
```

### 查看防火牆狀態

```bash
sudo ufw status verbose
```

> 如果已經失去遠端連線，請透過虛擬機主控台或其他授權管理管道修正設定。

---

## 10.3 Port 顯示 filtered

可能原因：

- 防火牆規則。
- 網路設備過濾。
- 服務監聽介面不同。
- 目標主機無法回應探測封包。
- 其他安全機制。

### 檢查 UFW

```bash
sudo ufw status verbose
```

### 檢查監聽 Port

```bash
sudo ss -lntp
```

### 檢查核心日誌

```bash
sudo journalctl -k | grep UFW
```

> `filtered` 不代表一定是 UFW 造成。

---

## 10.4 SSH 服務未啟動

### 啟動服務

```bash
sudo systemctl start ssh
```

### 設定開機自啟

```bash
sudo systemctl enable ssh
```

### 查看服務日誌

```bash
sudo journalctl -u ssh -n 50
```

---

## 10.5 檢查網路介面

```bash
ip link
```

```bash
ip addr
```

### 查看路由

```bash
ip route
```

### 重新啟動網路服務

> 請依 Ubuntu 版本與網路管理工具決定適當的操作方式。

---

#  十一、終端機實用技巧

## 11.1 SSH 登出

```bash
exit
```

---

## 11.2 終端機快捷鍵

| 快捷鍵 | 功能 |
|---|---|
| `Ctrl + C` | 中斷前景程序 |
| `Ctrl + D` | 關閉目前輸入或登出 |
| `Ctrl + L` | 清除終端機畫面 |
| `Ctrl + Shift + T` | 開啟新終端機分頁（依終端機支援） |
| `Ctrl + Shift + N` | 開啟新終端機視窗（依終端機支援） |
| `Tab` | 自動補全指令或路徑 |
| `↑` / `↓` | 瀏覽歷史指令 |

---

## 11.3 Linux 常用指令

### 目前目錄

```bash
pwd
```

### 列出檔案

```bash
ls -lah
```

### 切換目錄

```bash
cd /var/log
```

### 返回上一層

```bash
cd ..
```

### 查看檔案內容

```bash
cat <filename>
```

### 分頁查看檔案

```bash
less <filename>
```

### 複製檔案

```bash
cp <source> <destination>
```

### 移動檔案

```bash
mv <source> <destination>
```

### 刪除檔案

```bash
rm <filename>
```

> ⚠️ 使用 `rm` 前請確認檔案路徑與內容，避免誤刪重要資料。

---

#  十二、實驗檢查清單

##  實驗環境

- [ ] Kali Linux 已安裝
- [ ] Ubuntu Server 已安裝
- [ ] 虛擬網路設定完成
- [ ] 兩台虛擬機位於預期網段
- [ ] 確認實驗環境與其他網路隔離

---

##  網路診斷

- [ ] 查詢 Ubuntu IP
- [ ] 查詢 Kali IP
- [ ] 確認網路介面啟用
- [ ] 查看路由表
- [ ] 測試 ICMP 連通性
- [ ] 確認 IP 位址沒有衝突

---

##  SSH 建置

- [ ] 更新 APT 套件庫
- [ ] 安裝 OpenSSH Server
- [ ] 啟動 SSH 服務
- [ ] 設定開機自啟
- [ ] 檢查服務狀態
- [ ] 確認 Port 22 監聽
- [ ] 測試 SSH 遠端連線

---

##  日誌監控

- [ ] 查看 auth.log
- [ ] 使用 journalctl
- [ ] 監控 SSH 登入事件
- [ ] 搜尋失敗登入紀錄
- [ ] 搜尋成功登入紀錄
- [ ] 確認日誌正常產生

---

##  紅隊測試

- [ ] 確認目標 IP
- [ ] 確認掃描授權範圍
- [ ] 執行單一 Port 掃描
- [ ] 執行服務版本偵測
- [ ] 記錄掃描結果
- [ ] 確認測試活動可被監控

---

##  藍隊防禦

- [ ] 建立 UFW SSH 規則
- [ ] 設定預設傳入政策
- [ ] 設定預設傳出政策
- [ ] 啟用 UFW
- [ ] 檢查防火牆規則
- [ ] 啟用適當日誌
- [ ] 確認 SSH 仍可連線
- [ ] 檢查不必要的服務
- [ ] 確認 SSH 安全設定

---

#  十三、實驗結果記錄表

## 13.1 網路資訊

| 項目 | 實驗結果 |
|---|---|
| Kali IP | |
| Ubuntu IP | |
| 網路介面 | |
| 子網路 | |
| 預設閘道 | |
| Ping 結果 | |
| 實驗日期 | |

---

## 13.2 SSH 服務

| 項目 | 實驗結果 |
|---|---|
| SSH 安裝狀態 | |
| SSH 服務狀態 | |
| SSH Port | |
| 監聽介面 | |
| SSH 登入測試 | |
| 日誌產生狀態 | |

---

## 13.3 Nmap 掃描

| 項目 | 實驗結果 |
|---|---|
| 掃描來源 | Kali |
| 掃描目標 | |
| 掃描範圍 | |
| 掃描參數 | |
| 開放 Port | |
| 關閉 Port | |
| 過濾 Port | |
| 掃描時間 | |

---

## 13.4 UFW 防火牆

| 項目 | 實驗結果 |
|---|---|
| UFW 狀態 | |
| 預設傳入政策 | |
| 預設傳出政策 | |
| SSH 規則 | |
| HTTP 規則 | |
| HTTPS 規則 | |
| 日誌狀態 | |
| Nmap 驗證結果 | |

---

#  十四、攻防演練流程總結

```text
┌─────────────────────────────┐
│ 1. 建立虛擬機實驗環境         │
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│ 2. 確認 Kali / Ubuntu 網路   │
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│ 3. Ubuntu 安裝 SSH Server   │
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│ 4. 啟動 SSH 與確認 Port 22   │
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│ 5. 藍隊啟動日誌監控           │
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│ 6. 紅隊執行授權 Nmap 探測     │
└──────────────┬──────────────┘
               ▼ 
┌─────────────────────────────┐
│ 7. 紅隊執行 SSH 連線測試      │
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│ 8. 藍隊分析 SSH 日誌         │
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│ 9. 藍隊設定 UFW 防火牆       │
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│ 10. 紅隊重新掃描驗證          │
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│ 11. 藍隊檢查規則與安全設定    │
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│ 12. 完成實驗結果與紀錄        │
└─────────────────────────────┘
```

---

#  十五、延伸學習方向

## Linux 系統管理

- Linux 使用者與群組管理
- 檔案權限與 ACL
- systemd 服務管理
- APT 套件管理
- Linux 網路診斷

## 網路安全

- TCP/IP 基礎
- TCP 三次握手
- DNS 與 HTTP/HTTPS
- 防火牆原理
- 網路分段與存取控制

## 紅隊技能

- Nmap 探測
- 網路服務識別
- SSH 安全測試
- 服務設定弱點分析
- 授權環境中的安全驗證

## 藍隊技能

- Linux 日誌分析
- SSH 安全強化
- UFW 防火牆管理
- 服務與程序監控
- 入侵偵測與事件回應

## 進階資安

- SIEM / SOC
- IDS / IPS
- Fail2ban
- Suricata
- Wireshark
- MITRE ATT&CK
- 事件回應流程

---

# ⚠️ 最後安全提醒

本手冊的所有紅隊操作，皆應限制於：

1. 自己擁有的虛擬機。
2. 明確授權的實驗環境。
3. 隔離的測試網路。
4. 不影響其他使用者與系統的範圍。

**學習資安的核心不只是攻擊，而是理解攻擊原理、發現風險，並建立有效的防禦與監控能力。**