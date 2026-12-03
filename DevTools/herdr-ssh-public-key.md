# Herdr App 連多台電腦 / 手機前:先設 ssh public key

> Herdr App 的 **Add a machine**、手機 app 的 **Connect a machine**,都是用 ssh 連到那台電腦。
> 先把 ssh public key 設好,連線才不會一直問密碼。照下面三步做,一台電腦做一次就好。

- 🎬 影片(Herdr App 保母教學):<https://youtu.be/cyyYzCxcZWA>
- 🌐 Herdr 官網:<https://herdr.dev>
- 📱 手機 app:<https://herdr.dev/mobile>
- 📖 上一篇:[把 tmux 換掉:herdr-app + herdr-core 當 agent 工作台](https://kirinchen.dev/notes/DevTools/herdr-app-agent-workbench/)

---

## 先講兩個名詞

| 名字 | 是什麼 |
|---|---|
| 你面前這台 | 你正在用、開著 Herdr App 的電腦 |
| 要連的那台 | 上面跑著 agent、你想收進同一個畫面的另一台電腦 |

下面的 `使用者名稱` 是你在**要連的那台**的登入名稱,`那台電腦的IP` 是它的位址。

## 1. 產生金鑰

在**你面前這台**開終端機(Windows 是 PowerShell),貼這行,一路按 Enter:

```
ssh-keygen -t ed25519
```

做完會多兩個檔,放在你的使用者資料夾底下的 `.ssh` 資料夾:

| 檔案 | 是什麼 |
|---|---|
| `id_ed25519` | 私鑰,留在自己電腦,不要給任何人、不要貼進對話 |
| `id_ed25519.pub` | 公鑰,要放到別台電腦的就是這個 |

以前做過、已經有這兩個檔的,這一步跳過。

## 2. 把公鑰放到要連的那台

### Mac / Linux

```
ssh-copy-id 使用者名稱@那台電腦的IP
```

會問一次那台電腦的密碼,輸入後就放好了。

### Windows

Windows 沒有 `ssh-copy-id`。把 `.ssh` 資料夾裡 `id_ed25519.pub` 的內容,貼到那台電腦的 `~/.ssh/authorized_keys` 最後一行。

要連的那台是 Mac / Linux 的話,也可以在 PowerShell 用一行做完(會問一次密碼):

```
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh 使用者名稱@那台電腦的IP "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

## 3. 試一次

```
ssh 使用者名稱@那台電腦的IP
```

**不問密碼就進得去**,就是設好了。打 `exit` 離開,再到 Herdr App 按 **Add a machine**,填 `使用者名稱@那台電腦的IP`。

有設 ssh 設定檔(`~/.ssh/config`)的,填裡面的名字就好。

## 手機

手機 app 會自己產生一把金鑰,照 app 畫面的說明把它加到那台電腦。

連線表單這樣填:

| 欄位 | 填什麼 |
|---|---|
| Address | 那台電腦的 IP |
| User | 你在那台電腦的使用者名稱 |
| Port | 22(預設,不用改) |

## 不想自己打

直接請你的 Herdr 管家幫你設:跟它說要連哪一台、使用者名稱是什麼,它會帶你做。
私鑰和密碼不要貼進對話,問到密碼時自己在終端機輸入。

## 沒有 public IP

兩台電腦不在同一個網路、又沒有 public IP 的話,可以用 Tailscale 把它們放進同一個內網。這個之後再聊。
