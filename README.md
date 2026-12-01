# Zeus / Eden Code Generator (Informant + Interrogation)

A single-file web page that makes one line of Arma 3 code for an **informant** (dialogue menu, subtitles, intel written to the diary) or an **interrogation** (arrest, question, intimidate, pistol whip, execute). No install, no server: download `Generator.html` and open it in a browser. English and 中文 are built in (follows your browser language).

## Steam Workshop
Example composition and full description: https://steamcommunity.com/sharedfiles/filedetails/?id=3848532794

## Use
1. Download `Generator.html` (open it on GitHub, click "Download raw file") and open it in your browser.
2. Pick the **Informant** or **Interrogation** tab, edit the names and lines, press **Copy**.
3. Paste the code into a unit's **init field in Eden** (or save it as a composition), or run it on a unit with **ZEN "Execute Code"** (target Local).

For Zeus-placed compositions the mission needs `zeusCompositionScriptLevel = 2;` in `description.ext`. The server must allow `remoteExec "spawn"`.

## Requirements
No mods. Optional: **ACE + CBA** only if you choose the "only after ACE handcuffs" start mode. Without ACE, choose "no ACE: arrest" (scroll menu "Arrest", within 2 m).

## Write the lines with Claude
Describe your character to Claude and ask for the import JSON, then paste it into the page's **Import** box.

## Credits
Inspired by the "Interrogation / Execution Module" by Ball, Dragon (M9-SD), MIT License: https://steamcommunity.com/sharedfiles/filedetails/?id=3041863730

## License
MIT, see `LICENSE`.

---

# Zeus / Eden 代碼產生器（線人 + 審訊）

單一檔案的網頁，產生一行 Arma 3 代碼，用於**線人**（對話選單、字幕、情報寫進日誌）或**審訊**（逮捕、問話、威嚇、槍托、處決）。不用安裝、不用架站：下載 `Generator.html`，用瀏覽器開啟即可。內建中文和 English（依瀏覽器語言）。

## Steam 工作坊
範例組合和完整說明：https://steamcommunity.com/sharedfiles/filedetails/?id=3848532794

## 用法
1. 下載 `Generator.html`（在 GitHub 上開啟檔案，按「Download raw file」），用瀏覽器開啟。
2. 選**線人**或**審訊**分頁，改名字和台詞，按**複製**。
3. 貼進 Eden 單位的 **init 欄位**（或存成組合），或用 **ZEN「執行代碼」**（目標選本地）對單位執行。

用 Zeus 放置組合時，任務的 `description.ext` 需要 `zeusCompositionScriptLevel = 2;`。伺服器需允許 `remoteExec "spawn"`。

## 需求
不需要模組。只有選「被 ACE 上銬後才能審訊」時才需要 **ACE + CBA**。沒有 ACE 請選「沒有 ACE：逮捕」（滾輪選單「逮捕」，2 公尺內）。

## 讓 Claude 寫台詞
把角色描述給 Claude，請它產生匯入用的 JSON，貼進網頁的**匯入**框。

## 致謝
靈感來自 Ball, Dragon（M9-SD）的「Interrogation / Execution Module」，MIT 授權：https://steamcommunity.com/sharedfiles/filedetails/?id=3041863730

## 授權
MIT，見 `LICENSE`。
