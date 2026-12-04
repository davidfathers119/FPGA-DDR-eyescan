# PS：Bare-metal DDR 診斷程式

## 功能

PS 端應用程式 `zynq_dram_test` 執行於 Zynq Cortex-A9 standalone 環境，經 UART 提供互動選單，主要功能包括：

- 多種範圍的 DDR memory test。
- Read data eye 與 write data eye 掃描。
- DDR controller/PHY 相關暫存器讀取與調整。
- XADC 溫度資訊、fast/verbose 與 D-cache 開關等診斷選項。

程式目前以記憶體測試錯誤與 lane 結果做觀察；不要將現有 word/lane error count 誤稱為 bit error rate（BER）。

## 系統接線圖

<img width="1221" height="492" alt="image" src="https://github.com/user-attachments/assets/2c3576b8-d71d-4607-95b5-c85aec201949" />



## 原始碼與設定

| 檔案 | 用途 |
| --- | --- |
| [`test01.c`](src/test01.c) | 應用程式入口、選單、memtest、read/write eye 測量 |
| [`testDefines.h`](src/testDefines.h) | 專案使用的 Zynq 與 DDR 暫存器位址/測試常數 |
| [`translation_table.s`](src/translation_table.s) | Cortex-A9 MMU table 來源 |

此 repository 不包含 Vitis BSP 與 Xilinx standalone libraries。編譯需要使用相符版本的 Vitis/standalone platform，提供 `xil_printf.h`、`xpseudo_asm.h`、`xl2cc.h`、`xil_io.h`、`xil_cache.h` 等 BSP 標頭與函式庫。

## Eye 掃描機制

- `measure_read_eye()` 先保存各 lane 的 `R50` 與 `R5A` 關係，再掃描 read DQS 設定；每一點執行 memory test，並輸出設定值與 read-back。
- `measure_write_eye()` 保存各 lane 的 `R46` baseline，依 sweep offset 更新 `R46`，並以 `R55 + R46` 更新 `R5F`；每一點執行 memory test，再輸出設定值與 read-back。
- 結果需同時看 eye center、eye width、memory test 錯誤與 read-back。單看某一次 center 不能證明參數已寫入正確的啟動映像。

## 主要 UART 操作

程式選單提供的常用操作：

| 按鍵 | 功能 |
| --- | --- |
| `s`, `1`–`6` | 執行不同大小的 DDR memory test |
| `r` | Read eye 測量 |
| `i` | Write eye 測量 |
| `f`, `c`, `e` | 切換/調整 eye 測試模式與範圍 |
| `z` | 切換 D-cache |
| `v` | Verbose 輸出 |
| `d`, `a` | Write eye / drive strength 測試 |

實際功能以目前 `test01.c` 的選單與 build 設定為準。

## Build 與執行

此應用程式依賴 Vitis standalone platform/BSP 與 Xilinx 工具鏈，不能只用一般桌面 C 編譯器直接編譯。

1. 在 Vitis 建立或匯入相符的硬體平台/XSA 與 Cortex-A9 standalone domain/BSP。
2. 將 `src/test01.c`、`src/translation_table.s` 加入應用程式，並將 `src` 設為 include path 以找到 `testDefines.h`。
3. 使用與硬體平台相符的 linker script 與 BSP 建置應用程式。
4. 使用預期的 JTAG/debug 或 boot 流程啟動，並開啟 115200 baud UART terminal。
5. 先執行小範圍 memory test，再進行 read/write eye 掃描；每次改初始化值後重新啟動 debug/boot 流程並核對 `[RBK]` 輸出。

不同 Vitis launch configuration 對 FSBL、bitstream 與 PS init 的處理可能不同。請記錄每次實驗實際使用的 XSA、初始化檔與 ELF，避免把 debug init 和正式 boot init 混為一談。
