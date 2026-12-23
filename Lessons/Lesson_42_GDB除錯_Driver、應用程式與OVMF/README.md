# Lesson 42｜使用 GDB 為 Driver、應用程式和 OVMF 本身除錯

[回到課程目錄](../../README.md#課程目錄)

這一課要介紹如何用 GDB 為 UEFI Application 和 Driver 除錯。

使用 GDB 除錯時，必須在正確的位移處載入除錯符號，因此需要先知道兩項資訊。
- Application 在記憶體中的載入位置
- Application 內各 Section 的位移

本課以先前寫的 `ShowBootVariables.efi` 為例，示範如何除錯。

# 找出 Application 在記憶體中的載入位置

使用 OVMF 的 DEBUG 映像檔啟動 QEMU，並開啟記錄功能。
```
qemu-system-x86_64 \
  -drive if=pflash,format=raw,readonly,file=Build/OvmfX64/DEBUG_GCC5/FV/OVMF.fd \
  -drive format=raw,file=fat:rw:~/UEFI_disk \
  -net none \
  -nographic \
  -global isa-debugcon.iobase=0x402 \
  -debugcon file:debug.log
```
在另一個終端機視窗中執行以下指令。
```
tail -f debug.log
```
這樣就能即時查看記錄。

等 UEFI Shell 啟動後，執行 `ShowBootVariables.efi`。這時 `debug.log` 中會出現類似以下的訊息。
```
Loading driver at 0x00006649000 EntryPoint=0x0000664C80F ShowBootVariables.efi
InstallProtocolInterface: BC62157E-3E33-4FEC-9920-2D3B36D750DF 666B898
ProtectUefiImageCommon - 0x666B4C0
  - 0x0000000006649000 - 0x0000000000005540
InstallProtocolInterface: 752F3136-4E16-4FDC-A22A-E5F46812F4CA 7EA36C8
```

目前要找的是這一行。
```
Loading driver at 0x00006649000 EntryPoint=0x0000664C80F ShowBootVariables.efi
```
映像檔載入的位址為 `0x6649000`。

# 取得 Application 內各 Section 的位移

使用 `objdump` 查看 `.efi` 執行檔有哪些 Section。
```
$ objdump -h Build/UefiLessonsPkg/RELEASE_GCC5/X64/ShowBootVariables.efi

Build/UefiLessonsPkg/RELEASE_GCC5/X64/ShowBootVariables.efi:     file format pei-x86-64

Sections:
Idx Name          Size      VMA               LMA               File off  Algn
  0 .text         00004d00  0000000000000240  0000000000000240  00000240  2**4
                  CONTENTS, ALLOC, LOAD, READONLY, CODE
  1 .data         00000580  0000000000004f40  0000000000004f40  00004f40  2**4
                  CONTENTS, ALLOC, LOAD, DATA
  2 .reloc        00000080  00000000000054c0  00000000000054c0  000054c0  2**2
                  CONTENTS, ALLOC, LOAD, READONLY, DATA
```
再查看 `.debug` 版本有哪些 Section。
```
$ objdump -h Build/UefiLessonsPkg/RELEASE_GCC5/X64/ShowBootVariables.debug

Build/UefiLessonsPkg/RELEASE_GCC5/X64/ShowBootVariables.debug:     file format elf64-x86-64

Sections:
Idx Name          Size      VMA               LMA               File off  Algn
  0 .text         00004cf5  0000000000000240  0000000000000240  000000c0  2**6
                  CONTENTS, ALLOC, LOAD, RELOC, READONLY, CODE
  1 .data         000004a1  0000000000004f40  0000000000004f40  00004dc0  2**6
                  CONTENTS, ALLOC, LOAD, RELOC, DATA
  2 .eh_frame     00000000  0000000000005400  0000000000005400  00005280  2**3
                  CONTENTS, ALLOC, LOAD, READONLY, DATA
  3 .rela         00000510  0000000000005400  0000000000005400  00005280  2**3
                  CONTENTS, READONLY
  4 .build-id     00000024  0000000000005910  0000000000005910  00005790  2**2
                  CONTENTS, READONLY
  5 .debug_info   000283a4  0000000000000000  0000000000000000  000057b4  2**0
                  CONTENTS, RELOC, READONLY, DEBUGGING, OCTETS
  6 .debug_abbrev 00003635  0000000000000000  0000000000000000  0002db58  2**0
                  CONTENTS, READONLY, DEBUGGING, OCTETS
  7 .debug_loc    00009fc9  0000000000000000  0000000000000000  0003118d  2**0
                  CONTENTS, RELOC, READONLY, DEBUGGING, OCTETS
  8 .debug_aranges 00000570  0000000000000000  0000000000000000  0003b156  2**0
                  CONTENTS, RELOC, READONLY, DEBUGGING, OCTETS
  9 .debug_ranges 000013f0  0000000000000000  0000000000000000  0003b6c6  2**0
                  CONTENTS, RELOC, READONLY, DEBUGGING, OCTETS
 10 .debug_line   00007a5b  0000000000000000  0000000000000000  0003cab6  2**0
                  CONTENTS, RELOC, READONLY, DEBUGGING, OCTETS
 11 .debug_str    000069e4  0000000000000000  0000000000000000  00044511  2**0
                  CONTENTS, READONLY, DEBUGGING, OCTETS
 12 .debug_frame  000015a8  0000000000000000  0000000000000000  0004aef8  2**3
                  CONTENTS, RELOC, READONLY, DEBUGGING, OCTETS
```
可以看到，`*.efi` 檔已移除所有 `.debug*` Section。

這裡要看的是實際執行的映像檔中，`File off` 這一欄的值。本例執行的是 `ShowBootVariables.efi`。

- `.text` Section 的位移為 `0x240`。
- `.data` Section 的位移為 `0x4f40`。

# 將除錯符號載入 GDB

首先，為了啟用遠端除錯，啟動 QEMU 時要加上 `-s` 參數，這是指定 GDB 連線位置為 `tcp::1234` 的簡寫。QEMU 會在這個連接埠等候 GDB 連線。
```
qemu-system-x86_64 \
  -drive if=pflash,format=raw,readonly,file=Build/OvmfX64/DEBUG_GCC5/FV/OVMF.fd \
  -drive format=raw,file=fat:rw:~/UEFI_disk \
  -net none \
  -nographic \
  -s
```

接著計算 `.text` 和 `.data` 兩個 Section 的位址。
```
0x6649000 +  0x240 = 0x6649240
0x6649000 + 0x4f40 = 0x664df40
```

啟動 GDB，依照剛算出的位址載入符號。
```
$ gdb
(gdb) add-symbol-file Build/UefiLessonsPkg/DEBUG_GCC5/X64/ShowBootVariables.debug 0x6649240 -s .data 0x664df40
add symbol table from file "Build/UefiLessonsPkg/DEBUG_GCC5/X64/ShowBootVariables.debug" at
        .text_addr = 0x6649240
        .data_addr = 0x664df40
(y or n) y
Reading symbols from Build/UefiLessonsPkg/DEBUG_GCC5/X64/ShowBootVariables.debug...
```

Application 的進入函式是 `ShellAppMain`。在另一個終端機中找出定義這個函式的檔案和行號。
```
$ grep -n ShellAppMain UefiLessonsPkg/ShowBootVariables/ShowBootVariables.c
67:INTN EFIAPI ShellAppMain(IN UINTN Argc, IN CHAR16 **Argv)
```

在該行設定中斷點。
```
(gdb) b UefiLessonsPkg/ShowBootVariables/ShowBootVariables.c:67
Breakpoint 1 at 0x664c50f: file /home/kostr/tiano/edk2/UefiLessonsPkg/ShowBootVariables/ShowBootVariables.c, line 68.
```

連線到遠端目標。
```
(gdb) target remote :1234
Remote debugging using :1234
warning: No executable has been specified and target does not support
determining executable automatically.  Try using the "file" command.
0x000000000717d841 in ?? ()
```

這時 QEMU 會暫停，執行 `c`（continue）讓它繼續執行，才能再次操作 QEMU。
```
(gdb) c
Continuing.
```
現在 GDB 正在等候程式執行到中斷點。

切換到 QEMU 的終端機，執行 Application。
```
FS0:\> ShowBootVariables.efi
```
GDB 應該會顯示程式已停在中斷點。
```
Breakpoint 1, ShellAppMain (Argc=1, Argv=0x666a398) at /home/kostr/tiano/edk2/UefiLessonsPkg/ShowBootVariables/ShowBootVariables.c:73
73        Status = GetNvramVariable(L"BootCurrent", &gEfiGlobalVariableGuid, (VOID**)&BootCurrent, &OptionSize);
(gdb)
```

![gdb](gdb.png?raw=true "gdb")

為了方便用 GDB 除錯，建議試試 TUI 模式（<https://sourceware.org/gdb/onlinedocs/gdb/TUI.html>）。
```
(gdb) tui enable
```
在這個模式下，GDB 提示字元上方會顯示原始碼。

![gdb_tui](gdb_tui.png?raw=true "gdb_tui")


# efi.py

以上除錯設定步驟相當繁瑣。

可以使用 Artem Nefedov 撰寫的 Python 指令碼 [efi.py](../../scripts/efi.py) 簡化位址計算。

這支指令碼能協助將除錯符號載入 GDB（<https://github.com/artem-nefedov/uefi-gdb/blob/master/efi.py>）。

在 GDB 中載入這支指令碼。
```
gdb -ex 'source efi.py'
```
載入後，GDB 就會多出自訂指令 `efi`。

用法如下。
```
(gdb) efi -64 ShowBootVariables
Turning pagination off
Using pre-defined driver list: ['ShowBootVariables']
The target architecture is assumed to be i386:x86-64:intel
With architecture X64
Looking for addresses in debug.log
EFI file Build/UefiLessonsPkg/DEBUG_GCC5/X64/ShowBootVariables.efi
 Base address 0x00006649000
.text address 0x0000000000000240
.data address 0x0000000000004f40
add symbol table from file "Build/UefiLessonsPkg/DEBUG_GCC5/X64/ShowBootVariables.debug" at
        .text_addr = 0x6649240
        .data_addr = 0x664df40
Restoring pagination

```
這個指令會在 `debug.log` 檔案（必須事先產生）中搜尋 `Loading driver at <...> EntryPoint=<...> ShowBootVariables.efi`，從中取得位址資訊，
再將所有需要的符號載入 GDB 中對應的位址。

接下來只要在另一個終端機啟動 QEMU。

```
qemu-system-x86_64 \
  -drive if=pflash,format=raw,readonly,file=Build/OvmfX64/DEBUG_GCC5/FV/OVMF.fd \
  -drive format=raw,file=fat:rw:~/UEFI_disk \
  -net none \
  -nographic \
  -s
```
再和之前一樣，在 GDB 終端機中設定中斷點並連線到 QEMU。
```
(gdb) target remote :1234
Remote debugging using :1234
warning: No executable has been specified and target does not support
determining executable automatically.  Try using the "file" command.
0x000000000717d841 in ?? ()
(gdb) b UefiLessonsPkg/ShowBootVariables/ShowBootVariables.c:67
Breakpoint 1 at 0x664c50f: file /home/kostr/tiano/edk2/UefiLessonsPkg/ShowBootVariables/ShowBootVariables.c, line 68.
(gdb) c
Continuing.
```
這時在 QEMU 中執行 Application，程式就會和之前一樣停在中斷點。
```
Breakpoint 1, ShellAppMain (Argc=1, Argv=0x666ae18) at /home/kostr/tiano/edk2/UefiLessonsPkg/ShowBootVariables/ShowBootVariables.c:73
73        Status = GetNvramVariable(L"BootCurrent", &gEfiGlobalVariableGuid, (VOID**)&BootCurrent, &OptionSize);
```

# run_gdb.sh

雖然 `efi.py` 很方便，仍有不少步驟要手動完成。
- 產生包含所需訊息的 `debug.log` 檔。必須用正確的參數啟動 QEMU，等開機後再執行 Application。每次重新編譯 Application 都得重做一次。
- 用正確的參數啟動 GDB、載入 `efi.py`，再以適當的參數執行 `efi` 指令。
- 找出 Entry Point 函式的位置，設定第一個中斷點。
- 在另一個終端機用正確的參數啟動 QEMU。
- 將 GDB 連線到 QEMU。
- 在 QEMU 中執行 Application。

步驟已經夠多了，除錯時最好還能同時查看 OVMF 記錄。

為了自動完成這些步驟，我寫了 `run_gdb.sh` 指令碼。它會建立含有多個窗格的 `tmux` 工作階段，並自動將所需的按鍵送到各個窗格。

```
$ ./run_gdb.sh -h
Description:
  run_gdb.sh is a script that helps to debug UEFI shell applications and drivers

Usage: run_gdb.sh -m <module> [-1|-f|-p <package>|-q <dir>]
  -1            This is a first run of this configuration
                (in this case before main gdb launch there would be another QEMU start that will create 'debug.log' file)
  -f            Load all debug symbols
                (this will load all OVMF debug symbols - with this you could step inside OVMF functions)
  -m <module>   UEFI module to debug
  -p <package>  UEFI package to debug
                (by default it is equal to PACKAGE variable in the head of the script)
  -q <dir>      QEMU shared directory
                (by default it is equal to QEMU_SHARED_FOLDER variable in the head of the script)

Examples:
 run_gdb.sh -1 -m MyApp      - create 'debug.log' file with the necessary address information for the 'MyApp'
                               and debug it with gdb
 run_gdb.sh -1 -m MyApp -f   - create 'debug.log' file with the necessary address information for the 'MyApp'
                               and debug it with gdb (all debug symbols are included, i.e. you can step into OVMF functions)
 run_gdb.sh -m MyApp         - debug 'MyApp' with gdb ('debug.log' was created in the last run, no need to remake it again)
```

第一次除錯時，必須先產生含有所需資訊的 `debug.log`。請執行以下指令。
```
./run_gdb.sh -1 -m ShowBootVariables
```

這會開啟 `tmux` 視窗，上方窗格顯示 OVMF 記錄，下方窗格執行 QEMU。
![run_gdb_first_time_1](run_gdb_first_time_1.png?raw=true "run_gdb_first_time_1")

只要按下 `Enter` 就能載入 Application。
![run_gdb_first_time_2](run_gdb_first_time_2.png?raw=true "run_gdb_first_time_2")

現在按下 `Ctrl+b`，再輸入 `:kill-session` 結束這個 tmux 工作階段。

接著會啟動另一個 tmux 工作階段。
- 左側是 TUI 模式的 GDB。
- 右上方顯示 OVMF 記錄。
- 右下方執行 QEMU。

![run_gdb_1](run_gdb_1.png?raw=true "run_gdb_1")

同樣地，等 GDB 載入所有必要資訊後，只要在 QEMU 窗格按下 `Enter` 即可。

![run_gdb_2](run_gdb_2.png?raw=true "run_gdb_2")

# 載入所有符號

如果想逐步進入 Application 或 Driver 以外的函式（例如 `gRT->GetVariable`），就需要依照 `debug.log` 的記錄，將所有符號載入 GDB。

執行 `run_gdb.sh` 時加上 `-f` 參數即可。
```
./run_gdb.sh -1 -m ShowBootVariables -f
```
這樣就能逐步進入大部分的 OVMF 函式。
![run_gdb_full](run_gdb_full.png?raw=true "run_gdb_full")

請注意，等 GDB 載入所有符號後，才能在 QEMU 窗格按下 `Enter`。

# 為 OVMF 本身除錯

要為 OVMF 本身除錯，必須讓 QEMU 一啟動就暫停。可以使用 `-S` 參數。
```
qemu-system-x86_64 \
  -drive if=pflash,format=raw,readonly,file=Build/OvmfX64/DEBUG_GCC5/FV/OVMF.fd \
  -drive format=raw,file=fat:rw:~/UEFI_disk \
  -net none \
  -nographic \
  -s \
  -S
```

現在啟動 GDB，依照之前產生的 `debug.log` 載入所有符號，再連線到 QEMU。

步驟和為 Application 除錯差不多，設定起來同樣繁瑣。

因此我也提供了類似的 `run_gdb_ovmf.sh` 指令碼來簡化操作。

```
$ ./run_gdb_ovmf.sh -h
Description:
  run_gdb_ovmf.sh is a script that helps to debug OVMF

Usage: run_gdb_ovmf.sh [-1] [-q <dir>]
  -1            This is a first run of this configuration
                (in this case before main gdb launch there would be another QEMU start that will create 'debug.log' file)
  -q <dir>      QEMU shared directory
                (by default it is equal to QEMU_SHARED_FOLDER variable in the head of the script)

Examples:
 run_gdb_ovmf.sh -1      - create 'debug.log' file with the necessary address information
                           and debug OVMF it with gdb
 run_gdb_ovmf.sh         - debug OVMF with gdb ('debug.log' was created in the last run, no need to remake it again)
```

`-1` 參數的用法與 `run_gdb.sh` 相同。

最後，`run_gdb_ovmf.sh` 也會建立類似的 `tmux` 工作階段，差別在於它不會自動設定中斷點，也不會讓 OVMF 開始執行。

![run_gdb_ovmf](run_gdb_ovmf.png?raw=true "run_gdb_ovmf")


# GDB 常用指令速查

- `s` 逐步執行，遇到函式呼叫時進入函式
- `n` 執行到下一行，略過函式內部的步驟
- `fin` 執行到目前函式傳回
- `i loc` 查看區域變數
- `i arg` 查看函式參數
- `p <var>` 印出 `<var>` 的值
- `b <number>` 在目前檔案的第 `<number>` 行設定中斷點
- `b <file>:<number>` 在第 `<number>` 行設定中斷點，檔案為 `<file>`
- `b <func>` 在函式 `<func>` 設定中斷點
- `i b` 查看中斷點資訊
- `d <number>` 刪除編號為 `<number>` 的中斷點
- `c` 繼續執行
- `q` 結束 GDB
- `Ctrl+p` 切換到 GDB 指令歷程中的上一筆
- `Ctrl+n` 切換到 GDB 指令歷程中的下一筆
- 依序按 `Ctrl+x` 和 `o`，切換 TUI 模式下的作用中視窗

用 `p/x <variable>` 可以十六進位印出變數值。

用 `x /sh <addr>` 指令可以印出 CHAR16 字串。以下示範如何印出 Device Path。
```
(gdb) p ConvertDevicePathToText(DevicePath, 0, 1)
$1 = (CHAR16 *) 0x6d04518
(gdb) x /sh 0x6d04518 
0x6d04518:      u"PciRoot(0x0)/Pci(0x2,0x0)"
```
也可以用一行指令完成。
```
(gdb) x /sh ConvertDevicePathToText(DevicePath, 0, 1)
0x6d02098:      u"PciRoot(0x0)/Pci(0x2,0x0)"
```

有時資料太長，GDB 不會完整印出。此時可以用以下指令取消輸出字元數的限制。
```
(gdb) set print elements 0
```

# tmux 常用快捷鍵速查

- 依序按 `Ctrl+b` 和 `up/down/left/right`，切換窗格
- 按 `Ctrl+b` 後輸入 `:kill-session`，關閉所有窗格
- 依序按 `Ctrl+b` 和 `Ctrl+up/down/left/right`，調整窗格大小

