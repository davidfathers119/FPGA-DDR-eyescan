# PL：Vivado 硬體設計

## 目前設計範圍

目前 Vivado block design `design_1` 僅包含一個 `processing_system7_0`（PS7）IP。DDR 與 FIXED_IO 是 PS7 的外部介面；專案沒有自訂 PL RTL、AXI interconnect 或使用者 PL IP。

因此，現階段 PL 的主要任務是提供 Zynq PS7 與板上 DDR/MIO 的硬體設定。DDR 測試與 eye 掃描邏輯在 PS 端 C 程式，不在 PL 端執行。

接線圖與板卡實際接線請集中放在 [PS README](../PS/README.md) 的「系統接線圖」區塊。此處只說明 PL/Vivado 設計與 PS7 IP 設定。

## PS7 IP 重要設定

| 項目 | 設定 |
| --- | --- |
| IP | `xilinx.com:ip:processing_system7:5.5` |
| FPGA | `xc7z030sbg485-1` |
| DDR 類型 | DDR3（Low Voltage） |
| DDR 元件 | `MT41K256M16 RE-125` |
| DDR bus width | 32 bit |
| DDR 頻率 | 533.333 MHz |
| DDR 位址範圍 | `0x00100000`–`0x3FFFFFFF` |
| UART | UART1，MIO 48–49，115200 baud |

這些值來自 [`design_1_processing_system7_0_0.xci`](src/design_1/ip/design_1_processing_system7_0_0/design_1_processing_system7_0_0.xci)。PS7 GUI 中可能還有其他 DDR timing、board delay、training 與 MIO 設定；需要調整時請在 Vivado 中核對完整設定，不要只修改文件中的摘要值。

## 主要檔案

- [`design_1.bd`](src/design_1/design_1.bd)：Block Design 與 PS7 外部介面。
- [`design_1_processing_system7_0_0.xci`](src/design_1/ip/design_1_processing_system7_0_0/design_1_processing_system7_0_0.xci)：PS7 IP 設定。

目前沒有自訂 Verilog/VHDL/自訂 IP 原始碼。Repository 只保留上述硬體設計來源，不包含完整 Vivado 專案檔、生成 wrapper、bitstream 或 run 輸出。

## 使用硬體來源

1. 使用相容版本 Vivado 建立 Zynq-7000 專案，並加入 `src/design_1/design_1.bd`。
2. 確認 PS7 IP 可由本機 Vivado IP catalog 解析，再檢查 DDR、UART/MIO 與外部介面。
3. Validate Design，依需求重新產生輸出、執行 synthesis/implementation。
4. 匯出與本次設計相符的硬體平台（XSA），供 Vitis 建立或更新 platform。
5. 若修改 PS7 DDR 設定，重新產生並部署相符的初始化與硬體輸出，再以 PS 端 read-back 和 DDR 測試確認。

> 目前沒有自訂 PL 邏輯，因此如要加入 PL 功能，需另行新增 RTL/IP 與相應時序、約束及軟體介面文件。
