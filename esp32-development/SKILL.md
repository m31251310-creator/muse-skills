---
name: esp32-development
description: ESP32 家族韌體開發通用原則 — 板卡識別、框架選擇、GPIO/匯流排、安全邊界、燒錄與復原。Use when identifying an ESP32 board, choosing ESP-IDF/Arduino/MicroPython/ESPHome, wiring peripherals, or diagnosing boot/flash/power failures. FoloToy 專屬見 folotoy-ai-passport。
---

# ESP32 開發（通用）

自寫摘要（2026-12-17，上游 magnus919/agent-skills esp32-development，MIT，228 星；學方法、未複製上游檔案、未執行其腳本）。不能取代確切板卡原理圖、SoC datasheet 與元件 datasheet。

## 核心原則
- 板卡、電路、韌體、主機工具鏈視為一個系統；完成標準是硬體邊界觀察到預期行為，不是編譯或燒錄成功而已。
- 先確認確切板卡、SoC 型號（ESP32/S2/S3/C2/C3/C5/C6/H2/P4 不可互換 pin map）、Flash/PSRAM 大小、USB 傳輸方式、供電與板卡版本。
- 選 pin 與電壓前，先讀原理圖/pinout、SoC/module datasheet、每個外接元件 datasheet。
- 先唯讀探索主機與 USB；開 serial monitor 可能觸發 DTR/RTS 重置目標，狀態重要時用不重置選項。
- 框架只選一個（ESP-IDF、Arduino/PlatformIO、MicroPython、CircuitPython、ESPHome、Zephyr、Rust、NuttX），依產品限制決定；優先用框架自己的產生器、範例、驅動、燒錄與除錯工具，不先寫包裝層。
- 一次 bring-up 一層：供電與開機 → serial log → 一個 GPIO → 一條匯流排 → 掃描/loopback → 裝置識別暫存器 → 原始讀值 → 校準 → 應用行為。

## 燒錄與變更前確認
- 唯讀探索可直接做；第一次燒錄或硬體變更前，確認目標 port、晶片型號、映像/分區配置、回滾或重燒路徑、電氣安全。**永不猜 flash offset。**
- 不把抹除 flash 當通用第一招；先留開機 log、映像 metadata、分區、校準/NVS 影響與復原檔。
- Secure boot、flash encryption、eFuse、下載模式限制可能不可逆；先讀對應 SoC 與 ESP-IDF 安全文件，在可犧牲硬體上證明復原路徑才量產佈建。
- Wi-Fi/API/OTA/簽章密鑰不進公開範本或版控。

## 證據紀律
- 每個重要主張、指令、數值選擇都要有來源；文件連結只是導航，要讀到確切晶片/版本頁面，否則標 UNKNOWN。
- 指令說明只證明語法；執行前確認目標狀態與重置/下載模式/port/變更副作用，未驗證不呈現為可直接執行。
- 缺的硬體資料保持缺，不用「通常/典型」填補；不編造門檻、餘裕、間隔或點數。

## 安全邊界
- ESP32 GPIO 一般不耐 5V；依 datasheet 上限，必要時加電平轉換或驅動。
- 馬達、繼電器、電磁閥、伺服、高電流 LED、大電容負載不由 GPIO 供電；用額定驅動、外部供電、共地參考與飛輪保護。
- GPIO 號碼不通用安全：strapping、flash/PSRAM、USB/JTAG、僅輸入、ADC、喚醒限制依晶片與板卡而異。
- 感測器、時鐘、ADC、PWM、致動器保留校準控制，實體變異是預期內的。

## 連線與電源
- Wi-Fi、BLE、ESP-NOW、Zigbee/Thread、睡眠、OTA 各有功耗與復原取捨；OTA 上線前先證明回滾或 serial 復原。
- 診斷開機/燒錄/當機/電壓驟降/匯流排/網路問題時，先分層定位再改程式。

## 不適用
PCB 認證、RF/天線設計、市電作業、功能安全認證、醫療裝置、無權威 datasheet 的元件 — 升級給對應專業。非 ESP32 目標用該平台自己的技能與工具。

## 完成標準
目標與來源有紀錄；電氣限制與 pin 選擇有依據；原生建置/燒錄無未解釋錯誤；log 證明預期映像開機；每條匯流排/裝置通過識別層檢查；校準行為在實體邊界觀察到；重置、斷電重啟與復原行為符合部署模式。
