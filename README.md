# PttChrome and <span>term.ptt.cc</span> Enhanced Add-on（DigitalSeaDiver fork）

> 本 fork 新增 **PttChrome+term.ptt.cc Add-on 的 ptt-term v3 相容修復版**（[`PttChrome-term-addon.user.js`](PttChrome-term-addon.user.js)，v1.9.1）。
> term.ptt.cc 在 2026-10 改用 [ptt/ptt-term](https://github.com/ptt/ptt-term) v3 後，原腳本大部分功能失效，此版本依 ptt-term 原始碼逐項修復。
> 上游 alan23273850 的 Enhanced Add-on（[`PttChrome Enhanced Add-on.user.js`](PttChrome%20Enhanced%20Add-on.user.js)）原封不動保留，原說明見本頁下方。

## 本 fork 變動檔案

| 檔案 | 狀態 | 說明 |
|---|---|---|
| [`PttChrome-term-addon.user.js`](PttChrome-term-addon.user.js) | **新增** | 以 avan 的 PttChrome+term.ptt.cc Add-on v1.7.1 為基底，修復 ptt-term v3 相容問題（v1.8.0），並新增[反白後拖曳搜尋](#反白後拖曳搜尋v190)（v1.9.0） |
| `README.md` | **修改** | 新增本 fork 說明、變動檔案、協力者與致謝；原 README 內容完整保留於下方 |
| `PttChrome Enhanced Add-on.user.js` | 未變動 | 上游 Enhanced Add-on v1.2.3 |
| `LICENSE` | 未變動 | MIT |

## 協力者

- [DigitalSeaDiver](https://github.com/DigitalSeaDiver)：修改、實測
- Claude（Anthropic）：協助比對 ptt-term v3 原始碼、除錯與撰寫說明

## 感謝原作者

本專案建立在以下作者的成果之上，謹此致謝：

- **[avan](https://greasyfork.org/zh-TW/users/214281-avan)**：[PttChrome+term.ptt.cc Add-on](https://greasyfork.org/zh-TW/scripts/372391-pttchrome-add-on-ptt) 原作者，本修復版的程式碼基底（MIT）
- **[alan23273850](https://github.com/alan23273850)**（Tsai, Wei-Lun）：[PttChrome and term.ptt.cc Enhanced Add-on](https://github.com/alan23273850/PttChrome-and-term.ptt.cc-Enhanced-Add-on) 作者，本 repo 的上游
- **[Lalong](https://greasyfork.org/zh-TW/users/154761-lalong)**：[PttChrome Long Change](https://greasyfork.org/zh-TW/scripts/370274-pttchrome-long-change)，推噓樓數計算的功能發想
- **[osk2](https://github.com/osk2)**：ptt-comment-flag，IP 國旗功能原始碼
- [iamchucky/PttChrome](https://iamchucky.github.io/PttChrome/) 與 [ptt/ptt-term](https://github.com/ptt/ptt-term) 的開發者

---

## ptt-term v3 相容修復版說明


[PttChrome+term.ptt.cc Add-on](https://greasyfork.org/zh-TW/scripts/372391-pttchrome-add-on-ptt)（原作者 avan，MIT）的修復版。
原腳本 v1.7.1 在 term.ptt.cc 改用 [ptt/ptt-term](https://github.com/ptt/ptt-term) v3（2026-10，`package.json` 版本 3.0.3）後大部分功能失效。本 repo 是依照 ptt-term 原始碼找出失效原因，逐步修好的紀錄。

- 腳本：[`PttChrome-term-addon.user.js`](PttChrome-term-addon.user.js)（v1.9.1）
- 安裝：在篡改猴（Tampermonkey）新增腳本，貼上檔案內容。第一次查詢 IP 國旗時，篡改猴會詢問是否允許連線到 `ip-api.com`

### 反白後拖曳搜尋（v1.9.0）

用滑鼠反白文字後，按住反白處拖到畫面任一處放開，就會開新分頁搜尋，預設使用 Google。

- 拖曳距離不到 30px 視為誤觸，不會搜尋；拖曳中按 Esc 可取消
- 反白跨越多行時會合併成一行，並排除本腳本加上的樓層數字；最多取前 200 字
- 直接拖曳連結或圖片不會觸發
- 放開滑鼠後，若反白被網站自行清掉，會自動還原（v1.9.1）。例如開啟「選取文字時自動複製文字」但剪貼簿寫入失敗時，ptt-term 會改用隱藏輸入框複製，反白因此消失。單擊或按鍵仍可照常取消反白
- 勾選「是否顯示DeBug紀錄」可看到反白、還原與拖曳的過程

可在右上角 Settings 調整：

| 設定 | 預設 | 說明 |
|---|---|---|
| 是否啟用反白後拖曳搜尋 | 開 | |
| 拖曳搜尋使用的搜尋引擎 | Google | 另有 Bing、DuckDuckGo、Yahoo奇摩、YouTube、維基百科、自訂 |
| 自訂搜尋網址 | （空白） | 搜尋引擎選「自訂」時使用，以 `%s` 代表搜尋文字，例如 `https://www.ptt.cc/bbs/Gossiping/search?q=%s`。未填或格式不正確時改用 Google |

### 修復過程

#### 第一輪：比對 ptt-term v3 原始碼，推測失效的地方

| # | ptt-term v3 的變更（原始碼位置） | 影響 | 修法 |
|---|---|---|---|
| 1 | 預設改用 **Canvas 繪製**（`src/js/pref.js` `useCanvasEngine: true`），`#mainContainer` 裡只有 `<canvas>`，沒有文字 DOM | 終端畫面上幾乎全部功能 | 新增「強制使用 DOM 繪製引擎」選項（預設開），只在執行時切換，不改使用者存的偏好 |
| 2 | `span[type="bbsrow"]`、`span[data-type="bbsline"]` 改名為 `termrow`、`termline`（`src/components/Row/`） | 樓層、黑名單、國旗、合併 ID | term 端改用新名稱，PttChrome 照舊 |
| 3 | 好讀模式改畫在 `#TermWindow > #easyReadingOverlay > #easyReadingContent`（`src/plugins/easy_reading/EasyReading.js`） | 樓層、國旗 | 新增 `getRoot()` 依好讀模式切換掃描範圍；新增 `rowOf()` 讓找上/下一列在兩種結構都正確 |
| 4 | `#mainContainer` 換引擎時會重建 | MutationObserver 失效 | 改聽 `window.app` 的 `term:screen-update`、`term:connect` 事件，並觀察 `#TermWindow` |
| 5 | 內建「登入輔助」視窗會設定 `app.modalShown`，開著時貼上事件被忽略；Canvas 下 `innerText` 讀不到畫面 | 自動登入、跳過歡迎畫面、進我的最愛 | 改從 `app.buf.getRowText()` 讀畫面文字、用 `app.send()` 送鍵，並關掉登入輔助視窗 |
| 6 | `#reactAlert` 重連按鈕的結構改了 | 重連後自動登入 | 改用 `term:connect` 事件 |
| 7 | 內建預覽結構變成 `div > .easyReadingImgContainer > img`（`src/plugins/media_previewer/ImagePreviewer.js`） | 隱藏黑名單的圖片預覽 | 更新 CSS 選擇器 |
| 8 | 內建預覽已支援 `pbs.twimg.com` 和有副檔名的 meee 圖 | 預覽重複出現 | 內建預覽開著時跳過這兩種 |
| 9 | 內建 AID（`#xxxxxxxx`）超連結（`src/js/sites/ptt.js` `detectCustomLinks`） | `<a>` 包兩層 | term 端不再自己轉 AID |
| 10 | 列表頁沒有 `bbsrow[srow=0]` 了 | 看板名稱判斷 | 改從緩衝區第一列讀，讀不到就用 `app.site.currentBoard` |

和 ptt-term 無關，但一起修掉的問題：

- 國旗查詢服務 `osk2.me:9977` 已經沒有回應（連線逾時），改用 `ip-api.com` 批次查詢（透過 `GM_xmlhttpRequest`）
- `@match term.ptt.cc/*` 少了協定，改成 `https://term.ptt.cc/*`
- 預覽圖原本用 `outerHTML +=` 插入，會讓後續處理改到已脫離畫面的節點，改成 `insertAdjacentHTML`
- 自動登入輪詢每次都跳過第一項（`idx = 0` 後又被 `++`）
- 同一批 IP 每秒重複查詢
- YouTube 預覽也支援 `/shorts/`、`/live/`

#### 第二輪：好讀模式下推文樓層沒出現

**原因**：新版把每一段英數字再包一層 `<span class="term-ascii">`（`src/components/Row/WordSegmentBuilder/index.js`）。

```html
<!-- 舊 -->
<span class="q11 b0">userA</span>
<!-- 新 -->
<span class="q11 b0"><span class="term-ascii">userA</span></span>
```

原本用 `innerHTML` 比對 `/^([^ ]+)[ ]*$/` 抓推文 ID。現在 innerHTML 裡有 `<span class=...>`，中間有空白，所以比對失敗。推文行沒被加上 `blu_ID` class，樓層就不會加。

**修法**：
- 推文 ID 改用 `textContent` 讀，而且只認「推/噓/→」開頭的行
- 掃描前先替所有推文行加上 `blu_ID`，讓往下找第一則推文時認得出來
- 找第一則推文時略過空白列
- 「※ 文章網址:」「※ 轉錄者:」、合併相同作者 ID、列表頁黑名單，都改用文字判斷

#### 第三輪：選單畫面出現樓層

Debug 紀錄出現「作者筆數：0、留言筆數：22」，代表選單整頁 22 列都被當成推文。

**原因**：
1. 用 `span.q2` 的 `innerHTML.length > 10` 判斷文章頁，多了 `term-ascii` 包裝後，選單上很短的綠字也會超過 10
2. DOM 引擎下 preact 換頁會重用同一批列元素。用 `innerHTML = ...` 插入樓層會切斷 preact 的子節點參照，樓層和 class 就留到了選單畫面

**修法**：
- 文章頁判斷改成：要有綠色的「※ 發信站／文章網址」或 IP，或有「推/噓/→ ID:」格式的行
- 判定為選單或列表時，清掉所有樓層、國旗、推文 class、預覽圖
- 每列記下原始文字（`data-addon-sig`），文字一變就清掉舊的樓層和國旗
- 樓層、國旗改用 `insertAdjacentHTML` 插入，合併 ID 改成直接修改文字節點，不破壞 preact 的畫面更新

### 測試

在瀏覽器裡用模擬 ptt-term v3 結構的 DOM（`termrow` / `termline` / `term-ascii`、好讀模式容器）實際執行腳本：

| 情境 | 結果 |
|---|---|
| 好讀模式：發信站 → 文章網址 → 推文 | 樓層 1、2、3 |
| 好讀模式：文章網址後有「※ 編輯」列和空白列 | 樓層 1、2、3、4 |
| DOM 引擎：文章頁 → 選單（模擬 preact 重用列元素）→ 文章頁 | 1、2、3 → 0 個、沒有殘留 class → 1、2、3 |

### 已知限制

- 如果關掉「強制使用 DOM 繪製引擎」，終端畫面上的黑名單、樓層和反白後拖曳搜尋都做不到（canvas 上沒有可以改的 DOM）。好讀模式不受影響
- `ip-api.com` 免費版每分鐘最多 15 次批次查詢，每次最多 100 個 IP

### 授權

MIT，沿用原腳本。原作者 avan；國旗功能原始碼來自 osk2/ptt-comment-flag。

---

> 以下為上游 alan23273850 的原始說明（未修改），適用於 `PttChrome Enhanced Add-on.user.js`。

# PttChrome and <span>term.ptt.cc</span> Enhanced Add-on
> 將 [PttChrome Long Change](https://greasyfork.org/zh-TW/scripts/370274-pttchrome-long-change) 融入 [PttChrome+term.ptt.cc Add-on](https://greasyfork.org/zh-TW/scripts/372391-pttchrome-term-ptt-cc-add-on) 之中，以實作出有效率地計算推、噓、箭頭、總樓數之 PC 版腳本，它同時擁有兩支腳本的功能，而且可在 [PttChrome](https://iamchucky.github.io/PttChrome/) 或 [term.ptt.cc](https://term.ptt.cc) 執行。

![](https://img.shields.io/github/languages/top/alan23273850/PttChrome-and-term.ptt.cc-Enhanced-Add-on.svg) ![](https://img.shields.io/badge/browsers-chrome%20|%20firefox-lightgrey.svg) ![](https://img.shields.io/github/license/alan23273850/PttChrome-and-term.ptt.cc-Enhanced-Add-on.svg)

* 類別：Side Project
* 時程：2019 年 1 月 ~ 2019 年 3 月，後續持續維護
* 動機與背景：<br>某些瀏覽 PTT 的知名手機應用程式如 [PiTT](https://www.facebook.com/Kimieno.Pitt/) 有支援計算推文樓數的功能 (包含推、噓、箭頭)，除了單純的統計目的之外，在發錢文底下搶先推文在特定樓層以賺取 P 幣更是實用；在此腳本完工的大約半年前就有大大 [Lalong](https://greasyfork.org/zh-TW/users/154761-lalong) 在 [Greasy Fork](https://greasyfork.org/zh-TW) 釋出能計算推、噓、箭頭、總樓數的[想法 (PttChrome Long Change)](https://greasyfork.org/zh-TW/scripts/370274-pttchrome-long-change)，其功能新穎、實用；而該想法發布之後的兩個月亦有另一位大大 [avan](https://greasyfork.org/zh-TW/users/214281-avan) 也在同個網站釋出一支僅計算總樓數但有許多額外功能的 [PttChrome+term.ptt.cc Add-on](https://greasyfork.org/zh-TW/scripts/372391-pttchrome-term-ptt-cc-add-on)；既然兩支腳本都各有自己的特色，那麼我們何不將它們集大成呢？於是我決定將前者的功能融入後者的程式碼中，形成現在的成品 [PttChrome and term.ptt.cc Enhanced Add-on](https://greasyfork.org/zh-TW/scripts/377781-pttchrome-and-term-ptt-cc-enhanced-add-on)。

---
## 腳本安裝
1. 在瀏覽器上安裝 [Tampermonkey](https://tampermonkey.net/) 或 [Violentmonkey](https://violentmonkey.github.io/get-it/) 等適用的腳本管理器。
2. 到 [PttChrome and term.ptt.cc Enhanced Add-on](https://greasyfork.org/zh-TW/scripts/377781-pttchrome-and-term-ptt-cc-enhanced-add-on) 點擊「安裝腳本」，等待腳本安裝至管理器中。
3. 在**新分頁**開啟 [PttChrome](https://iamchucky.github.io/PttChrome/) 或 [term.ptt.cc](https://term.ptt.cc) 即可開始使用，不過**在啟動功能之前務必記得勾選以下設定** (**HEN 重要**)...

---
## PttChrome／<span>term.ptt.cc</span> 使用前的設定 [ HEN 重要！！！]
1. **「文章好讀模式」必須啟用**
    * 啟用後推文樓層計算才會正確<br><kbd><img src="https://i.imgur.com/OBYX32R.png" style="border:1px solid black; display:block; margin-left:auto; margin-right:auto;"></kbd><br>
    * 無論您是使用 Firefox，或是使用從 Chromium 衍生之瀏覽器如 Cent、Kinza 等，請務必再次確認是否已開啟好讀模式，似乎很容易發生 PttChrome 或 <span>term.ptt.cc</span> 之中僅一者有開、而另外一者忘記開啟之情況，讓使用者誤以為腳本失效，這點必須留意。
    <br>
2. **「啟用使用者黑名單功能」必須啟用** (僅 PttChrome 需設定)
    * 啟用後腳本才能偵測到全部留言<br><kbd><img src="https://i.imgur.com/8vSRlqG.png" style="border:1px solid black; display:block; margin-left:auto; margin-right:auto;"></kbd>

---
## 腳本 PttChrome Long Change 之功能展示
1. 計算 **推 / 噓 / 箭頭 / 總** 樓數<br><p style="text-align:center">![](https://i.imgur.com/mx2R1I6.png)</p>
4. 原 PO 的 ID 高亮<br><p style="text-align:center">![](https://i.imgur.com/ic3ZEbw.png)</p>
5. 推文背景高亮<br><p style="text-align:center">![](https://i.imgur.com/FfhXlwq.png)</p>
6. 搜尋推文者文章<br><p style="text-align:center">![](https://i.imgur.com/CcuTXzK.png)</p>

---
## 衍生功能說明
1. 滑鼠瀏覽友善模式：限縮推文高亮的點擊範圍至使用者 id，避免與滑鼠瀏覽的運用空間衝突太多，此時必須點擊 id 至少 0.15 秒才會出現搜尋選單，否則僅一般推文高亮。本功能須至畫面右上角的 Settings 選單內勾選。
2. 搜尋作者文章<br><p style="text-align:center">![](https://i.imgur.com/zvHtNdh.png)</p>

---
## 前人種樹
1. [PttChrome Long Change](https://greasyfork.org/zh-TW/scripts/370274-pttchrome-long-change) (功能發想來源)
2. [PttChrome+term.ptt.cc Add-on](https://greasyfork.org/zh-TW/scripts/372391-pttchrome-term-ptt-cc-add-on) (程式碼基底來源)

ps. 兩腳本作者皆已知會且同意本專案之進行！

---
## 其他事項
* 理論上原腳本功能均須正常運作，若有出現 bug 那麼使用原腳本時也應該有相同 bug，如有例外請到 [GitHub Repo](https://github.com/alan23273850/PttChrome-and-term.ptt.cc-Enhanced-Add-on) 開 issue。
* 或者鄉民們也可以 fork 出新專案繼續開發其他功能、修復 bug。
