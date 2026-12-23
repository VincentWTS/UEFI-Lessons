# Lesson 41｜剖析 `DEBUG` 的輸出機制、`EFI_D_*` 記錄等級及控制 `DEBUG` 的各項 PCD，取得並解析 OVMF 開機記錄

[回到課程目錄](../../README.md#課程目錄)

這一課要介紹 edk2 原始碼裡的 `DEBUG` 巨集。先看一個使用 `DEBUG` 的例子。
```
DEBUG ((EFI_D_ERROR, "Hello Debug! Check this variable: %d\n", MyVar));
```
字串格式和 `Print` 函式很像，另外還有幾個好處。
- 可以用記錄等級（`EFI_D_*`）將訊息分類，再透過 PCD 設定，分別開啟或關閉各類除錯訊息。
- `DEBUG` 可以有多種實作。不同 UEFI 階段或 Module 可以選用不同的 `DEBUG` 實作。

所有預先定義的訊息類別都列在 [DebugLib.h](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Library/DebugLib.h)。
```
#define DEBUG_INIT      0x00000001  // Initialization
#define DEBUG_WARN      0x00000002  // Warnings
#define DEBUG_LOAD      0x00000004  // Load events
#define DEBUG_FS        0x00000008  // EFI File system
#define DEBUG_POOL      0x00000010  // Alloc & Free (pool)
#define DEBUG_PAGE      0x00000020  // Alloc & Free (page)
#define DEBUG_INFO      0x00000040  // Informational debug messages
#define DEBUG_DISPATCH  0x00000080  // PEI/DXE/SMM Dispatchers
#define DEBUG_VARIABLE  0x00000100  // Variable
#define DEBUG_BM        0x00000400  // Boot Manager
#define DEBUG_BLKIO     0x00001000  // BlkIo Driver
#define DEBUG_NET       0x00004000  // Network Io Driver
#define DEBUG_UNDI      0x00010000  // UNDI Driver
#define DEBUG_LOADFILE  0x00020000  // LoadFile
#define DEBUG_EVENT     0x00080000  // Event messages
#define DEBUG_GCD       0x00100000  // Global Coherency Database changes
#define DEBUG_CACHE     0x00200000  // Memory range cachability changes
#define DEBUG_VERBOSE   0x00400000  // Detailed debug messages that may
                                    // significantly impact boot performance
#define DEBUG_ERROR     0x80000000  // Error
```
不過，實務上通常會使用下列別名。
```
//
// Aliases of debug message mask bits
//
#define EFI_D_INIT      DEBUG_INIT
#define EFI_D_WARN      DEBUG_WARN
#define EFI_D_LOAD      DEBUG_LOAD
#define EFI_D_FS        DEBUG_FS
#define EFI_D_POOL      DEBUG_POOL
#define EFI_D_PAGE      DEBUG_PAGE
#define EFI_D_INFO      DEBUG_INFO
#define EFI_D_DISPATCH  DEBUG_DISPATCH
#define EFI_D_VARIABLE  DEBUG_VARIABLE
#define EFI_D_BM        DEBUG_BM
#define EFI_D_BLKIO     DEBUG_BLKIO
#define EFI_D_NET       DEBUG_NET
#define EFI_D_UNDI      DEBUG_UNDI
#define EFI_D_LOADFILE  DEBUG_LOADFILE
#define EFI_D_EVENT     DEBUG_EVENT
#define EFI_D_VERBOSE   DEBUG_VERBOSE
#define EFI_D_ERROR     DEBUG_ERROR
```

DEBUG 巨集本身也定義在 `DebugLib` 的標頭檔 [DebugLib.h](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Library/DebugLib.h) 中。

把層層展開的前置處理指令拆開來看，呼叫這個巨集時的流程大致如下。
```
if (DebugPrintEnabled ()) {
  if (DebugPrintLevelEnabled (PrintLevel)) {
    DebugPrint (PrintLevel, ##__VA_ARGS__);
  }
}
```

`DEBUG` 巨集的介面定義在 `DebugLib` 標頭檔裡。要追蹤實際的執行流程，還得看建置時選用哪個 Library Instance。

查看 [OvmfPkgX64.dsc](https://github.com/tianocore/edk2/blob/master/OvmfPkg/OvmfPkgX64.dsc)，可以發現兩件事。
- 不同的 UEFI 階段會為 `DebugLib` 選用不同的實作。
- `DebugLib` 的實作也會依是否定義 `DEBUG_ON_SERIAL_PORT` 而改變。
```
[LibraryClasses.common.SEC]
!ifdef $(DEBUG_ON_SERIAL_PORT)
  DebugLib|MdePkg/Library/BaseDebugLibSerialPort/BaseDebugLibSerialPort.inf
!else
  DebugLib|OvmfPkg/Library/PlatformDebugLibIoPort/PlatformRomDebugLibIoPort.inf
!endif
```
```
[LibraryClasses.common.PEI_CORE]
# [LibraryClasses.common.PEIM]
# [LibraryClasses.common.DXE_CORE]
# [LibraryClasses.common.DXE_RUNTIME_DRIVER]
# [LibraryClasses.common.UEFI_DRIVER]
# [LibraryClasses.common.DXE_DRIVER]
# [LibraryClasses.common.UEFI_APPLICATION]
# [LibraryClasses.common.DXE_SMM_DRIVER]
# [LibraryClasses.common.SMM_CORE]
!ifdef $(DEBUG_ON_SERIAL_PORT)
  DebugLib|MdePkg/Library/BaseDebugLibSerialPort/BaseDebugLibSerialPort.inf
!else
  DebugLib|OvmfPkg/Library/PlatformDebugLibIoPort/PlatformDebugLibIoPort.inf
!endif
```

本例預設沒有定義 `DEBUG_ON_SERIAL_PORT`，因此主要使用的 Library 是 `PlatformDebugLibIoPort`（[原始碼](https://github.com/tianocore/edk2/tree/master/OvmfPkg/Library/PlatformDebugLibIoPort)）。
```
DebugLib|OvmfPkg/Library/PlatformDebugLibIoPort/PlatformDebugLibIoPort.inf
```

回顧一下，`DEBUG` 巨集展開後大致如下。
```
if (DebugPrintEnabled ()) {
  if (DebugPrintLevelEnabled (PrintLevel)) {
    DebugPrint (PrintLevel, ##__VA_ARGS__);
  }
}
```

來看 [DebugLib.c](https://github.com/tianocore/edk2/blob/master/OvmfPkg/Library/PlatformDebugLibIoPort/DebugLib.c) 如何實作 `DebugPrintEnabled`、`DebugPrintLevelEnabled` 和 `DebugPrint`。


`DEBUG` 巨集首先檢查 `DebugPrintEnabled` 的回傳值。這個函式會檢查 PCD `PcdDebugPropertyMask` 中的 `DEBUG_PROPERTY_DEBUG_PRINT_ENABLED` 位元是否已設為 1。
```
BOOLEAN
EFIAPI
DebugPrintEnabled (
  VOID
  )
{
  return (BOOLEAN) ((PcdGet8(PcdDebugPropertyMask) & DEBUG_PROPERTY_DEBUG_PRINT_ENABLED) != 0);
}
```
接著，`DebugPrintLevelEnabled` 函式會檢查傳入的 `ErrorLevel` 是否符合 PCD `PcdFixedDebugPrintErrorLevel` 的遮罩。
```
BOOLEAN
EFIAPI
DebugPrintLevelEnabled (
  IN  CONST UINTN        ErrorLevel
  )
{
  return (BOOLEAN) ((ErrorLevel & PcdGet32(PcdFixedDebugPrintErrorLevel)) != 0);
}
```

接下來才會執行 `DebugPrint` 函式。它會將工作交給 `DebugVPrint`。
```
VOID
EFIAPI
DebugPrint (
  IN  UINTN        ErrorLevel,
  IN  CONST CHAR8  *Format,
  ...
  )
{
  VA_LIST         Marker;

  VA_START (Marker, Format);
  DebugVPrint (ErrorLevel, Format, Marker);
  VA_END (Marker);
}
```

`DebugVPrint` 又會呼叫 `DebugPrintMarker`。
```
VOID
EFIAPI
DebugVPrint (
  IN  UINTN         ErrorLevel,
  IN  CONST CHAR8   *Format,
  IN  VA_LIST       VaListMarker
  )
{
  DebugPrintMarker (ErrorLevel, Format, VaListMarker, NULL);
}
```

`DebugPrintMarker` 是主要處理除錯輸出的函式。它會檢查傳入的 `ErrorLevel` 是否符合 `GetDebugPrintErrorLevel()` 回傳的遮罩，最後將除錯字串寫入 PCD `PcdDebugIoPort` 指定的 I/O Port。
```
VOID
DebugPrintMarker (
  IN  UINTN         ErrorLevel,
  IN  CONST CHAR8   *Format,
  IN  VA_LIST       VaListMarker,
  IN  BASE_LIST     BaseListMarker
  )
{
  CHAR8    Buffer[MAX_DEBUG_MESSAGE_LENGTH];
  UINTN    Length;

  //
  // If Format is NULL, then ASSERT().
  //
  ASSERT (Format != NULL);

  //
  // Check if the global mask disables this message or the device is inactive
  //
  if ((ErrorLevel & GetDebugPrintErrorLevel ()) == 0 ||
      !PlatformDebugLibIoPortFound ()) {
    return;
  }

  //
  // Convert the DEBUG() message to an ASCII String
  //
  if (BaseListMarker == NULL) {
    Length = AsciiVSPrint (Buffer, sizeof (Buffer), Format, VaListMarker);
  } else {
    Length = AsciiBSPrint (Buffer, sizeof (Buffer), Format, BaseListMarker);
  }

  //
  // Send the print string to the debug I/O port
  //
  IoWriteFifo8 (PcdGet16 (PcdDebugIoPort), Length, Buffer);
}
```

`GetDebugPrintErrorLevel()` 是 `DebugPrintErrorLevelLib` 提供的函式。本例的 `OvmfPkgX64.dsc` 為它指定了以下實作。
```
[LibraryClasses]
  ...
  DebugPrintErrorLevelLib|MdePkg/Library/BaseDebugPrintErrorLevelLib/BaseDebugPrintErrorLevelLib.inf
```
查看[原始碼](https://github.com/tianocore/edk2/blob/master/MdePkg/Library/BaseDebugPrintErrorLevelLib/BaseDebugPrintErrorLevelLib.c) 就會發現，這個實作只是去讀取另一個 PCD，也就是 `PcdDebugPrintErrorLevel`。
```
UINT32
EFIAPI
GetDebugPrintErrorLevel (
  VOID
  )
{
  //
  // Retrieve the current debug print error level mask from PcdDebugPrintErrorLevel.
  //
  return PcdGet32 (PcdDebugPrintErrorLevel);
}
```

## 小結
在本例選用的實作中，`DEBUG (( ErrorLevel, String, ... ))` 依序執行以下步驟。
- 檢查 `PcdDebugPropertyMask` 是否已設定 `DEBUG_PROPERTY_DEBUG_PRINT_ENABLED` 位元。
- 檢查傳入的 `ErrorLevel` 是否符合 `PcdFixedDebugPrintErrorLevel` 的遮罩。
- 檢查傳入的 `ErrorLevel` 是否符合 `PcdDebugPrintErrorLevel` 的遮罩。
- 將格式化後的字串寫入 `PcdDebugIoPort` 指定的 I/O Port。



# 檢查 `PcdDebugPropertyMask` 是否已設定 `DEBUG_PROPERTY_DEBUG_PRINT_ENABLED` 位元

在 [OvmfPkgX64.dsc](https://github.com/tianocore/edk2/blob/master/OvmfPkg/OvmfPkgX64.dsc) 裡，PcdDebugPropertyMask 的設定如下。
```
[PcdsFixedAtBuild]
!if $(SOURCE_DEBUG_ENABLE) == TRUE
  gEfiMdePkgTokenSpaceGuid.PcdDebugPropertyMask|0x17
!else
  gEfiMdePkgTokenSpaceGuid.PcdDebugPropertyMask|0x2F
!endif
```
針對 Shell，這份 DSC 還會另外覆寫此 PCD。
```
[Components]
  ShellPkg/Application/Shell/Shell.inf {
    ...
    <PcdsFixedAtBuild>
    ...
    gEfiMdePkgTokenSpaceGuid.PcdDebugPropertyMask|0xFF
  }
```

各位元的定義可在 [MdePkg.dec](https://github.com/tianocore/edk2/blob/master/MdePkg/MdePkg.dec) 找到。
```
## The mask is used to control DebugLib behavior.<BR><BR>
#  BIT0 - Enable Debug Assert.<BR>
#  BIT1 - Enable Debug Print.<BR>
#  BIT2 - Enable Debug Code.<BR>
#  BIT3 - Enable Clear Memory.<BR>
#  BIT4 - Enable BreakPoint as ASSERT.<BR>
#  BIT5 - Enable DeadLoop as ASSERT.<BR>
# @Prompt Debug Property.
# @Expression  0x80000002 | (gEfiMdePkgTokenSpaceGuid.PcdDebugPropertyMask & 0xC0) == 0
gEfiMdePkgTokenSpaceGuid.PcdDebugPropertyMask|0|UINT8|0x00000005
```
依照 `SOURCE_DEBUG_ENABLE` 的值，啟用的功能如下。
- TRUE 時啟用 Debug Assert、Debug Print 和 Debug Code，觸發 ASSERT 時執行 BreakPoint。
- FALSE 時啟用 Debug Assert、Debug Print、Debug Code 和 Clear Memory，觸發 ASSERT 時進入 DeadLoop。

`DEBUG` 巨集會檢查這個 PCD 的 `DEBUG_PROPERTY_DEBUG_PRINT_ENABLED` 位元，定義見 [DebugLib.h](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Library/DebugLib.h)。
```
//
// Declare bits for PcdDebugPropertyMask
//
#define DEBUG_PROPERTY_DEBUG_ASSERT_ENABLED       0x01
#define DEBUG_PROPERTY_DEBUG_PRINT_ENABLED        0x02
#define DEBUG_PROPERTY_DEBUG_CODE_ENABLED         0x04
#define DEBUG_PROPERTY_CLEAR_MEMORY_ENABLED       0x08
#define DEBUG_PROPERTY_ASSERT_BREAKPOINT_ENABLED  0x10
#define DEBUG_PROPERTY_ASSERT_DEADLOOP_ENABLED    0x20
```

從以上設定可以看出，無論 `SOURCE_DEBUG_ENABLE` 的值為何，這項檢查的結果都會是 TRUE。

# 檢查傳入的 `ErrorLevel` 是否符合 `PcdFixedDebugPrintErrorLevel` 的遮罩

這個 PCD 宣告於 [MdePkg.dec](https://github.com/tianocore/edk2/blob/master/MdePkg/MdePkg.dec)。
```
[PcdsFixedAtBuild]
  gEfiMdePkgTokenSpaceGuid.PcdFixedDebugPrintErrorLevel|0xFFFFFFFF|UINT32|0x30001016
```

OVMF 的 DSC 檔案沒有覆寫這個 PCD，因此宣告時的預設值就是最後採用的值。`0xFFFFFFFF` 表示 `DEBUG` 訊息無論屬於哪個 `EFI_D_*` 等級，都符合這個遮罩。


# 檢查傳入的 `ErrorLevel` 是否符合 `PcdDebugPrintErrorLevel` 的遮罩

這個 PCD 宣告於 [MdePkg.dec](https://github.com/tianocore/edk2/blob/master/MdePkg/MdePkg.dec)。
```
[PcdsFixedAtBuild]
  gEfiMdePkgTokenSpaceGuid.PcdDebugPrintErrorLevel|0x80000000|UINT32|0x00000006
```

`MdePkg.dec` 與 `MdePkg.dsc` 中的預設值都是 `0x80000000`，可對照 [MdePkg.dsc](https://github.com/tianocore/edk2/blob/master/MdePkg/MdePkg.dsc)。
```
[PcdsFixedAtBuild]
  gEfiMdePkgTokenSpaceGuid.PcdDebugPrintErrorLevel|0x80000000
```
`0x80000000` 代表只印出錯誤訊息（`EFI_D_ERROR`）。ErrorLevel 各位元的定義同樣可在 [DebugLib.h](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Library/DebugLib.h) 找到。


不過，編譯 OVMF 時使用的主要 DSC 檔案是 `OvmfPkgX64.dsc`（[原始碼](https://github.com/tianocore/edk2/blob/master/OvmfPkg/OvmfPkgX64.dsc)）。這份 DSC 會覆寫 `PcdDebugPrintErrorLevel` 的值。
```
[PcdsFixedAtBuild]
  gEfiMdePkgTokenSpaceGuid.PcdDebugPrintErrorLevel|0x8000004F
```
`0x8000004F` 相當於 `EFI_D_ERROR | EFI_D_INFO | EFI_D_FS | EFI_D_LOAD | EFI_D_WARN | EFI_D_INIT`。

因此，即使已啟用 DEBUG 輸出，也只有上述類別的訊息會印出來。


# 將格式化後的字串寫入 `PcdDebugIoPort` 指定的 I/O Port

`PcdDebugIoPort` 定義於 [OvmfPkg.dec](https://github.com/tianocore/edk2/blob/master/OvmfPkg/OvmfPkg.dec)。
```
[PcdsFixedAtBuild]
  gUefiOvmfPkgTokenSpaceGuid.PcdDebugIoPort|0x402|UINT16|4
```

這個 PCD 決定 `PlatformDebugLibIoPort` 要將除錯訊息寫入哪個 I/O Port。

# 實際測試

要看到本例的除錯訊息，得先用 DEBUG 模式重新編譯 OVMF。

請執行以下指令。
```
build --platform=OvmfPkg/OvmfPkgX64.dsc --arch=X64 --buildtarget=DEBUG --tagname=GCC5
```
建置結果位於下列目錄。
```
Build/OvmfX64/DEBUG_GCC5
```

接下來用這些參數啟動 QEMU。
```
qemu-system-x86_64 \
  -drive if=pflash,format=raw,readonly,file=Build/OvmfX64/DEBUG_GCC5/FV/OVMF.fd \
  -drive format=raw,file=fat:rw:~/UEFI_disk \
  -net none \
  -nographic \
  -global isa-debugcon.iobase=0x402 \
  -debugcon file:debug.log
```

這會建立 `debug.log` 檔案，記錄 OVMF 透過 `DEBUG` 輸出的所有訊息。每次執行這條指令都會重新建立檔案。

可以在另一個終端機視窗中執行以下指令。
```
tail -f debug.log
```
這樣就能即時查看檔案新增的內容。

本課目錄也附上了這次產生的 `debug.log`。


# 將記錄檔中的 GUID 換成名稱

開啟 `debug.log`，會看到大量 GUID。
```
$ head debug.log
SecCoreStartupWithStack(0xFFFCC000, 0x820000)
Register PPI Notify: DCD0BE23-9586-40F4-B643-06522CED4EDE
Install PPI: 8C8CE578-8A3D-4F1C-9935-896185C32DD3
Install PPI: 5473C07A-3DCB-4DCA-BD6F-1E9689E7349A
The 0th FV start address is 0x00000820000, size is 0x000E0000, handle is 0x820000
Register PPI Notify: 49EDB1C1-BF21-4761-BB12-EB0031AABB39
Register PPI Notify: EA7CA24B-DED5-4DAD-A389-BF827E8F9B38
Install PPI: B9E0ABFE-5979-4914-977F-6DEE78C278A6
Install PPI: DBE23AA9-A345-4B97-85B6-B226F1617389
DiscoverPeimsAndOrderWithApriori(): Found 0x7 PEI FFS files in the 0th FV
```
如果能將它們換成有意義的名稱，讀起來就輕鬆多了。

好在 edk2 建置系統會產生一個檔案，列出用到的 GUID 及對應名稱。
```
$ head Build/OvmfX64/DEBUG_GCC5/FV/Guid.xref
8c1a6b71-0c4b-4497-aaad-07404edf142c PCDLesson
1BA0062E-C779-4582-8566-336AE8F78F09 ResetVector
df1ccef6-f301-4a63-9661-fc6030dcc880 SecMain
52C05B14-0B98-496c-BC3B-04B50211D680 PeiCore
9B3ADA4F-AE56-4c24-8DEA-F03B7558AE50 PcdPeim
A3610442-E69F-4DF3-82CA-2360C4031A23 ReportStatusCodeRouterPei
9D225237-FA01-464C-A949-BAABC02D31D0 StatusCodeHandlerPei
86D70125-BAA3-4296-A62F-602BEBBB9081 DxeIpl
222c386d-5abc-4fb4-b124-fbb82488acf4 PlatformPei
89E549B0-7CFE-449d-9BA3-10D8B2312D71 S3Resume2Pei
```

來寫一支 Python 程式，剖析這個檔案並建立 `GUID:NAME` 對照表，再將 `debug.log` 裡查得到的 GUID 換成對應名稱，最後把結果寫入 `debug_parsed.log`。
```
from shutil import copyfile

GUIDS_FILE_PATH = "Build/OvmfX64/DEBUG_GCC5/FV/Guid.xref"
EXTRA_GUIDS_FILE_PATH = "Guid_extra.xref"
LOG_IN_FILE_PATH = "debug.log"
LOG_OUT_FILE_PATH = "debug_parsed.log"

guids = {}

with open(GUIDS_FILE_PATH) as p:
    for line in p:
        l = line.split(" ")
        if len(l)==2:
            guids[l[0].upper()] = l[1][:-1]

if EXTRA_GUIDS_FILE_PATH:
    with open(EXTRA_GUIDS_FILE_PATH) as p:
        for line in p:
            l = line.split(" ")
            if len(l)==2:
                guids[l[0].upper()] = l[1][:-1]

copyfile(LOG_IN_FILE_PATH, LOG_OUT_FILE_PATH)

f = open(LOG_OUT_FILE_PATH, 'r')
filedata = f.read()
f.close()

for key,val in guids.items():
    filedata = filedata.replace(key, val)

f = open(LOG_OUT_FILE_PATH, 'w')
f.write(filedata)
f.close()
```
我還加了一項功能，可以透過 `GUID:NAME` 格式的額外對照檔補充資料。用 `EXTRA_GUIDS_FILE_PATH` 變數指定檔案路徑即可。當主要的 `Guid.xref` 沒有收錄某些 GUID 時，這個功能就派得上用場。

把指令稿放進 edk2 目錄，再用 `python` 或 `python3` 執行。
```
$ python replace_guids.py
```

現在開啟產生的 `debug_parsed.log`。
```
$ head debug_parsed.log
SecCoreStartupWithStack(0xFFFCC000, 0x820000)
Register PPI Notify: gEfiPeiSecurity2PpiGuid
Install PPI: gEfiFirmwareFileSystem2Guid
Install PPI: gEfiFirmwareFileSystem3Guid
The 0th FV start address is 0x00000820000, size is 0x000E0000, handle is 0x820000
Register PPI Notify: gEfiPeiFirmwareVolumeInfoPpiGuid
Register PPI Notify: gEfiPeiFirmwareVolumeInfo2PpiGuid
Install PPI: gEfiPeiLoadFilePpiGuid
Install PPI: gEfiTemporaryRamSupportPpiGuid
DiscoverPeimsAndOrderWithApriori(): Found 0x7 PEI FFS files in the 0th FV
```

這下好讀多了！

最後再修改 Python 指令稿，讓它更容易用在其他情境。把原先寫在指令稿裡的設定改由命令列參數傳入，並將直接修改原記錄檔設為預設行為。
```
from argparse import ArgumentParser

parser = ArgumentParser(description="Convert GUIDs to text identifiers in UEFI firmware boot log")
parser.add_argument('-g', '--guids', help="Guid.xref file location", required=True)
parser.add_argument('-e', '--guids_extra', help="additional Guid.xref file location")
parser.add_argument('-i', '--log_input', help="input log file location", required=True)
parser.add_argument('-o', '--log_output', help="output log file location (by default input file is changed in place)")
args = parser.parse_args()

GUIDS_FILE_PATH = args.guids
EXTRA_GUIDS_FILE_PATH = args.guids_extra

LOG_IN_FILE_PATH = args.log_input
if args.log_output:
    LOG_OUT_FILE_PATH = args.log_output
else:
    LOG_OUT_FILE_PATH = args.log_input

...

if LOG_IN_FILE_PATH != LOG_OUT_FILE_PATH:
    copyfile(LOG_IN_FILE_PATH, LOG_OUT_FILE_PATH)

...
```

新版指令稿的執行方式如下。
```
$ python replace_guids.py -g Build/OvmfX64/DEBUG_GCC5/FV/Guid.xref -e Guid_extra.xref -i debug.log -o debug_parsed.log
```

現在也有清楚的使用說明了。
```
$ python replace_guids.py --help
usage: replace_guids.py [-h] -g GUIDS [-e GUIDS_EXTRA] -i LOG_INPUT [-o LOG_OUTPUT]

Convert GUIDs to text identifiers in UEFI firmware boot log

optional arguments:
  -h, --help            show this help message and exit
  -g GUIDS, --guids GUIDS
                        Guid.xref file location
  -e GUIDS_EXTRA, --guids_extra GUIDS_EXTRA
                        additional Guid.xref file location
  -i LOG_INPUT, --log_input LOG_INPUT
                        input log file location
  -o LOG_OUTPUT, --log_output LOG_OUTPUT
                        output log file location (by default input file is changed in place)
```

# `DEBUG` 輸出的字串長度上限

本例的 `DEBUG` 實作限制了單次可輸出的字串長度。

[DebugLib.c](https://github.com/tianocore/edk2/blob/master/OvmfPkg/Library/PlatformDebugLibIoPort/DebugLib.c)
```
#define MAX_DEBUG_MESSAGE_LENGTH  0x100
```
如果字串太長，輸出就會被截斷，只保留開頭最多 `MAX_DEBUG_MESSAGE_LENGTH` 個字元。最容易察覺的現象是字串結尾的 `\n` 消失了，下一段文字直接接在同一行。

碰到這種情況，可以考慮提高長度上限。修改上述常數後，重新編譯 OVMF。
```
build --platform=OvmfPkg/OvmfPkgX64.dsc --arch=X64 --buildtarget=DEBUG --tagname=GCC5
```
