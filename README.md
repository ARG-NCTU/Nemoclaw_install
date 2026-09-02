# 🦞 NemoClaw（龍蝦）安裝教學

> 最後更新：2026-07-13  
> 本文件教你在 **macOS、Windows 或 Linux** 上安裝：
>
> 1. **Ollama**：在本機執行 AI 模型  
> 2. **NemoClaw**：以安全沙盒執行 OpenClaw Agent  
>
> 安裝程式的選項文字可能會隨版本稍微改變。只要依照本文件標示的「建議選擇」操作即可。

---

## 目錄

- [0. 安裝前先確認](#0-安裝前先確認)
- [1. 依作業系統準備環境](#1-依作業系統準備環境)
  - [macOS](#a-macos)
  - [Windows 11](#b-windows-11)
  - [Ubuntu Linux](#c-ubuntu-linux)
- [2. 安裝 Ollama](#2-安裝-ollama)
- [3. 安裝 NemoClaw](#3-安裝-nemoclaw)
- [4. 安裝途中問題怎麼選](#4-安裝途中問題怎麼選)
- [5. 確認安裝成功](#5-確認安裝成功)
- [6. 第一次使用 OpenClaw](#6-第一次使用-openclaw)
- [7. 電腦重開機後](#7-電腦重開機後)
- [8. 常見問題](#8-常見問題)
- [9. 常用指令](#9-常用指令)

---

# 0. 安裝前先確認

## 硬體需求

| 項目 | 最低需求 | 建議 |
|---|---:|---:|
| CPU | 4 核心 | 4 核心以上 |
| 記憶體 RAM | 8 GB | 16 GB 以上 |
| 可用硬碟空間 | 20 GB | 40 GB 以上 |
| GPU | 非必要 | 有 GPU 會比較快 |

> AI 模型可能占用數 GB 到數十 GB。硬碟空間不足時，模型下載或沙盒建置可能失敗。

## 支援環境

- **macOS**：建議 Apple Silicon，並使用 Docker Desktop 或 Colima。
- **Windows 11**：NemoClaw 必須在 **WSL2 Ubuntu** 中執行。
- **Linux**：建議 Ubuntu 24.04。

## 最後會安裝的架構

```text
你的電腦
├── Ollama
│   └── 在本機執行 AI 模型
│
├── Docker / Colima
│   └── 提供容器環境
│
└── NemoClaw
    └── OpenShell 安全沙盒
        └── OpenClaw Agent
```

---

# 1. 依作業系統準備環境

請只做自己作業系統的部分。

---

## A. macOS

### A-1. 開啟 Terminal

按下：

```text
Command + 空白鍵
```

搜尋：

```text
Terminal
```

然後開啟。

### A-2. 安裝 Xcode Command Line Tools

在 Terminal 輸入：

```bash
xcode-select --install
```

若跳出視窗，選擇：

```text
Install
```

若顯示已安裝，就直接進行下一步。

### A-3. 安裝容器環境

可選擇 **Docker Desktop** 或 **Colima**，二選一即可。

#### 方法一：Docker Desktop

1. 前往 Docker Desktop 官方網站。
2. 下載適合自己 Mac 的版本。
3. 將 Docker 拖入「應用程式」。
4. 開啟 Docker。
5. 等待上方選單列出現 Docker 圖示，並確認 Docker 已啟動。

驗證：

```bash
docker info
```

只要有顯示 Docker Server 資訊，就代表成功。

#### 方法二：Colima

先確認已安裝 Homebrew。若沒有，先到：

```text
https://brew.sh/
```

依官網指示安裝。

接著執行：

```bash
brew install colima docker
```

啟動 Colima：

```bash
colima start --cpu 4 --memory 8
```

驗證：

```bash
docker info
```

> 每次 Mac 重開機後，若 Colima 沒有自動啟動，可再次執行：
>
> ```bash
> colima start
> ```

完成後前往：[2. 安裝 Ollama](#2-安裝-ollama)。

---

## B. Windows 11

> NemoClaw 不直接在一般 PowerShell 或 CMD 中執行，而是在 WSL2 的 Ubuntu 中執行。

### B-1. 以系統管理員身分開啟 PowerShell

1. 按 Windows 鍵。
2. 搜尋 `PowerShell`。
3. 右鍵選擇「以系統管理員身分執行」。

### B-2. 啟用 WSL2

輸入：

```powershell
wsl --install --no-distribution
```

若系統要求重新開機，請先重新開機。

### B-3. 安裝 Ubuntu 24.04

重新以系統管理員身分開啟 PowerShell：

```powershell
wsl --install -d Ubuntu-24.04
```

安裝完成後會開啟 Ubuntu，並詢問：

```text
Enter new UNIX username:
```

輸入你想使用的英文帳號，例如：

```text
student
```

接著詢問：

```text
New password:
```

輸入密碼。

> 輸入 Linux 密碼時，畫面不會出現星號或文字，這是正常現象。輸入完成後按 Enter 即可。

再次輸入密碼確認：

```text
Retype new password:
```

設定完成後輸入：

```bash
exit
```

### B-4. 確認 WSL2

回到 PowerShell：

```powershell
wsl -l -v
```

預期看到類似：

```text
NAME            STATE           VERSION
Ubuntu-24.04    Running         2
```

若 VERSION 是 1，執行：

```powershell
wsl --set-version Ubuntu-24.04 2
```

### B-5. 安裝 Docker Desktop

1. 安裝 Docker Desktop。
2. 開啟 Docker Desktop。
3. 進入：

```text
Settings
→ Resources
→ WSL Integration
```

4. 開啟 Ubuntu-24.04 的整合。
5. 按下 Apply / Restart。

### B-6. 進入 Ubuntu

在 PowerShell 輸入：

```powershell
wsl -d Ubuntu-24.04
```

在 Ubuntu 中驗證 Docker：

```bash
docker info
```

若看到：

```text
Cannot connect to the Docker daemon
```

請確認：

1. Docker Desktop 已開啟。
2. Docker Desktop 的 WSL Integration 已開啟。
3. Ubuntu-24.04 已被勾選。

> 後面的所有 NemoClaw 指令，都要在這個 Ubuntu 視窗內執行。

完成後前往：[2. 安裝 Ollama](#2-安裝-ollama)。

---

## C. Ubuntu Linux

以下以 Ubuntu 24.04 為例。

### C-1. 更新套件

```bash
sudo apt update
```

系統若詢問密碼，輸入你的 Linux 密碼。

### C-2. 安裝必要工具

```bash
sudo apt install -y curl zstd binutils
```

### C-3. 安裝 Docker

```bash
curl -fsSL https://get.docker.com | sh
```

將自己的帳號加入 Docker 群組：

```bash
sudo usermod -aG docker "$USER"
```

讓設定立即生效：

```bash
newgrp docker
```

驗證：

```bash
docker info
```

若能看到 Docker Server 資訊，就代表成功。

完成後前往：[2. 安裝 Ollama](#2-安裝-ollama)。

---

# 2. 安裝 Ollama

Ollama 負責在本機執行 AI 模型。

---

## macOS

### 建議方法：官方應用程式

1. 前往：

```text
https://ollama.com/download
```

2. 下載 macOS 版本。
3. 將 Ollama 拖入「應用程式」。
4. 開啟 Ollama。
5. 若系統詢問是否允許建立 `ollama` 指令連結，請選擇允許。

驗證：

```bash
ollama --version
```

---

## Windows WSL / Ubuntu Linux

在 Ubuntu 終端機執行：

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

驗證：

```bash
ollama --version
```

啟動 Ollama：

```bash
ollama serve
```

若顯示：

```text
address already in use
```

通常代表 Ollama 已經在執行，不需要再啟動一次。

若 `ollama serve` 持續占用目前視窗，可以：

1. 按 `Ctrl + C` 停止。
2. 讓 NemoClaw 安裝程式稍後自動啟動 Ollama。

---

## 測試 Ollama 是否正常

執行：

```bash
curl http://127.0.0.1:11434/api/version
```

正常時會看到類似：

```json
{"version":"..."}
```

也可以查看已下載模型：

```bash
ollama list
```

> 一開始沒有任何模型是正常的。NemoClaw 的安裝精靈可以幫你選擇並下載模型。

---

# 3. 安裝 NemoClaw

## 3-1. 先確認 Docker 已啟動

```bash
docker info
```

若失敗，先處理 Docker，再繼續。

## 3-2. 執行官方安裝程式

```bash
curl -fsSL https://www.nvidia.com/nemoclaw.sh | bash
```

安裝程式會自動進行：

1. 檢查作業系統。
2. 檢查 Docker。
3. 檢查或安裝 Node.js。
4. 安裝 NemoClaw CLI。
5. 啟動 `nemoclaw onboard` 設定精靈。
6. 建立 OpenShell Gateway。
7. 建立 OpenClaw 沙盒。
8. 設定 Ollama 與 AI 模型。

---

# 4. 安裝途中問題怎麼選

> 選項的編號或文字可能因版本不同而略有差異。請以選項名稱為準，不要只看編號。  
> 在大部分畫面中，直接按 Enter 會使用中括號 `[...]` 內的預設值。

---

## 問題 1：第三方軟體授權

畫面可能類似：

```text
Third-party software notice
Do you accept the third-party software terms? [y/N]:
```

輸入：

```text
y
```

再按 Enter。

---

## 問題 2：是否安裝缺少的相依套件

可能出現：

```text
Install missing dependencies? [Y/n]:
```

建議：

```text
直接按 Enter
```

或輸入：

```text
y
```

若要求 `sudo` 密碼，輸入你的電腦或 Linux 使用者密碼。

---

## 問題 3：是否使用 Express Install

這個問題不一定會出現，Windows WSL、DGX 等環境比較可能看到：

```text
Use express install? [Y/n]:
```

### 想用最簡單的自動設定

輸入：

```text
y
```

或直接按 Enter。

### 想依照本文件手動選 Local Ollama

輸入：

```text
n
```

> 若選 Express Install，後續部分問題可能會被自動略過，這是正常的。

---

## 問題 4：選擇 Agent

可能出現：

```text
Choose an agent:
1) OpenClaw
2) Hermes
3) LangChain Deep Agents Code
```

本教學選擇：

```text
OpenClaw
```

通常輸入：

```text
1
```

若沒有詢問，代表系統已使用預設的 OpenClaw。

---

## 問題 5：選擇 AI 推論來源

畫面可能類似：

```text
Choose an inference provider:

1) NVIDIA Endpoints
2) OpenRouter
3) OpenAI
4) Other OpenAI-compatible endpoint
5) Anthropic
6) Other Anthropic-compatible endpoint
7) Google Gemini
8) Local Ollama (localhost:11434)
9) Model Router

Choose [1]:
```

本教學使用本機 Ollama，因此選：

```text
Local Ollama
```
若沒有NVIDIA獨顯請選[1] (需先上網申請API key)

依目前常見畫面輸入：

```text
8
```

> 請以 `Local Ollama` 的文字為準。未來版本的編號可能改變。

---

## 問題 6：Ollama 尚未啟動或版本過舊

可能出現：

```text
Ollama is installed but not running.
Start Ollama now? [Y/n]:
```

建議：

```text
直接按 Enter
```

可能出現：

```text
Upgrade Ollama? [Y/n]:
```

建議：

```text
直接按 Enter
```

若 Ollama 尚未安裝，也可能詢問：

```text
Install Ollama? [Y/n]:
```

建議：

```text
直接按 Enter
```

---

## 問題 7：選擇 AI 模型

可能顯示目前已有的模型，或提供數個推薦模型：

```text
Choose a model:
1) ...
2) ...
3) ...
Choose [推薦模型]:
```

第一次安裝建議：

```text
直接按 Enter，使用系統依硬體選出的推薦模型
```

若電腦記憶體較少，請選清單中較小的模型。

下載模型時會顯示進度。模型可能有數 GB，等待數分鐘到數十分鐘都可能是正常的。

> 不要在下載途中關閉終端機或讓電腦睡眠。

---

## 問題 8：輸入沙盒名稱

畫面可能類似：

```text
Sandbox name [my-assistant]:
```

建議直接使用：

```text
my-assistant
```

可以直接按 Enter。

若要自訂，請只使用：

- 英文字母
- 數字
- 連字號 `-`

例如：

```text
fl-lab-assistant
```

後續指令中的 `<沙盒名稱>` 都要換成這裡輸入的名稱。

本文件後續統一使用：

```text
my-assistant
```

---

## 問題 9：確認設定

可能出現設定摘要：

```text
Provider: Local Ollama
Model: ...
Sandbox: my-assistant

Continue? [Y/n]:
```

確認內容正確後：

```text
直接按 Enter
```

---

## 問題 10：是否開啟 Web Search

可能出現：

```text
Configure web search? [y/N]:
```

第一次安裝建議：

```text
直接按 Enter
```

也就是先選 No。

之後有需要再設定即可。

---

## 問題 11：是否設定通訊平台

可能出現：

```text
Configure a messaging channel?
1) No
2) Telegram
3) Discord
4) Slack
5) WhatsApp
6) WeChat
```

第一次安裝建議選：

```text
No
```

通常輸入：

```text
1
```

> Telegram、Discord、Slack 等服務通常需要 Token。第一次安裝先跳過，可減少錯誤。

---

## 問題 12：選擇 Network Policy

可能出現：

```text
Choose a network policy tier:
1) Restricted
2) Balanced
3) Open
```

建議選擇：

```text
Balanced
```

通常直接按 Enter 即可。

三種模式差異：

| 模式 | 說明 |
|---|---|
| Restricted | 網路權限最少，限制最嚴格 |
| Balanced | 一般開發與使用的建議設定 |
| Open | 允許較多第三方服務與網路存取 |

---

## 問題 13：確認網路 Presets

可能出現多個可勾選的網路規則。

第一次安裝建議：

```text
保留預設選項
```

依畫面提示選擇 Continue、Done 或直接按 Enter。

---

## 問題 14：建立與啟動沙盒

可能出現：

```text
Build and start the sandbox? [Y/n]:
```

建議：

```text
直接按 Enter
```

接著會開始：

1. 下載容器映像。
2. 建置 NemoClaw 沙盒。
3. 啟動 OpenShell Gateway。
4. 建立 OpenClaw。
5. 測試 Ollama 模型。
6. 套用 Network Policy。

這個步驟可能需要一段時間。

---

# 5. 確認安裝成功

安裝完成後，畫面通常會顯示 Ready summary。

## 5-1. 確認 NemoClaw 指令

```bash
nemoclaw --version
```

若顯示：

```text
command not found: nemoclaw
```

macOS 常用：

```bash
source ~/.zshrc
```

Ubuntu / WSL 常用：

```bash
source ~/.bashrc
```

或關閉終端機後重新開啟。

## 5-2. 查看沙盒狀態

```bash
nemoclaw my-assistant status
```

理想狀態應包含：

```text
Ready
```

## 5-3. 取得 Dashboard 網址

```bash
nemoclaw my-assistant dashboard-url --quiet
```

將終端機印出的完整網址複製到瀏覽器開啟。

> Dashboard 網址可能包含登入 Token，請不要公開分享。

---

# 6. 第一次使用 OpenClaw

## 方法一：使用瀏覽器 Dashboard

取得網址：

```bash
nemoclaw my-assistant dashboard-url --quiet
```

將網址貼到瀏覽器。

---

## 方法二：使用終端機

連入沙盒：

```bash
nemoclaw my-assistant connect
```

連入後啟動 OpenClaw 文字介面：

```bash
openclaw tui
```

接著可以輸入：

```text
Hello! Please introduce yourself.
```

或：

```text
請用繁體中文介紹你可以完成哪些工作。
```

## 離開方式

先離開 OpenClaw：

```text
/exit
```

再離開沙盒：

```bash
exit
```

---

# 7. 電腦重開機後

## macOS 使用 Docker Desktop

1. 開啟 Docker Desktop。
2. 開啟 Ollama。
3. 執行：

```bash
nemoclaw my-assistant status
```

## macOS 使用 Colima

```bash
colima start
```

確認 Ollama 已執行：

```bash
curl http://127.0.0.1:11434/api/version
```

再執行：

```bash
nemoclaw my-assistant status
```

## Windows

1. 開啟 Docker Desktop。
2. 開啟 PowerShell。
3. 進入 Ubuntu：

```powershell
wsl -d Ubuntu-24.04
```

4. 檢查：

```bash
docker info
nemoclaw my-assistant status
```

## Linux

確認 Docker：

```bash
docker info
```

確認 Ollama：

```bash
curl http://127.0.0.1:11434/api/version
```

檢查 NemoClaw：

```bash
nemoclaw my-assistant status
```

---

# 8. 常見問題

## 問題 1：`nemoclaw: command not found`

執行：

```bash
source ~/.bashrc
```

macOS Zsh：

```bash
source ~/.zshrc
```

仍無效時，關閉並重新開啟終端機。

---

## 問題 2：Docker 沒有啟動

錯誤可能類似：

```text
Cannot connect to the Docker daemon
```

### macOS

- 開啟 Docker Desktop，或執行：

```bash
colima start
```

### Windows

- 開啟 Docker Desktop。
- 確認 WSL Integration 已勾選 Ubuntu-24.04。

### Linux

```bash
sudo systemctl start docker
```

---

## 問題 3：Ollama 無法連線

先檢查：

```bash
curl http://127.0.0.1:11434/api/version
```

若無法連線，啟動：

```bash
ollama serve
```

---

## 問題 4：`port 11434 already in use`

代表已有程式占用 Ollama 的預設連接埠。

查看程序：

### macOS / Linux / WSL

```bash
lsof -i :11434
```

通常是 Ollama 已經在執行，不需要再次執行 `ollama serve`。

> Windows 使用者不要同時在 Windows 和 WSL 中各啟動一個 Ollama，否則容易衝突。請只選一種方式。

---

## 問題 5：模型下載很久

模型通常有數 GB，等待一段時間是正常的。

請確認：

1. 網路連線正常。
2. 電腦沒有進入睡眠。
3. 硬碟空間足夠。
4. 不要關閉終端機。

若中斷，重新執行安裝或 onboarding，已下載的部分通常可以繼續使用。

---

## 問題 6：安裝中途失敗或被中斷

繼續上次未完成的安裝：

```bash
nemoclaw onboard --resume
```

放棄上次狀態並重新開始：

```bash
nemoclaw onboard --fresh
```

> `--fresh` 會丟棄未完成的 onboarding 狀態。確定要重新設定時再使用。

---

## 問題 7：Linux 安裝 Docker 後仍沒有權限

執行：

```bash
newgrp docker
```

再檢查：

```bash
docker info
```

若仍失敗，登出 Linux 帳號後重新登入。

---

## 問題 8：Windows 的 Ubuntu 看不到 Docker

打開 Docker Desktop：

```text
Settings
→ Resources
→ WSL Integration
```

確認已開啟：

```text
Ubuntu-24.04
```

然後重新啟動 Docker Desktop。

---

## 問題 9：記憶體不足或建置被系統終止

可能看到：

```text
Out of memory
Killed
```

處理方式：

1. 關閉其他大型程式。
2. 改選較小的 Ollama 模型。
3. 確認至少有 8 GB RAM，建議 16 GB。
4. 確認至少有 20 GB 可用硬碟空間。

---

## 問題 10：沙盒狀態不是 Ready

先等待一到數分鐘，再執行：

```bash
nemoclaw my-assistant status
```

接著執行診斷：

```bash
nemoclaw my-assistant doctor
```

---

# 9. 常用指令

## 查看版本

```bash
nemoclaw --version
ollama --version
docker --version
```

## 查看沙盒狀態

```bash
nemoclaw my-assistant status
```

## 連入沙盒

```bash
nemoclaw my-assistant connect
```

## 啟動 OpenClaw TUI

連入沙盒後：

```bash
openclaw tui
```

## 取得 Dashboard 網址

```bash
nemoclaw my-assistant dashboard-url --quiet
```

## 查看 Ollama 模型

```bash
ollama list
```

## 查看 Docker 狀態

```bash
docker info
```

## 繼續中斷的安裝

```bash
nemoclaw onboard --resume
```

## 全新開始 onboarding

```bash
nemoclaw onboard --fresh
```

---

# 完成檢查表

安裝完成後，逐項確認：

- [ ] `docker info` 可以正常執行
- [ ] `ollama --version` 可以正常執行
- [ ] `curl http://127.0.0.1:11434/api/version` 有回應
- [ ] `nemoclaw --version` 可以正常執行
- [ ] `nemoclaw my-assistant status` 顯示 Ready
- [ ] Dashboard 可以開啟，或可以執行 `nemoclaw my-assistant connect`
- [ ] 連入沙盒後可以執行 `openclaw tui`
- [ ] OpenClaw 可以正常回答問題

---

# 官方資料

- NVIDIA NemoClaw GitHub  
  <https://github.com/NVIDIA/NemoClaw>

- NVIDIA NemoClaw 文件  
  <https://docs.nvidia.com/nemoclaw/>

- NVIDIA NemoClaw Quickstart  
  <https://docs.nvidia.com/nemoclaw/user-guide/openclaw/get-started/quickstart>

- Ollama 官方網站  
  <https://ollama.com/>

- Ollama 官方文件  
  <https://docs.ollama.com/>

- Docker Desktop  
  <https://www.docker.com/products/docker-desktop/>
