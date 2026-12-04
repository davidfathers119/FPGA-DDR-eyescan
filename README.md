# Zynq DDR 診斷與調校

這個專案以 PicoZed 7030（Zynq-7000）為目標，使用 PS 端 bare-metal 程式檢查 DDR 記憶體，並量測 read/write eye，協助觀察 DDR timing 參數對測試結果的影響。

> 目前 Vivado block design 只有 Processing System 7（PS7）IP，沒有自訂 PL 邏輯 IP。PL 文件因此記錄現有設計狀態，不代表專案已有 PL RTL。

## 文件導覽

- [架構說明](架構.md)
- [PL 設計與 PS7 IP 設定](PL/README.md)
- [PS 程式與 DDR 診斷](PS/README.md)
- [整體操作流程](docs/整體操作流程.md)
- [遇到的困難與解決方式](docs/遇到的困難與解決.md)
- [學習到的東西](docs/學習到的東西.md)

## 專案檔案

| 內容 | 位置 |
| --- | --- |
| PL Block Design / PS7 IP 設定 | [`PL/src/design_1/`](PL/src/design_1/) |
| PS DDR 診斷程式 | [`PS/src/test01.c`](PS/src/test01.c) |
| PS 專案內標頭 | [`PS/src/testDefines.h`](PS/src/testDefines.h) |
| Cortex-A9 translation table | [`PS/src/translation_table.s`](PS/src/translation_table.s) |

## 開發環境

- Vivado 2024.2
- Vitis 2024.2
- PicoZed 7030 / Zynq-7000 `xc7z030sbg485-1`
- JTAG 與 UART 主控台（目前 PS7 UART1 設為 115200 baud）

## 原始碼範圍

此 repository 以專案原始碼與文件為主，不包含 Vitis BSP、Vivado/Vitis build/cache/run 輸出或 bitstream。PL 設計目前沒有自訂 RTL，`PL/src` 收錄的是 PS7 Block Design 與 IP 設定；PS 程式建置仍需相符版本的 AMD/Xilinx 工具鏈與 standalone BSP。
