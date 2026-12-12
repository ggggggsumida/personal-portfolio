# 詹宥熙（zhan）的個人簡歷網站

你好，我是詹宥熙，目前就讀輔仁大學醫資系一年級。
喜歡聽音樂、打球、打遊戲。這是我用 HTML 和 CSS 完成的個人簡歷單頁網站，
並透過 Git / GitHub 練習版本控制、分支、Pull Request 與 GitHub Pages 部署。

- 網站網址（GitHub Pages）：https://ggggggsumida.github.io/personal-portfolio/
- GitHub Repo：https://github.com/ggggggsumida/personal-portfolio

## 網站內容

- 個人資訊：姓名、照片與聯絡方式（Email）
- 關於我：興趣亮點（音樂、運動、遊戲）
- 技能：吉他（專精）、排球（略懂）、特戰英豪（大師），以標籤雲呈現
- 經歷時間軸：國中音樂比賽得獎、高中大隊接力前三名、大一的交通安全經驗
- 作品展示：樂高大賽、皮卡丘手作、程式設計作業
- 響應式設計：手機寬度 600px 以下改為單欄排版，錨點平滑捲動，卡片有 hover 效果

## 使用技術

- HTML5（語意化標籤、錨點導覽、viewport 設定）
- CSS3（Grid / Flexbox 排版、transition 動畫、media query 響應式設計）
- Git / GitHub（commit、branch、Pull Request、git revert、GitHub Pages）

## 本機預覽

直接用瀏覽器開啟 `index.html` 即可，或使用 VS Code 的 Live Server 擴充功能。

## Git 工作流程紀錄

- `main` 上有多個有意義的 commit，記錄網站從架構、內容到樣式的演進。
- 功能分支 `feature/interests-section` 新增「關於我」的興趣亮點，透過 Pull Request 合併回 `main`：https://github.com/ggggggsumida/personal-portfolio/pull/1
- Skills 區塊做了 A/B 兩種版本，分別開 Pull Request 比較後只合併一版（見下方說明）。

## A/B 測試：Skills 呈現方式

針對同一個 Skills 區塊，我做了兩個版本：

- A 版 `feature/skills-bars`：進度條版，用百分比呈現熟練度（吉他 90%、排球 45%、特戰英豪 95%）。PR：https://github.com/ggggggsumida/personal-portfolio/pull/2
- B 版 `feature/skills-tags`：標籤雲版，用標籤大小和文字呈現技能與程度（專精 / 略懂 / 大師）。PR：https://github.com/ggggggsumida/personal-portfolio/pull/3

**採用：B 版標籤雲。** 原因是我的技能程度本來就是「專精、略懂、大師」這種定性描述，
換算成百分比會有假精確的問題，看起來好像量測過一樣，其實沒有。
標籤雲直接呈現程度文字比較誠實，排版上也比較活潑，在手機上閱讀更輕鬆。

**未採用：A 版進度條。** 進度條本身沒有不好，視覺上也很清楚，
但百分比數字容易讓人誤以為是精確評量結果，和我實際想表達的程度不完全相符，
所以這次不採用，該 Pull Request 已關閉且未合併，保留分支與 PR 作為比較紀錄。

## 版本回復說明（git revert）

我在這次作業中使用 git revert 回復某個 commit，原因是高飽和配色降低閱讀舒適度、不符合想要的舒服風格，因此回復柔和配色。

具體來說，我先嘗試了一個高飽和的配色版本（commit：`style: try a high-saturation color theme`），實際看過之後覺得顏色太刺眼、文字不好讀，和我想要的「舒服」風格不合，所以用 `git revert` 建立一個新的 commit 來撤銷那次變更，而不是用 `git reset` 刪除歷史。這樣可以保留完整的版本紀錄，也能讓別人看懂我為什麼改回來。
