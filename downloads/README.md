**繁體中文** · [简体中文](../locales/zh-Hans/downloads/README.md) · [English](../locales/en/downloads/README.md)

# 安裝與使用《先別同意我。》

如果今天只想跟著課堂試一輪，直接跳到[免安裝試用](#免安裝試用)。用手機就能開始，不用下載檔案。

《先別同意我。》是一套讓 AI 跟你討論觀點的指令。把它存成「技能」（Skill）或專案指令，以後寫報告、準備口試時，就能直接拿出來用。

第一次設定建議用電腦網頁版。選你平常用的 AI，照那一節操作就好。

| 我用的是 | 建議的方式 |
| --- | --- |
| [ChatGPT](#chatgpt) | 個人帳號用「專案」，學校有開放「技能」也可以直接上傳。 |
| [Claude](#claude) | 下載安裝包，從「外掛程式」上傳。 |
| [Gemini](#gemini) | 有「技能」就上傳 Gemini 版安裝包，看到「Gem」則貼上完整指令。 |

**要下載安裝包的同學**　請用下方各平台提供的 ZIP 連結。如果進入 GitHub 的檔案頁面，按右上角的[下載箭頭](https://docs.github.com/en/repositories/working-with-files/using-files/downloading-files-from-github#downloading-a-single-file)。首頁的「Code → Download ZIP」會下載整個專案，無法直接匯入。

## ChatGPT

### 個人帳號用「專案」

免費帳號也可以使用 [ChatGPT 專案](https://help.openai.com/zh-hant/articles/10169521-projects-in-chatgpt)。這個做法不用下載 ZIP，討論規則只在你建立的專案裡生效。

1. 登入 [ChatGPT](https://chatgpt.com/)，把滑鼠移到左側的「專案」，按旁邊的「＋」。
2. 將專案命名為「先別同意我」，按「建立專案」。
3. 開啟[完整指令](instructions.md)，複製文字框裡的全部內容。裡面已經包含討論規則和兩份審查指引。
4. 回到剛建立的專案，按右上角「⋯ → 專案設定」，將剛才複製的內容貼到「指令」欄位並儲存。
5. 在這個專案裡開新對話，輸入你的觀點和理由。下次想換題目，回到同一個專案開另一段對話就好。

### 如果帳號有「技能」

部分 Business、Enterprise、Healthcare 和 Edu 工作區會開放 [ChatGPT 技能](https://help.openai.com/zh-hant/articles/20001066-skills-in-chatgpt)。如果看得到上傳選項，可以改用這個方式，兩種做法擇一即可。

1. 下載 [dont-agree-yet.zip](dont-agree-yet.zip)，不用解壓縮。
2. 在 ChatGPT 左側選「外掛程式 → 技能 → 新增 → 從電腦上傳」，選取剛下載的 ZIP 檔。這裡要從[技能頁面上傳](https://community.openai.com/t/codex-created-a-skill-can-i-get-chatgpt-to-use-it/1408796/8)，不用把檔案傳到聊天視窗。
3. 等待掃描完成，確認 `dont-agree-yet` 已可使用。開新對話，先寫「請用 dont-agree-yet 和我討論」，接著寫下你的觀點和理由。

## Claude

Claude 免費帳號也能上傳[自訂技能](https://support.claude.com/zh-TW/articles/12512180)。

1. 下載 [dont-agree-yet.zip](dont-agree-yet.zip)，不用解壓縮。
2. 登入 [Claude](https://claude.ai/)，到「設定 → 功能」，確認已開啟「建立和編輯檔案」。有些介面叫做「程式碼執行和檔案建立」。
3. 點左側的[外掛程式](https://claude.ai/plugins)，選「新增 → 上傳外掛程式」，選取剛才的 ZIP 檔。
4. 在清單中找到 `dont-agree-yet`，確認開關已開啟。
5. 開新對話，寫下「請用 dont-agree-yet 和我討論」，再接上你的主張和理由。

如果左側顯示的是「自訂」，第 3 步改走「自訂 → 技能 → ＋ → 建立技能 → 上傳技能」。學校管理的帳號若沒有上傳權限，可以用下方的[免安裝試用](#免安裝試用)。

## Gemini

登入 [Gemini](https://gemini.google.com/) 後，先看側邊欄。Google 正在[分批把 Gem 轉成「技能」](https://support.google.com/gemini/answer/18560919?hl=zh-Hant)。如果你已滿 18 歲，使用個人 Google 帳號可以選「技能」。學校帳號可能仍顯示「Gem」，照畫面上的選項操作即可。

### 看到「技能」

1. 下載 [dont-agree-yet-gemini.zip](dont-agree-yet-gemini.zip)，不用解壓縮。這份安裝包已依 [Gemini 的上傳規格](https://support.google.com/gemini/answer/17094296?co=GENIE.Platform%3DDesktop&hl=zh-Hant)整理。
2. 在網頁版左側點「自訂」，再點上方的「技能」。找不到「自訂」時，先展開「更多」。
3. 點「建立 → 上傳」，選取剛才的 ZIP 檔，按「開啟」和「上傳」。
4. 確認名稱是 `dont-agree-yet`，按「建立」。
5. 開新對話，輸入 `/`，從清單選取 `dont-agree-yet`，再輸入你的觀點和理由。如果畫面提示使用新版捷徑，改輸入 `@`。

### 看到「Gem」

1. 在 Gemini 網頁版打開「Gem」，選「新增 Gem」。如果左側沒看到，從「設定 → Gem」進入。
2. 名稱填「先別同意我」。打開[完整指令](instructions.md)，複製文字框的全部內容，貼到 Gem 的「指令」欄位。
3. 按「儲存」。如果只在右邊預覽，[Gem 不會自動儲存](https://support.google.com/gemini/answer/15235603?hl=zh-Hant)。
4. 下次要[使用這個 Gem](https://support.google.com/gemini/answer/15146780?co=GENIE.Platform%3DDesktop&hl=zh-Hant)，在「我的 Gem」選「先別同意我」，直接輸入觀點和理由。

<a id="quick-prompt" name="quick-prompt"></a>

## 免安裝試用

如果只想先試一次，或找不到上面提到的選項，在 ChatGPT、Claude 或 Gemini 開一段新對話。複製下面這段簡版提示詞，把自己的觀點和理由接在最後，一起送出。

```text
請和我平等討論，一次先談一個最可能影響結論的爭點。
你可以反駁我，也可以幫我補強論證。請說明你補了什麼、為什麼這樣補。
先回應我提出的理由，再決定要不要繼續追問。若我說服了你，請明說是哪一點。若還有分歧，也請指出來。
我們用同一套標準舉證。需要查證時，請主動找資料並附上原文連結。無法查證就告訴我。
我說「收尾」時，請說明你目前的判斷和理由。證據不足可以保留判斷。
```

這段簡版提示詞適用於當前的對話。另開新對話時，請再貼一次。想讓 AI 也參考社會科學與公共議題指引，並依照七個部分整理審查報告，可以改貼[完整指令](instructions.md)。

## 第一次怎麼開始？

設定好之後，可以先用課堂上討論過的主張試一次。用免安裝版的同學，把這段話接在提示詞後面一起送出。

> 我認為社群媒體的使用會促進青年的政治參與，因為它降低了青年接觸政治資訊跟參與政治的門檻。

看完 AI 的第一個問題，先想想它有沒有聽懂你的主張。你可以直接反駁它，也可以請它解釋自己為什麼這樣問。

| 你想做什麼 | 可以這樣說 |
| --- | --- |
| 想先自己思考 | 先給我一個提示，等我回答。 |
| 想加強挑戰 | 請用口試的強度，直接指出我推論最薄弱的地方。 |
| 想確認 AI 有沒有被說服 | 我剛才的回答解決了你哪個疑問？你還保留哪些看法？ |
| 想查證 | 你剛才的說法有研究支持嗎？請附原文連結，說明研究實際測了什麼。 |
| 想結束討論 | 請整理完整的審查報告，說明你目前的判斷、理由和仍有分歧的地方。 |

如果 AI 一次列了太多問題，直接說「先談第一點，等我回答再繼續」就好。

能否上網查證取決於平台和帳號權限。重要引文請點回原文核對。訪談逐字稿和未公開資料，請先確認可以上傳，並移除能辨識個人的資訊。

[課堂對話](../examples/participation.md) · [審查報告](../examples/review.md) · [回到首頁](../README.md)
