# Personal Profile Skill（個人化深度訪談與專屬顧問）

一個為 **Antigravity** 設計的個人化 Skill：先透過**動態分支深度訪談**了解你的成長背景、個性、價值觀、情緒與壓力反應、決策習慣與溝通偏好，再將洞察整理為你的專屬本機檔案；之後只要呼叫此 Skill，AI 就會依照「懂你的方式」回答問題與給建議。

## 特色

* **動態分支訪談引擎**：不是死板問卷。AI 會根據你回答中的情緒詞、內在拉扯、簡短回應或跨主題關聯，即時調整追問方向。
* **7 大深度模組**：涵蓋成長背景、充放電與個性底色、核心價值與人際底線、情境壓力反應、決策盲點、日常節奏與目標、AI 互動憲章。
* **支援斷點續聊**：進度自動記錄於本機 `profile.md`，隨時可以暫停、改天無縫接續，或隨人生階段隨時增量更新。
* **隱私與題庫分離**：個人檔案（`references/profile.md`）預設列於 `.gitignore`，僅存於你自己的電腦；未來 `git pull` 更新題庫時不會覆蓋或外洩你的個人資料。

---

## 安裝方式

### 方法 1：全域安裝（推薦，所有專案與對話皆可用）

**Windows（PowerShell）：**

```powershell
git clone https://github.com/ookun1415/personal-profile-skill.git "$env:USERPROFILE\.gemini\config\skills\personal-profile"
```

**macOS / Linux：**

```bash
git clone https://github.com/ookun1415/personal-profile-skill.git ~/.gemini/config/skills/personal-profile
```

### 方法 2：僅安裝於單一專案

在你的專案根目錄執行：

```bash
git clone https://github.com/ookun1415/personal-profile-skill.git .agents/skills/personal-profile
```

### 方法 3：手動下載 ZIP

1. 點擊本頁面右上角的 **Code → Download ZIP** 並解壓縮。
2. 將解壓後的資料夾改名為 `personal-profile`，放入：
   * Windows：`C:\Users\<你的使用者名稱>\.gemini\config\skills\personal-profile\`
   * macOS / Linux：`~/.gemini/config/skills/personal-profile/`

---

## 開始使用

放進指定目錄後，Antigravity 會自動載入此 Skill，不需要額外設定。

1. **首次建檔（深度訪談）**
   開啟新對話並輸入：
   > 「啟動 `personal-profile`，開始幫我做個人化訪談」

   AI 會自動從 `references/profile.template.md` 建立你專屬的本機 `references/profile.md`，並分階段一題一題與你對談。

2. **中斷後繼續訪談**
   > 「繼續我的 `personal-profile` 訪談」

3. **日常個人化建議**
   建檔完成（或完成部分模組）後，隨時可說：
   > 「用 `personal-profile` 的角度，幫我分析這個決定…」
   > 「照我的個人檔案，給我關於這件事的建議」

4. **更新個人檔案**
   > 「把我最近換工作這件事更新到 `personal-profile`」

---

## 專案結構

```text
personal-profile-skill/
├── SKILL.md                         # Skill 主指令（自動切換訪談 / 顧問 / 更新三模式）
├── README.md                        # 安裝與使用說明
├── .gitignore                       # 忽略本機 references/profile.md 保護隱私
└── references/
    ├── interview-guide.md           # 7 大模組動態分支訪談題庫與追問規則
    └── profile.template.md          # 空白個人檔案模板（首次使用時自動複製為 profile.md）
```

## 更新題庫

若未來有更新訪談題庫或指示檔，在安裝目錄內執行 `git pull` 即可更新，不會影響你本機已建立的 `references/profile.md`：

```bash
git -C ~/.gemini/config/skills/personal-profile pull
```
