# Corne Wireless 5-Column View ZMK Config

這是給 **Corne Wireless、Nice!Nano v2** 使用的 ZMK 設定。鍵盤採用 5 列實體配置（`foostan_corne_5col_layout`），同時支援 **Windows** 與 **macOS**，各有一組獨立的主層、導航層、符號層與功能層，另有共用的滑鼠控制、藍牙管理層，以及 tmux 快捷鍵與多個啟動程式的巨集。

![Corne 鍵位圖](assets/corne.svg)

## 鍵位層

共 10 個層，Windows 與 macOS 各一組：

| 層 | 用途 |
| --- | --- |
| `Win_Base` | Windows 的 QWERTY 預設層；拇指鍵配置 Alt/Esc、Symbols、Shift/Space、Ctrl/Enter、Nav/Backspace、Tab。 |
| `Win_Nav` | 數字列、游標與頁面導航（Home/End/PgUp/PgDn）、音量與媒體控制，以及 Windows 快捷鍵（截圖、輸入法切換、視窗最大化/最小化、Windows Terminal、Zen 瀏覽器）。 |
| `Win_Sym` | 常用符號、括號、引號、`\|`、`\`、`Del`，以及 tmux 快捷鍵。 |
| `Win_Func` | F1–F12、PowerToys Run、視窗移動、虛擬桌面、Windows Terminal (PowerShell)、設定等系統快捷鍵；同時啟用 `Win_Nav` 與 `Win_Sym` 時由 conditional layer 自動啟用。 |
| `Mac_Base` | macOS 的 QWERTY 預設層；配置與 `Win_Base` 相同，但左拇指改為 Cmd/Esc。 |
| `Mac_Nav` | 數字列、游標與頁面導航、音量與媒體控制，以及 macOS 快捷鍵（截圖、輸入法切換、全螢幕、視窗置中與填滿、Ghostty 啟動）。 |
| `Mac_Sym` | 與 `Win_Sym` 相同的符號與 tmux 快捷鍵。 |
| `Mac_Func` | F1–F12、Spotlight、視窗移動、結束 App、切換桌面空間；同時啟用 `Mac_Nav` 與 `Mac_Sym` 時由 conditional layer 自動啟用。 |
| `Mouse` | 指標移動、滾輪與滑鼠左/右/中鍵。 |
| `System` | ZMK Studio 解鎖、藍牙清除/選槽（0–4）、重設與進入 bootloader。 |

層的名稱以 `#define` 定義在 keymap 開頭，方便在 `&to`、`&mo` 與 combos 中引用。

### 層切換方式

- `Win_Base` 與 `Mac_Base` 是兩個基礎層，彼此獨立，由 `Mouse` 或 `System` 層切換。
- `Sym`：按住左拇指中間的 `&mo Win_Sym` / `&mo Mac_Sym`。
- `Nav`：按住右拇指的 `&lh Win_Nav BSPC` / `&lh Mac_Nav BSPC`（點按為 Backspace，按住為 `Nav`）。
- `Func`：同時按住 `Sym` 與 `Nav` 的拇指鍵（tri-layer）。
- `Mouse` / `System`：在 `Win_Func` 或 `Mac_Func` 層使用 `&to Mouse`（`B` 位置）、`&to System`（`N` 位置）進入。
- 從 `Mouse` 或 `System` 返回：左手拇指第 2 鍵 `&to Mac_Base`，第 3 鍵 `&to Win_Base`。

詳細位置與綁定請看 `config/corne.keymap`，鍵位圖則列出各層配置。

### 拇指鍵 hold-tap

| 行為 | 綁定 | 點按 / 按住 | 設定 |
| --- | --- | --- | --- |
| `tm`（thumb_mods） | `&tm LALT ESC`、`&tm LCMD ESC`、`&tm LSHFT SPACE` | 點按 Esc / Space，按住 Alt（Mac 為 Cmd）/ Shift | `tap-preferred`，150 ms，`quick-tap-ms` 150，`require-prior-idle-ms` 100 |
| `em`（enter_mod） | `&em LCTRL RET` | 點按 Enter，按住 Ctrl | `balanced`，200 ms，`quick-tap-ms` 250 |
| `lh`（layer_hold） | `&lh Win_Nav BSPC`、`&lh Mac_Nav BSPC` | 點按 Backspace，按住進入 `Nav` | `tap-preferred`，150 ms，`quick-tap-ms` 180 |

## 巨集與組合鍵

keymap 定義了以下巨集：

- **啟動程式（Windows）**：
  - `zen`：透過 `Win + Alt + Space`（PowerToys Run）輸入 `zen` 啟動 Zen 瀏覽器
  - `twin`：`Ctrl + Win + T` 後輸入 `D` + `Enter`，啟動 Windows Terminal (Debian)
  - `twinp`：`Ctrl + Win + T` 後輸入 `P` + `Enter`，啟動 Windows Terminal（PowerShell）
  - `ptr`：`Win + Alt + Space`，開啟 PowerToys 命令選擇區
- **啟動程式（macOS）**：
  - `gh`：`Cmd + Space`（Spotlight）後輸入 `ghostty` + `Enter`，啟動 Ghostty
- **tmux**：`tmx` 先送出 prefix `Ctrl + A`，再送出參數按鍵（`W` 視窗列表、`|` 切欄、`-` 切列、`C` 建立新視窗）。
- **視窗管理**：`Alt + J` / `Alt + K` 移動視窗；Windows 以 `Alt + F4` 關閉視窗，macOS 以 `Cmd + Q` 結束 App。
- **虛擬桌面（Windows）**：`Win + Ctrl + D` 新增、`Win + Ctrl + F4` 關閉、`Win + Ctrl + ←/→` 切換。
- **桌面空間（macOS）**：`Ctrl + ←/→` 切換桌面空間與全螢幕 App。

部分巨集依賴主機端快捷鍵和應用程式設定（例如 PowerToys Run 的啟動快捷鍵、Windows Terminal 的快捷鍵與設定檔順序、macOS 的 Spotlight 快捷鍵）。

### Combos

| Combo | 位置 | 輸出 | 生效層 | 判定時間 | 前置閒置 |
| --- | --- | --- | --- | --- | --- |
| `combo_esc` | `Q` + `W`（位置 0、1） | `Esc` | `Win_Base`、`Mac_Base` | 50 ms | 150 ms |
| `combo_control` | `Z` + `X`（位置 20、21） | `Ctrl` | `Win_Base`、`Mac_Base` | 80 ms | 150 ms |
| `combo_windows` | 左拇指第 1、2 鍵（位置 30、31） | `Win` | `Win_Base` | 80 ms | 150 ms |
| `combo_options` | 左拇指第 1、2 鍵（位置 30、31） | `Option` | `Mac_Base` | 80 ms | 150 ms |

所有組合鍵都只在 Base 層生效，不會在 `Sym` 等其他層誤觸發。

## macOS 視窗快捷鍵設定

`Mac_Nav` 的視窗快捷鍵如下：

| 按鍵 | 功能 |
| --- | --- |
| `Ctrl + Cmd + F` | 進入 / 離開全螢幕（macOS 內建） |
| `Ctrl + Opt + F` | 填滿（視窗選單的「填滿」 / `Fill`） |
| `Ctrl + Opt + C` | 置中（視窗選單的「中央」 / `Center`） |

ZMK 無法送出 `Globe` 修飾鍵，因此無法直接使用系統預設的 `Ctrl + Globe + F`、`Ctrl + Globe + C`。改為在 macOS 以 App 快速鍵把 `Ctrl + Opt + F` 與 `Ctrl + Opt + C` 指定給對應的視窗選單項目。

到「系統設定 → 鍵盤 → 鍵盤快速鍵 → App 快速鍵」，新增以下項目，應用程式選「所有應用程式」：

| 選單標題 | 快速鍵 |
| --- | --- |
| `填滿` | `⌃⌥F` |
| `Fill` | `⌃⌥F` |
| `中央` | `⌃⌥C` |
| `Center` | `⌃⌥C` |

注意事項：

- 選單標題必須與「視窗」選單上的文字完全一致。中文介面的 App 用 `填滿` / `中央`，英文介面的 App（例如 Ghostty）用 `Fill` / `Center`，所以兩種都要設定。
- 設定完成後，需完全結束 App（`Cmd + Q`）再重開才會生效。
- 不使用 `Ctrl + Opt + Return`：Ghostty 會把含 `Ctrl + Return` 的組合直接當成終端機輸入，選單快速鍵不會被觸發。
- 若同時安裝 Rectangle 等視窗管理工具，需避免與它們的快速鍵衝突。

## 硬體與韌體建置

`build.yaml` 定義兩個 Nice!Nano v2 建置目標（board 為 `nice_nano//zmk`）：

- `corne-left`：`corne_left` + `nice_view_adapter` + `nice_view`，並啟用 ZMK Studio（`studio-rpc-usb-uart` snippet 與 `-DCONFIG_ZMK_STUDIO=y`）
- `corne-right`：`corne_right` + `nice_view_adapter` + `nice_view`

兩個目標都包含 nice!view。ZMK Studio 僅在左半部的建置啟用；`System` 層提供 `&studio_unlock` 用來解鎖，`corne.conf` 中的 Studio 設定則預設為註解。

此 repo 提供給 ZMK 建置流程使用的 `build.yaml`，但 repo 本身未包含 GitHub Actions workflow。若已接上能讀取此建置矩陣的 CI，請在該 CI workflow run 下載 `corne-left`、`corne-right` artifacts；否則可依下方方式本機建置。

### 本機建置

需要安裝 ZMK 所需的 west、Zephyr/SDK 工具鏈。manifest 位於 `config/west.yml`，目前追蹤 ZMK `main` 分支（透過 `import: app/west.yml` 匯入 ZMK 的相依專案）。

在 repo 根目錄初始化並更新 west workspace：

```sh
west init -l config
west update
```

建置左半部（含 ZMK Studio）：

```sh
west build -s zmk/app -d build/left -b nice_nano//zmk -S studio-rpc-usb-uart -- \
  -DSHIELD="corne_left nice_view_adapter nice_view" \
  -DZMK_CONFIG="$PWD/config" \
  -DCONFIG_ZMK_STUDIO=y
```

建置右半部：

```sh
west build -s zmk/app -d build/right -b nice_nano//zmk -- \
  -DSHIELD="corne_right nice_view_adapter nice_view" \
  -DZMK_CONFIG="$PWD/config"
```

建置產物的位置依 west/Zephyr 版本與建置設定而異；請從各 build 目錄中取出對應的 `.uf2`，並燒錄至相應半部。

## 設定檔

- `config/corne.keymap`：實體配置選擇、10 個層、巨集、combos、hold-tap 行為及 conditional layers。
- `config/corne.conf`：藍牙連線參數、睡眠、按鍵 debounce、鍵盤名稱與 pointing 支援（詳見下表）。
- `config/west.yml`：west manifest，追蹤 ZMK `main`。
- `build.yaml`：左右半部及 nice!view 的建置矩陣。
- `main.py`：呼叫 `keymap` CLI 解析 keymap 並繪製 SVG。
- `assets/corne.svg`：產生的鍵位圖。

### `corne.conf` 重點

| 項目 | 設定 |
| --- | --- |
| 藍牙連線間隔 | `CONFIG_BT_PERIPHERAL_PREF_MIN_INT=12`、`CONFIG_BT_PERIPHERAL_PREF_MAX_INT=24`（平衡延遲與功耗） |
| 背景掃描 | `CONFIG_BT_BACKGROUND_SCAN_INTERVAL=512`、`CONFIG_BT_BACKGROUND_SCAN_WINDOW=36`（降低耗電） |
| 睡眠 | 啟用 `CONFIG_ZMK_SLEEP`，閒置 900000 ms（15 分鐘）後進入睡眠 |
| Debounce | 按下 3 ms、放開 5 ms |
| 鍵盤名稱 | `Corne-5` |
| Pointing | 啟用 `CONFIG_ZMK_POINTING`（供 `Mouse` 層使用） |
| 預設關閉（註解） | 高功率發射（`CONFIG_BT_CTLR_TX_PWR_PLUS_8`）、USB logging、`CONFIG_ZMK_STUDIO` 等開發選項，需要時再開啟 |

## 更新鍵位圖

安裝提供 `keymap` CLI 的 `keymap-drawer` 後，在 repo 根目錄執行：

```sh
python main.py
```

腳本會解析 `config/corne.keymap` 並更新鍵位圖 SVG，中間 YAML 檔案會在成功後刪除。

## 授權

本專案採用 MIT License，詳見 [LICENSE.md](LICENSE.md)。
