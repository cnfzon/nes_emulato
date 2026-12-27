# 引用與致謝

本專案是個人獨立專案：一個支援 rollback 連線雙人對戰的 NES 模擬器（Rust）。

## 參考教學

模擬核心（`crates/nes-core`）的架構與實作順序參考了 bugzmanov 撰寫的線上教學
**"Writing NES Emulator in Rust"**：

- 教學網站：<https://bugzmanov.github.io/nes_ebook/>
- 對應的 GitHub repository：<https://github.com/bugzmanov/nes_ebook>

本專案**沒有**複製該教學或其 repository 的任何程式碼；只是把它當作學習
6502 CPU / PPU 實作順序的參考資料。專案的所有權結構（`Nes -> Cpu -> Bus ->
{Ppu, Apu, Cartridge, Joypad}`）、外部驅動每幀 API、rollback netplay 層都是
本專案自行設計，教材本身並不涵蓋 netplay。

### 參考了教學的檔案清單

以下檔案在檔頭 doc comment 註明了參考來源（只參考「先做定址模式表、再做
opcode 表、再做 `step()`」這種實作順序/敘事結構，實際的型別設計、opcode
表內容、每條指令的執行邏輯、trace 格式都是依 nestest.log 與公開的 6502
opcode 參考資料自行重新設計/實作）：

- [`crates/nes-core/src/cpu/mod.rs`](crates/nes-core/src/cpu/mod.rs) ——
  參考 bugzmanov 教學第 3 章
  （<https://bugzmanov.github.io/nes_ebook/chapter_3.html>）的實作順序。
  非官方 opcode 的行為對照 NESdev wiki 的
  "[CPU unofficial opcodes](https://www.nesdev.org/wiki/CPU_unofficial_opcodes)"
  頁面整理而成。

- [`crates/nes-core/src/ppu/mod.rs`](crates/nes-core/src/ppu/mod.rs)、
  [`crates/nes-core/src/ppu/render.rs`](crates/nes-core/src/ppu/render.rs) ——
  Phase 2 的 PPU。**實作依據主要是 NESdev wiki**（見下方「NESdev Wiki」），
  教學第 6–8 章（PPU、rendering、scrolling，
  <https://bugzmanov.github.io/nes_ebook/chapter_6.html>）只被拿來參考「先做
  暫存器與 mirroring → NMI → 背景/精靈渲染 → 捲動」的章節順序。沒有複製其程式
  碼；跟教學不同的地方：捲動採用真實硬體的 loopy `v/t/x/w` 暫存器與逐 dot 的 v
  遞增時序（教學是簡化版），sprite 0 hit 是「算出命中的 x、等 PPU 走到那個 dot
  才設旗標」，NMI 用邊緣偵測，run_frame 以 PPU 完成一幀為邊界。搖桿、OAM DMA、
  調色盤同樣依 NESdev wiki 自行實作。

## NESdev Wiki（PPU 相關）

Phase 2 的 PPU、搖桿、OAM DMA 是對照下列 NESdev wiki 頁面自行實作的
（<https://www.nesdev.org/wiki/>）：PPU registers、PPU scrolling、PPU rendering、
PPU sprite evaluation、PPU OAM、PPU palettes、PPU memory map、PPU nametables、
NMI、Controller reading（Standard controller）、CPU memory map（OAM DMA）。

### 2C02 調色盤

`crates/nes-core/src/ppu/palette.rs` 的 64 色 sRGB 表取自 NESdev Wiki「PPU
palettes」頁面 "2C02 and 2C07" 一節（<https://www.nesdev.org/wiki/PPU_palettes>）
給出的 `.pal` 內容；該頁說明這張表是用 blargg 的 "Full Palette" 示範 ROM 在
Nestopia 上產生的。wiki 只列出每列前 14 色，`$xE`/`$xF` 依頁面說明是黑色，
本專案補 `[0, 0, 0]`。取得方式：讀取該頁面（archive.org 快取版本，因為
nesdev.org 目前有 Cloudflare 擋自動化請求）並逐字解析，沒有手抄。這張表只影響
輸出顏色，不影響模擬狀態。授權：NESdev wiki 內容的授權以該 wiki 的說明為準；
這裡只用其中 64 組數值（事實性資料）。

## 測試資料來源

- **nestest**（`roms/nestest/`，不進 repo）：`nestest.nes` 與 `nestest.log`
  下載自 <https://www.qmtpro.com/~nes/misc/>，這是 NESdev wiki nestest 頁面
  引用的來源。
- **公開 test ROM**（`roms/nes-test-roms/`，不進 repo、被 `.gitignore` 排除）：
  來自 GitHub 的 <https://github.com/christopherpow/nes-test-roms>（社群整理的
  test ROM 合集；commit `95d8f621ae55cee0d09b91519a8989ae0e64753b`，2022-03-02），
  以 `git sparse-checkout` **只取**需要的目錄：`instr_test-v5`、`ppu_vbl_nmi`、
  `sprite_hit_tests_2005.10.05`、`ppu_read_buffer`、`oam_read`、
  `blargg_ppu_tests_2005.09.15b`、`scrolltest`；Phase 3.5 追加 `apu_test`、
  `blargg_apu_2005.07.30`、`apu_reset`、`cpu_interrupts_v2`（`git sparse-checkout add ...`，同一個
  commit）；另外多拉了 `dmc_tests`（沒有自動判定，未列入驗收清單）。這些 ROM 的作者是 Shay Green
  （blargg）等人；**沒有**下載或使用任何商業遊戲 ROM。取得方式：
  ```
  git clone --depth 1 --filter=blob:none --sparse \
      https://github.com/christopherpow/nes-test-roms.git roms/nes-test-roms
  cd roms/nes-test-roms && git sparse-checkout set instr_test-v5 ppu_vbl_nmi \
      sprite_hit_tests_2005.10.05 ppu_read_buffer oam_read \
      blargg_ppu_tests_2005.09.15b scrolltest
  # Phase 3.5 追加：
  git sparse-checkout add apu_test blargg_apu_2005.07.30 apu_reset cpu_interrupts_v2
  ```
- **SingleStepTests**（`roms/singlestep/`，不進 repo）：
  <https://github.com/SingleStepTests/65x02> 的 `nes6502/v1` 子集（256 個
  opcode，每個 10,000 筆單指令測試）。

## APU 與音訊（Phase 3.5）

`crates/nes-core/src/apu/`（`mod.rs`、`channels.rs`、`output.rs`）與 `cpu/mod.rs` 的 IRQ 偵測是**依 NESdev
wiki 公開文件描述的硬體行為自行實作**（<https://www.nesdev.org/wiki/>：APU、APU Frame Counter、
APU Length Counter、APU Envelope、APU Sweep、APU Pulse／Triangle／Noise／DMC、APU Mixer、
CPU interrupts、Clock rate 各頁），沒有複製任何教學或其他模擬器的程式碼。

- **時序慣例**：frame counter 的逐 cycle 步驟表、`$4017` 寫入的 3／4 cycle 生效延遲、長度計數器的
  「延遲一個 cycle 才生效的 halt／reload」，以及「存取 APU 暫存器時 APU 已處理過該 cycle」的約定，
  是**對照 blargg 的 APU 測試 ROM 結果，並參考公開的逐 cycle 模擬器 Mesen（<https://github.com/SourMesen/Mesen2>）
  已知能通過這些測試的行為慣例**整理出來的。只參考了「行為與數值」，沒有複製其程式碼；實作時
  **沒有重新抓取其原始碼逐行對照**，正確性以 blargg 測試 ROM 的實際結果（`docs/architecture.md` §14.7）
  為準。
- **混音**：`apu/output.rs` 的非線性混音查表公式取自 NESdev wiki「APU Mixer」頁面（事實性公式）。
  濾波器（90 Hz／442 Hz high-pass、14 kHz low-pass）取自同頁對真實 NES 類比輸出級的描述。
- **音訊輸出**：`nes-app` 用 [`cpal`](https://crates.io/crates/cpal)（音訊裝置抽象，Apache-2.0；
  Phase 3.5 新增依賴，經使用者同意）。環形緩衝區用 [`rtrb`](https://crates.io/crates/rtrb)（MIT OR Apache-2.0；Phase 3.5 收尾新增依賴，經使用者同意；
  取代原本自製的實作，理由見 `docs/architecture.md` §17.9）；動態速率控制是自行實作。
- **測試 ROM**：`apu_test`、`blargg_apu_2005.07.30`、`apu_reset`、`cpu_interrupts_v2` 的作者是 Shay Green
  （blargg）等人，取自上面的 nes-test-roms 合集，不進 repo。

## 授權

本專案的程式碼以 MIT 授權釋出，見 [`LICENSE`](LICENSE)。內嵌的 Noto Sans CJK TC 字型不在 MIT 範圍內，
依 SIL Open Font License 1.1 授權，見 [`crates/nes-app/assets/fonts/OFL.txt`](crates/nes-app/assets/fonts/OFL.txt)。
第三方來源見本文件各節；第三方素材與字型依其各自的授權。

## 第三方依賴

所有第三方 crate 依賴列在各 `Cargo.toml` 中，版本與授權條款以
[crates.io](https://crates.io) 上各自套件頁面為準。

## 內嵌字型

`nes-app` 的 egui GUI（選單、Debugger 面板）需要顯示繁體中文，但 egui 內建
預設字型不含 CJK 字符，因此內嵌了一套開源 CJK 字型作為 fallback：

- **字型**：Noto Sans CJK TC（思源黑體 繁體中文，Regular 字重）
- **來源**：<https://github.com/notofonts/noto-cjk>，檔案取自
  `Sans/OTF/TraditionalChinese/NotoSansCJKtc-Regular.otf`
  （由 Google 與 Adobe 共同開發；與 Google Fonts 上的 "Noto Sans TC" 屬同一
  字族）
- **授權**：SIL Open Font License 1.1（OFL-1.1），全文見
  [`crates/nes-app/assets/fonts/OFL.txt`](crates/nes-app/assets/fonts/OFL.txt)
  （取自該 repo 的 `Sans/LICENSE`）。OFL-1.1 允許免費使用、修改、subset、
  嵌入軟體並重新散布（含商業用途），唯不可單獨販售字型本身。
- **存放位置**：
  [`crates/nes-app/assets/fonts/NotoSansCJKtc-Regular.otf`](crates/nes-app/assets/fonts/NotoSansCJKtc-Regular.otf)，
  透過 `include_bytes!` 內嵌進執行檔（見
  [`crates/nes-app/src/main.rs`](crates/nes-app/src/main.rs) 的
  `install_cjk_fonts`），在 `eframe::run_native` 啟動時以
  `egui::Context::set_fonts` 加入 proportional/monospace family 的
  fallback 清單尾端 —— 拉丁字母/數字仍優先用 egui 預設字型，只有中文等
  字符才會落到這套字型。
- 目前內嵌的是完整字重（未做字符 subset），檔案約 16MB。

## Mapper 與不穩定 opcode（Phase 3）

`crates/nes-core/src/cartridge/mapper.rs`（NROM / MMC1 / UxROM / CNROM）與
`cpu/mod.rs` 的 `$9C` SHY／`$9E` SHX／`$AB` LXA 是**依 NESdev wiki 公開文件描述的硬體行為
自行實作**（<https://www.nesdev.org/wiki/>：MMC1、UxROM、INES Mapper 003（CNROM）、
Bus conflict、CPU unofficial opcodes 各頁），沒有複製任何教學或其他模擬器的程式碼。
實作時**沒有逐頁重新抓取原文對照**，行為的正確性以 blargg `instr_test-v5`（含 MMC1 的
`official_only.nes`／`all_instrs.nes`）、SingleStepTests 與 Rust 測試（合成 ROM）為準，
不是以 wiki 原文為準。LXA 的 magic 常數（`$FF`）選擇依據見 `docs/architecture.md` §14.5。
