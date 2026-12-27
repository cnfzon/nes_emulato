# nes-netplay

一個用 Rust 寫的 NES 模擬器，目標是支援「rollback 連線雙人對戰」。這是個人獨立開發的專案，
涵蓋模擬核心、多執行緒與固定步進的時序控制、桌面 GUI（egui），以及 UDP rollback 連線。

> **目前狀態：Phase 4d（rollback 連線與連線大廳已完成；模擬核心自 Phase 3.5 起凍結）。** CPU 通過 nestest（8991
> 行逐指令比對，含 `--strict`）與 SingleStepTests 回歸閘門；PPU 以 scanline 為單位渲染
> （含 loopy 捲動、精靈、8×16、sprite 0 hit、NMI）；**APU 五個聲道、frame counter、frame／DMC IRQ、
> DMC 抓取樣本暫停 CPU 都已實作**（blargg 的 `apu_test`、`blargg_apu_2005.07.30`、`apu_reset` 全數通過），
> 音訊經 cpal 輸出（lock-free 環形緩衝區 + ±0.5% 動態速率控制，目標延遲約 50 ms）。支援 mapper 0
> （NROM）、1（MMC1）、2（UxROM）、3（CNROM）。CPU 與 PPU 的時序模型（instruction-level + 分段
> catch-up）已定案，存檔開頭有 magic 與兩個版本號（格式、模擬行為）——之後任何會改變模擬結果的修改都必須
> 遞增 `CORE_BEHAVIOR_VERSION`，規則見 [`docs/architecture.md`](docs/architecture.md) §13–§17。
> **已用雙人遊戲 Spacegulls 實測：單機遊玩的畫面與聲音正常，本機開兩個視窗連線時兩端同步**。手動測試清單見
> [`docs/manual-test-phase2.md`](docs/manual-test-phase2.md)、
> [`docs/manual-test-phase3.md`](docs/manual-test-phase3.md)、
> [`docs/manual-test-phase3_5.md`](docs/manual-test-phase3_5.md)。
>
> **Phase 4a（決定性基礎設施）**：`run_frame` 改收 `FrameInput { p1, p2, reset }`（reset 是輸入的一部分）；
> 與存檔格式無關的行為指紋 `Nes::behavior_fingerprint`；ROM 識別碼 `rom_id`（整個檔案的 xxh3-128）；
> replay（開機狀態 + 每幀輸入 + 指紋檢查點）可在 GUI 錄製／播放／驗證、用 `nes-test replay verify` 驗證；
> 雙實例逐幀比對工具與 `diff-state` 供 4b／4c 的 desync 除錯使用。模擬行為**沒有改變**
> （`CORE_BEHAVIOR_VERSION` 仍是 3；只有存檔格式升到 3）。規格見 `docs/architecture.md` §18，
> 需要 GUI 確認的項目見 [`docs/manual-test-phase4a.md`](docs/manual-test-phase4a.md)。
>
> **Phase 4b（Lockstep 連線與網路模擬層）**：`nes-net` 有了 `Transport`（UDP／記憶體內／可模擬丟包延遲抖動重複的
> `SimulatedTransport`，依虛擬時鐘）、協定 v1（magic + 版本 + postcard）、握手（版本／核心／ROM 不符會被拒絕並說明原因）、
> lockstep session（input delay、冗餘傳送、Ack、每 60 幀交換行為指紋）；`nes-app` 有 **Netplay** 選單（建立房間／加入／
> 中斷），每場自動錄成 replay。正確性歸約到 4a 的 replay：連線兩端的指紋逐幀相同，且等於「雙方輸入合併後離線重播」。
> `nes-core` **完全沒有修改**（`CORE_BEHAVIOR_VERSION` 仍是 3）。規格與實測見 `docs/architecture.md` §19，需要兩台
> 電腦確認的項目見 [`docs/manual-test-phase4b.md`](docs/manual-test-phase4b.md)。
>
> **Phase 4c（Rollback 連線）**：本地輸入立即套用、對方輸入先用預測值；真實輸入到達且與預測不同時，還原快照並重跑到
> 目前幀（預測視窗 K 預設 8）。另有時間同步（領先的一方自動放慢）與 Reset 同步（任一方按下，雙方在同一幀 reset）。
> 模擬 10% 丟包、單程延遲 100 ms、抖動 ±30 ms 時，rollback 平均 59.7 FPS，lockstep 為 23.8 FPS。規格與實測見
> [`docs/architecture.md`](docs/architecture.md) §20，手動測試清單見
> [`docs/manual-test-phase4c.md`](docs/manual-test-phase4c.md)。

> **Phase 4d（連線 UI、強健性與實機測試工具）**：`Netplay → 連線大廳…`（本機區網 IP、建立房間／加入房間、最近連線、
> 握手狀態與取消、Host 等待 10 秒的防火牆提示、房間已滿的拒絕）；遊戲中 **F3** 統計疊加層（ping、rollback、預測準確率、
> stall、頻寬、音訊 underrun 與最近 10 秒折線）；協定的語意防護（幀號過遠、冗餘過多、同一幀不同輸入、握手後的
> Accept／Hello、陌生位址一律以 `ProtocolViolation` 中止或安全忽略，所有佇列有上限）；每場連線每秒一筆的統計 CSV 與結束摘要，
> `nes-test stats-summary` 整理成表；依賴 `roms/` 的測試改為 `#[ignore = "requires roms/"]`（不再「以 0 個 ROM 通過」）。
> 協定仍是 v2、`CORE_BEHAVIOR_VERSION` 仍是 3。規格見 `docs/architecture.md` §21，需要兩台電腦確認的項目與實機數據收集流程見
> [`docs/manual-test-phase4d.md`](docs/manual-test-phase4d.md)。

模擬核心的實作順序參考了 bugzmanov 的教學《Writing NES Emulator in Rust》
（<https://bugzmanov.github.io/nes_ebook/>），但沒有複製其程式碼；細節見
[`ATTRIBUTION.md`](ATTRIBUTION.md)。

## 目錄結構

```
nes-netplay/
├── crates/
│   ├── nes-core/   決定性的模擬核心（CPU/PPU/APU/Cartridge），無 I/O 依賴
│   ├── nes-net/    Netplay：協定、傳輸層（UDP／模擬網路）、lockstep session（4b）、模擬器；rollback（4c）
│   ├── nes-app/    eframe GUI 前端（UI 執行緒 + Emu 執行緒）
│   └── nes-test/   命令列測試／除錯工具（iNES header 解析、nestest/blargg）
└── docs/
    └── architecture.md   架構文件（模組對應表、執行緒模型、rollback 流程）
```

## 建置方式

需要 Rust stable（見 `rust-toolchain.toml`，edition 2024）。Linux 另需 ALSA 開發標頭
（`libasound2-dev`，cpal 的後端；見 `.github/workflows/ci.yml`）。

```bash
# 建置整個 workspace
cargo build --workspace

# 跑所有測試
cargo test --workspace

# 靜態檢查
cargo clippy --workspace --all-targets -- -D warnings
cargo fmt --all -- --check

# 啟動 GUI
cargo run -p nes-app

# 解析一份 iNES ROM 的 header
cargo run -p nes-test -- info path/to/rom.nes

# 跑 blargg test ROM（$6000 結果協定；舊版 ROM 會判讀畫面文字）
cargo run --release -p nes-test -- blargg roms/nes-test-roms/instr_test-v5/rom_singles/01-basics.nes

# 跑 N 幀後存成 PNG／印出畫面雜湊（視覺除錯、黃金畫面）
cargo run --release -p nes-test -- screenshot path/to/rom.nes out.png --frames 120
cargo run --release -p nes-test -- golden path/to/rom.nes --frames 120

# replay：檢視、驗證全部檢查點（結束碼 0 = 通過）、產生偽隨機輸入的 replay
cargo run --release -p nes-test -- replay info recording.replay
cargo run --release -p nes-test -- replay verify path/to/rom.nes recording.replay
cargo run --release -p nes-test -- replay generate path/to/rom.nes demo.replay --frames 3600 --reset-at 1800

# 逐欄位比對兩份存檔（GUI：File → Save State to File...；CLI：save-state）
cargo run --release -p nes-test -- diff-state a.state b.state

# 無視窗的網路模擬（虛擬時鐘）：兩端指紋是否逐幀相同、是否等於離線重播、stall 與頻寬（表格輸出）
cargo run --release -p nes-test -- netsim path/to/rom.nes --frames 3600 --loss 10 --delay 100 --jitter 30 --runs 20

# run_frame 效能（CPU + PPU + APU 合計；輸出開啟與關閉各量一次；也量行為指紋的耗時）
cargo run --release -p nes-core --features testing --example bench_run_frame

# 音訊診斷：不開視窗、音量 0（不出聲），在真實音訊裝置上跑 12 秒並印出緩衝區／underrun 統計
cargo run --release -p nes-app -- --audio-selftest
```

遊戲操作（`nes-app`）：

| | 玩家 1 | 玩家 2 |
|---|---|---|
| 方向 | 方向鍵 | W A S D |
| B / A | Z / X | F / G |
| Select / Start | 右 Shift / Enter | R / T |

F5 存檔、F9 讀檔（存在記憶體，不寫磁碟）。選單 **Emulation → Reset**（soft reset）；選單 **Replay**：
錄製（會先重新開機）／停止並儲存／播放（1x、2x、最快，播放時鍵盤輸入被忽略、逐幀驗證檢查點）。**錄製與播放
replay 期間停用**讀取存檔（F9）、單步指令、Trace 與載入別的 ROM（它們會破壞「從開機狀態依輸入序列執行」的
前提）。選單 **Netplay**（兩台電腦都用玩家 1 的按鍵；Host＝玩家 1、Client＝玩家 2）：連線大廳（建立房間／加入／
input delay／預測視窗／最近連線）、中斷連線、統計疊加層（F3）；**Netplay 期間同樣停用**讀檔、單步、Trace、載入 ROM、暫停與 Reset（單方面做這些會讓雙方分歧）。選單 **Audio**：靜音與主音量；Debugger 的 **APU** 分頁：
各聲道獨立靜音、暫存器與計數器、音訊緩衝區填充量與累計 underrun。

## 交付與效能量測

交付或量測效能時，請用：

```bash
cargo build --release -p nes-app
```

而不是 `cargo build --release --workspace`。原因是 Cargo 的 feature 統一機制
（feature unification）：`nes-test` 依賴 `nes-core` 時啟用了 `testing`
feature，如果在同一次 cargo 呼叫中一起建置整個 workspace，`nes-core` 只會被
編譯一次、而且是「所有人要求的 feature 的聯集」，`nes-app` 用到的 `nes-core`
就會被帶進 `testing` feature（例如 `Nes::override_pc` 這類純測試用旁路 API），
交付的執行檔因此跟只建置 `nes-app` 的結果不同。只指定 `-p nes-app` 時
`nes-test` 不在這次建置內，`testing` 就不會被啟用。

## 注意事項

- **不要把 `.nes` ROM 檔案放進這個 repository**：這是 public repo，ROM 檔案
  涉及著作權問題。`.gitignore` 已經排除 `*.nes` 與 `roms/`。如果要在本機測試
  （例如 `nes-test nestest`/`blargg`），請把 ROM 放在被排除的資料夾裡，見
  [`crates/nes-test/README.md`](crates/nes-test/README.md)。

## 授權

本專案的程式碼以 MIT 授權釋出，見 [`LICENSE`](LICENSE)。內嵌的 Noto Sans CJK TC 字型不在 MIT 範圍內，
依 SIL Open Font License 1.1 授權，見 [`crates/nes-app/assets/fonts/OFL.txt`](crates/nes-app/assets/fonts/OFL.txt)。
第三方來源見 [`ATTRIBUTION.md`](ATTRIBUTION.md)。
