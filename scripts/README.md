# 讓 edk2 開發更方便的自訂指令稿

- 套用範本建立 UEFI Module

[createNewApp.sh](createNewApp.sh) — 依指定名稱建立 UEFI_APPLICATION

[createNewShellApp.sh](createNewShellApp.sh) — 依指定名稱建立採用 Shell Entry Point 的 UEFI_APPLICATION

[createNewDriver.sh](createNewDriver.sh) — 依指定名稱建立 UEFI_DRIVER

[createNewHIIEfivarstoreDriver.sh](createNewHIIEfivarstoreDriver.sh) — 依指定名稱建立含 Form 與 EFI Storage 的 UEFI_DRIVER

[createNewHIIVarstoreDriver.sh](createNewHIIVarstoreDriver.sh) — 依指定名稱建立含 Form 與 Buffer Storage 的 UEFI_DRIVER

- 取代記錄檔中的 GUID

[replace_guids.py](replace_guids.py) — 將 debug.log 中的 GUID 轉換成容易辨識的字串

[Guid_extra.xref](Guid_extra.xref) — 供 replace_guids.py 使用的額外 GUID 對照表

- GDB 除錯

[efi.py](efi.py) — Artem Nefedov 撰寫的指令稿，協助在 GDB 載入除錯符號（[原始碼](https://github.com/artem-nefedov/uefi-gdb/blob/master/efi.py)）

[run_gdb.sh](run_gdb.sh) — 啟動 tmux 工作階段，準備為 UEFI Shell 應用程式或 Driver 除錯

[run_gdb_ovmf.sh](run_gdb_ovmf.sh) — 啟動 tmux 工作階段，準備為 OVMF 除錯

- 字型轉換

[create_font_data.html](create_font_data.html) — 在 HTML 網頁中使用 JavaScript 將字型檔轉成 UEFI Glyph 陣列

- PCD

[genToken.sh](genToken.sh) — 為 PCD 隨機產生 4 位元組的 Token

- GUID

[guidgen.sh](guidgen.sh) — 產生新的 GUID，同時輸出標準格式與 C 語言格式
