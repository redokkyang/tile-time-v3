# CLAUDE.md｜Tile Time v3 拾磚鐘錶行

## 專案
- 前端職訓課期中作業「網頁時鐘」，12/31 繳交。作者：珈馨（GitHub redokkyang），全程用繁體中文
- 主題：台灣花磚 × 復古時鐘。v3：老街上的紅磚街屋鐘錶行「拾磚鐘錶行」，屋外可環繞，店內滿牆掛鐘＋花磚鐘＋DIY 大擺鐘。細節見 HANDOFF.md
- 協作方式：每次對話四個角色（🗂 企劃統整、💻 程式開發、🎨 美術設計、🧭 使用者體驗）各自記錄與建議

## 程式架構（單一 index.html）
1. 太陽：`sun(ms)`、`sunAt(m)`、`EV`（日出日落）、`skyAt(alt)`（天色對照表）、`statusFor()`
2. 花磚：`PALS`、`drawTile()`、`TILE`（512px，DIY 畫在這裡）、`TILE_OLD`（加磚縫髒污的副本，給牆和地用）
3. 材質：`granite()`、`concreteWall()`、`ground()`、`paintWood()`、`grille()`、`patternGlass()`；精修材質 `woodGrain()`、`plaster()`、`paving()`、`asphalt()`、`boards()`、`leafCard()`；店面 `shopC()`、窗戶 `winM()`
4. 場景：巷子與對面公寓 → 左右鄰居（`LX`／`RX` 往外退）→ 兩側小院子 → 老屋（`HX`、`FZ`、`F1`、`F2`）→ 屋頂 `hipRoof()` → 前院、機車、電線桿 → 屋內 → 擺鐘 `CLK`
5. `updateEnv(m)`：依時間更新天空、霧、太陽光、半球光、星星、夜燈（`nightMats`）
6. 時間列：`S.minute`、`S.live`、`S.playing`、`S.speed`；可收合（`setFold()`，存 `tilehouse.dock`）
7. 鏡頭：`outPos()`／`outLook()`（巷子）、`IN_POS`、`nearPos()`、`diyPose()`；`run()` 做動畫，`enter()`／`exit()` 走 `CatmullRomCurve3`
8. DIY：`syms()` 對稱、`seg()` 畫線、`snap()` 復原、`save()` 存 localStorage；改了花磚就設 `tileDirty=true`

## 座標
- 單位公尺；房子正面朝 +z（設定為南方）；巷子在 z 0～9.6；對面公寓 `OPP=9.6`
- 老屋 x −3.5～3.5；一樓正面 z −1.8；二樓地板 3.4、屋簷 6.6
- 屋內後牆 z −7.77；圓拱門隔牆 z −4.35；擺鐘 x 1.1、y 2.25

## 介面設計（2026-12-16 調整）
- 顏色、字級都用 `:root` 變數：`--door` 主要按鈕、`--gold` 只用在圖示和刻度（文字改用 `--gold-ink`）、`--cobalt` 藍色時刻、`--rouge` 危險操作、`--paper` 畫板
- 字級只用 `--fs-xs/sm/md/lg/xl/2xl`（12／14／16／20／24／36）；可點的東西至少 `--tap`（44px）
- 寬度 ≥900px 時場景按鈕在右下角直排；較窄時維持在時間列上方
- v2 原檔備份：`backup/index-v2-ca1188d.html`；存檔 key `tileshop.*`（讀不到時沿用 `tilehouse.*`）

## 注意
- 用 r128 是因為 cdnjs 新版沒有 UMD 檔；要換新版需改成 ES module（importmap）
- Claude 的 Artifact 會擋外部連線（cdnjs 例外）
- 尚未在 Safari／iPhone 實測；陰影貼圖 2048，手機若卡可降到 1024
- 兩個面不要放在同一個平面上（會閃條紋，z-fighting）；緊貼的東西至少錯開 0.5～2 公分
- 房子外殼和拱門隔牆的材質要包 `shell()`（`shadowSide=DoubleSide`），屋內牆角才不會漏出太陽光；不要對太陽光加 `normalBias`，雙面材質（衣服、葉子）會出現條紋
- `exit()` 的視線是用方向角內插（不是內插注視點），鏡頭經過注視點旁邊才不會瞬間甩頭

## 場景與流暢度（2026-12-23）
- `FX`：HDR 後製（泛光、ACES 調色、暗角、顆粒）；不支援 WebGL2 時自動改用直接繪製
- `boxGeo()`：方塊倒角＋木紋順著長邊；`shade()`／`floorShade()`：接觸陰影；`pool()`：天黑後地上的燈光
- `bakeStatic()`：開場時把不會動的物件合併。**新增會動的東西，要用 `breeze`、`extTick`、`wallTick` 或 `pendulums` 帶動**，不然會被當成靜態合併掉
- `warmUp()`：載入時先把店內外各畫一次，進店才不會頓；`QUAL`：太慢時自動降解析度
- 陰影 `autoUpdate=false`，由主迴圈決定何時更新（`needsUpdate`）
- `faceM.onBeforeCompile`：反推調色曲線，錶面顏色才會和 DIY 畫板一致
