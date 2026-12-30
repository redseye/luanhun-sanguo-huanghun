# 亂魂傳奇-三國-黃魂篇

**0.1 Beta**｜Windows 單機遊戲｜繁體中文

改編自小說《亂魂傳奇・三國篇》的 2D 劇情戰棋 RPG。

從峴山草叢裡的無名孩子，到史書上的老將黃忠，中間隔著近三十年沒有人寫下來的事。史書記載的結果不會變，能變的是史書看不見的那一面：誰活下來、誰認出了你、你留下什麼。

![標題畫面](docs/images/title.png)

## 下載

到 [Releases](https://github.com/redseye/luanhun-sanguo-huanghun/releases) 下載 `LuanHun-HuangHun-v0.1-beta-win64.zip`，解壓縮後雙擊 `亂魂傳奇-三國-黃魂篇.exe`。

這裡放的是遊戲的發行檔和美術圖，不含原始碼。

需要 64 位元的 Windows 10 或 11，不必另外安裝任何東西。程式沒有數位簽章，Windows 若跳出「Windows 已保護您的電腦」，按「其他資訊」，再按「仍要執行」。

## 內容

- 十章劇情，59 場戰鬥，每一章都有一場章節 BOSS 戰。
- 格子戰棋，以潛行和看破為主：敵人的視野、下一步和聲響都看得見，硬拚多半贏不了。
- 有分支、支線，以及八個走岔了的假設結局。選擇會在後面的章節得到回應。
- 劇情直接在戰棋地圖上演出，對話有人物立繪，棋子也用立繪的半身像。
- 每一場戰鬥、每一章的開場都有自己的配樂；章節標題有動畫，場景之間以墨染轉場。
- 新手教學邊玩邊教：每一樣功能第一次出現時，當場教一次，教過就不再打擾。
- 自動存檔，另有三格手動存檔。讀過的記錄收在「見聞錄」，隨時可以重讀。

| | |
|---|---|
| ![對話](docs/images/dialogue.png) | ![戰鬥](docs/images/battle.png) |

| 章 | 標題 |
|---|---|
| 一 | 孤雛與江東之虎 |
| 二 | 無面之刃・丹徒獵虎 |
| 三 | 夏口驚濤・斬浪狙將 |
| 四 | 北風折鬼才・殘燈論天下 |
| 五 | 江夏斷枷・長阪銀光與赤壁火 |
| 六 | 白髮假面・入仕明主 |
| 七 | 入川鋒芒・先登陷陣 |
| 八 | 漢中暗湧・鷹視狼顧 |
| 九 | 定軍山・斬淵破陣 |
| 十 | 建安二十五・孤光墜洛陽 |

## 美術圖

遊戲的立繪、背景和標題畫都在 [`art`](art)，`png` 是成品。背景的 `src` 是同一張圖的 SVG 向量檔；立繪和標題畫的 `src` 是先前的 SVG 動漫版，遊戲裡用的是重新繪製的厚塗版。立繪裡有後面章節才登場的人物，怕被劇透的話先玩再看。

| | | | |
|---|---|---|---|
| ![少年黃忠](art/portraits/png/huangzhong_boy_preview.png) | ![孫堅](art/portraits/png/sunjian_preview.png) | ![周瑜](art/portraits/png/zhouyu_preview.png) | ![趙雲](art/portraits/png/zhaoyun_preview.png) |

| 資料夾 | 內容 |
|---|---|
| [`art/portraits`](art/portraits) | 96 張人物立繪，檔名有 `_preview` 的是加了底色的同一張；`huangzhong_mask` 和 `huangzhong_young` 是另外兩張沒有用在遊戲裡的舊稿 |
| [`art/backgrounds`](art/backgrounds) | 58 張場景背景 |
| [`art/title`](art/title) | 標題畫 |

圖畫保留所有權利，未經同意請勿轉載或另作他用。

## 操作

| 按鍵 | 作用 |
|---|---|
| 滑鼠左鍵 | 選人、走路、看下一句；點敵人，旁邊列出能用的招和結果，再點一次或點那一招就出手 |
| 滑鼠右鍵 | 收回剛走的一步，或取消選好的招式 |
| Enter、空白鍵 | 看下一句 |
| 1 到 9 | 戰鬥裡用第幾招；故事裡選第幾個選項 |
| E | 結束回合；還有人能行動的時候，要按兩次 |
| Tab | 換下一個自己人 |
| V | 開關敵方視野 |
| I | 開關敵人的行動意圖 |
| F1 | 說明 |
| Esc | 選單、存檔 |

教學卡看完按「知道了」，或按空白鍵。不想看可以按「關掉教學」；「設定」裡能再打開，也能「從頭再教」。教過的內容都收在 F1 的說明裡。

存檔在 `%APPDATA%\Godot\app_userdata\亂魂傳奇・三國篇`。戰鬥打到一半存不下來，離開以後要從那一場的開頭打起。

## 這是測試版

- 有音樂，還沒有音效。音量在「設定」裡調。
- 十章都能從頭走到尾，但主要靠自動程式測試，難度還沒有經過許多人試玩。
- 遇到問題請開 [Issue](https://github.com/redseye/luanhun-sanguo-huanghun/issues)，寫下是第幾章、哪一場，最好附上畫面。

## 授權

故事、劇本、文字、圖畫與程式的版權屬於原作者，保留所有權利。

使用的第三方作品，授權條款都在壓縮檔的 `licenses` 資料夾：

- [Godot Engine](https://godotengine.org/)（MIT）
- [.NET](https://dotnet.microsoft.com/)（MIT）
- [ink](https://github.com/inkle/ink)（MIT）
- [霞鶩文楷 TC](https://github.com/lxgw/LxgwWenkaiTC)、[思源宋體](https://github.com/notofonts/noto-cjk)（SIL OFL 1.1）

圖畫與配樂使用的 AI 模型與工具：

- 人物立繪、標題畫面與章節背景由 AI 繪圖模型依本作的線稿上色繪成：[MeinaMix](https://civitai.com/models/7240) by Meina（CreativeML OpenRAIL-M）、ControlNet lineart anime 與 openpose（OpenRAIL）、IP-Adapter（Apache-2.0）、Hyper-SD、Real-ESRGAN（BSD-3）、anime-seg（Apache-2.0）
- 戰棋的景物用同一個繪圖模型繪成，以 BiRefNet lite by ZhengPeng7（MIT）去背
- 配樂由 AI 音樂模型 [ACE-Step 1.5](https://github.com/ace-step/ACE-Step-1.5)（MIT）依本作寫的曲目說明譜成，沒有使用現成錄音
