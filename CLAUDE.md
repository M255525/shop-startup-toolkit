# shop-startup-toolkit — 開店創業工具包

配合創業顧問課程 YouTube EP.07～EP.12 的六合一開店工具（2026-12-09 建立）：① 前置清單（EP.09）② 選址評估（EP.08）③ 經營評估試算（EP.11）④ 菜單收支平衡（EP.10）⑤ 月度健檢（EP.12）⑥ OGSM（EP.07）。

- 純靜態單檔：`index.html`（CSS＋JS 都在裡面）＋`manual.html`＋PWA（`manifest.json`、`service-worker.js`、`icons/`）。
- 分頁用 hash：`#prep #site #rent #menu #check #ogsm`。
- localStorage：工具資料 `startup-store-toolkit-v1`；標準配備前綴 `sst.`（`warnSeen`、`fsize`、`fold`、`marquee`）。
- 範例 `CASES`：brunch／cafe／noodle／bento（虛構）＋blank；每案例②排第一的店面＝③試算的店面，④固定成本＝③成本。
- 門檻為自訂一般經驗值（租金 ≤10/15%、食材 ≤35/40%、人事 ≤30/35%、主要成本 ≤60/65%、淨利 ≥10/0%）。
- visitor-badge `m255525.shopstartuptoolkit`（手冊 `.manual`）。改版後把 `service-worker.js` 的 `CACHE_NAME` 尾數 +1 再 push。

## 標準配備
跑馬燈（工作區公告 GAS，滑鼠移入暫停，不可關）、⚙ 常用設定（收合式：資料／顯示／關於本工具）、首訪警語＋頁面入口、`manual.html#creator` 完整版創作者區塊、PWA＋加入主畫面、訪客計數器。
