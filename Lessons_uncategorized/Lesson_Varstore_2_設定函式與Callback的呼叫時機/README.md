# Varstore 2｜建立使用 `Buffer Storage` 的 Driver（二）探討 `ExtractConfig`、`RouteConfig` 與 `Callback` 的呼叫時機與方式

[回到課程目錄](../../README.md#課程目錄)

這一課要觀察 Driver 的 `ExtractConfig`、`RouteConfig` 和 `Callback` 函式何時會被呼叫，以及會收到哪些引數。

# 加入對 `DEBUG(( ... ))` 敘述的支援

在這些函式中使用 `Print` 印出除錯資訊會干擾 Form Browser 的畫面，所以我們改用 `DEBUG (( ... ))`，直接將訊息寫入紀錄檔。

先在 `UefiLessonsPkg/UefiLessonsPkg.dsc` 做以下修改。
```
  [LibraryClasses]
    ...
-   DebugLib|MdePkg/Library/UefiDebugLibConOut/UefiDebugLibConOut.inf
+   DebugLib|OvmfPkg/Library/PlatformDebugLibIoPort/PlatformDebugLibIoPort.inf
+   IoLib|MdePkg/Library/BaseIoLibIntrinsic/BaseIoLibIntrinsicSev.inf

+ [PcdsFixedAtBuild]
+   gEfiMdePkgTokenSpaceGuid.PcdDebugPropertyMask|0xFF
+   gEfiMdePkgTokenSpaceGuid.PcdFixedDebugPrintErrorLevel|0xFFFFFFFF
+   gEfiMdePkgTokenSpaceGuid.PcdDebugPrintErrorLevel|0x8000004F
```

還記得設定字串可能很長嗎？你可能需要在 [https://github.com/tianocore/edk2/blob/master/OvmfPkg/Library/PlatformDebugLibIoPort/DebugLib.c](https://github.com/tianocore/edk2/blob/master/OvmfPkg/Library/PlatformDebugLibIoPort/DebugLib.c) 加大除錯輸出的緩衝區。
```
- #define MAX_DEBUG_MESSAGE_LENGTH  0x200
+ #define MAX_DEBUG_MESSAGE_LENGTH  0x2000
```

# 觀察 `ExtractConfig`、`RouteConfig` 和 `Callback` 的行為

先為這些函式寫一版暫時的實作，只印出收到的設定請求。

`ExtractConfig` 和 `RouteConfig` 需要多做一點處理。依照 API 的要求，若有未處理的輸入，就必須透過 `EFI_STRING *Progress` 反映出來。此外還要檢查傳入的指標是否為 `NULL`，避免透過 `NULL` 指標寫入資料。

依照這些要求，先寫出以下測試用的 Protocol 函式。
```cpp
STATIC
EFI_STATUS
EFIAPI
ExtractConfig (
  IN CONST  EFI_HII_CONFIG_ACCESS_PROTOCOL  *This,
  IN CONST  EFI_STRING                      Request,
  OUT       EFI_STRING                      *Progress,
  OUT       EFI_STRING                      *Results
)
{
  DEBUG ((EFI_D_INFO, "ExtractConfig: Request=%s\n", Request));

  if (Progress == NULL || Results == NULL) {
    return EFI_INVALID_PARAMETER;
  }

  *Progress = Request;

  return EFI_UNSUPPORTED;
}

STATIC
EFI_STATUS
EFIAPI
RouteConfig (
  IN CONST  EFI_HII_CONFIG_ACCESS_PROTOCOL  *This,
  IN CONST  EFI_STRING                      Configuration,
  OUT       EFI_STRING                      *Progress
)
{
  DEBUG ((EFI_D_INFO, "RouteConfig: Configuration=%s\n", Configuration));

  if (Configuration == NULL || Progress == NULL) {
    return EFI_INVALID_PARAMETER;
  }

  *Progress = Configuration;

  return EFI_UNSUPPORTED;
}

STATIC
EFI_STATUS
EFIAPI
Callback (
  IN     CONST EFI_HII_CONFIG_ACCESS_PROTOCOL   *This,
  IN     EFI_BROWSER_ACTION                     Action,
  IN     EFI_QUESTION_ID                        QuestionId,
  IN     UINT8                                  Type,
  IN OUT EFI_IFR_TYPE_VALUE                     *Value,
  OUT    EFI_BROWSER_ACTION_REQUEST             *ActionRequest
  )
{
  DEBUG ((EFI_D_INFO, "Callback\n"));

  return EFI_UNSUPPORTED;
}
```

建置並測試應用程式。

要取得除錯紀錄，執行 QEMU 時需帶入 `debugcon` 相關引數。
```
qemu-system-x86_64 \
  -drive if=pflash,format=raw,readonly,file=Build/OvmfX64/DEBUG_GCC5/FV/OVMF.fd \
  -drive format=raw,file=fat:rw:~/UEFI_disk \
  -net none \
  -vnc :1 \
  -global isa-debugcon.iobase=0x402 \
  -debugcon file:debug.log
```
除錯輸出會寫入 `debug.log` 檔案。

也可以直接使用 `run_gdb_ovmf.sh` 腳本的第一階段。它透過 `tmux` 在一個窗格執行 QEMU，另一個窗格執行 `tail -f debug.log`。
```
./scripts/run_gdb_ovmf.sh -1
```

等 UEFI Shell 啟動後載入 Driver。
```
FS0:\> load HIIFormDataElementsVarstore.efi
```

離開 Shell，進入 Form Browser。開啟 Driver 的表單時，會看到以下輸出。
```
ExtractConfig: Request=GUID=927580373a731b4f9557f22af743e8c2&NAME=0046006f0072006d0044006100740061&PATH=01041400641982fbb4ac7b439fe666aa7ad7c5d87fff0400&OFFSET=0&WIDTH=0024
```
整理後如下。
```
GUID=927580373a731b4f9557f22af743e8c2
NAME=0046006f0072006d0044006100740061
PATH=01041400641982fbb4ac7b439fe666aa7ad7c5d87fff0400
OFFSET=0
WIDTH=0024
```
在 `ExtractConfig` 收到的設定字串中，Form Browser 用一組 `OFFSET=/WIDTH=` 請求整個儲存區。Driver 透過輸出參數 `EFI_STRING* Progress` 和傳回碼（`EFI_UNSUPPORTED`）表示沒有解析這個請求，因此 Form Browser 使用 VFR 中的預設值填入表單。

![1](1.png?raw=true "1")

現在取消勾選 Checkbox 並送出表單。紀錄檔中會出現以下字串。
```
RouteConfig: Configuration=GUID=927580373a731b4f9557f22af743e8c2&NAME=0046006f0072006d0044006100740061&PATH=01041400641982fbb4ac7b439fe666aa7ad7c5d87fff0400&OFFSET=0000&WIDTH=0001&VALUE=00&OFFSET=0001&WIDTH=0002&VALUE=0007&OFFSET=0003&WIDTH=0014&VALUE=00660065006400200067006e0069007200740053&OFFSET=0019&WIDTH=0004&VALUE=160507e5&OFFSET=001d&WIDTH=0003&VALUE=213717&OFFSET=0020&WIDTH=0001&VALUE=55&OFFSET=0021&WIDTH=0003&VALUE=0a0b0c
```
整理後如下。
```
GUID=927580373a731b4f9557f22af743e8c2
NAME=0046006f0072006d0044006100740061
PATH=01041400641982fbb4ac7b439fe666aa7ad7c5d87fff0400
OFFSET=0000 WIDTH=0001 VALUE=00
OFFSET=0001 WIDTH=0002 VALUE=0007
OFFSET=0003 WIDTH=0014 VALUE=00660065006400200067006e0069007200740053
OFFSET=0019 WIDTH=0004 VALUE=160507e5
OFFSET=001d WIDTH=0003 VALUE=213717
OFFSET=0020 WIDTH=0001 VALUE=55
OFFSET=0021 WIDTH=0003 VALUE=0a0b0c
```
這次 Form Browser 在 `RouteConfig` 的引數中提供所有表單元素的值。我們再次透過 `EFI_STRING* Progress` 和傳回碼（`EFI_UNSUPPORTED`）表示沒有解析請求。這時 Form Browser 會顯示表單送出失敗。

![2](2.png?raw=true "2")

雖然現在知道 Form Browser 實際送出的請求長什麼樣子，仍不能完全依賴這種行為，因為下一版 EDK II 就可能改變。其他 Form Browser 或 `HIIConfig.efi` 之類的應用程式也可能在請求中使用任意的 `OFFSET=/WIDTH=` 組合。因此 Driver 必須能處理所有可能的 `OFFSET=/WIDTH=` 組合。

最後看看 `EFI_HII_CONFIG_ROUTING_PROTOCOL.ExportConfig()` 函式發出的請求。可以執行 `HIIConfig.efi` 應用程式並指定 `dump` 引數來觸發它。
```
FS0:\> HIIConfig.efi dump
```
Shell 不會顯示與我們的表單有關的輸出，但除錯紀錄中會出現以下訊息。
```
ExtractConfig: Request=<null string>
ExtractConfig: Request=GUID=927580373a731b4f9557f22af743e8c2&NAME=0046006f0072006d0044006100740061&PATH=01041400641982fbb4ac7b439fe666aa7ad7c5d87fff0400&OFFSET=0000&WIDTH=0001&OFFSET=0001&WIDTH=0002&OFFSET=0003&WIDTH=0014&OFFSET=0019&WIDTH=0004&OFFSET=001d&WIDTH=0003&OFFSET=0020&WIDTH=0001&OFFSET=0021&WIDTH=0003
```
可以看到，`ExportConfig()` 先試著呼叫 `ExtractConfig()`，以 `NULL` 取代設定請求字串。若請求失敗（目前所有請求都會失敗），就檢查 HII Database 中的 IFR 程式碼，再次呼叫 `ExtractConfig()`，這次的請求包含所有表單元素的 `OFFSET=/WIDTH=` 配對。
```
GUID=927580373a731b4f9557f22af743e8c2
NAME=0046006f0072006d0044006100740061
PATH=01041400641982fbb4ac7b439fe666aa7ad7c5d87fff0400
OFFSET=0000 WIDTH=0001
OFFSET=0001 WIDTH=0002
OFFSET=0003 WIDTH=0014
OFFSET=0019 WIDTH=0004
OFFSET=001d WIDTH=0003
OFFSET=0020 WIDTH=0001
OFFSET=0021 WIDTH=0003
```
想進一步了解，可以查看 `EFI_HII_CONFIG_ROUTING_PROTOCOL.ExportConfig()` 函式的實作，位置在 [https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/HiiDatabaseDxe/ConfigRouting.c](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/HiiDatabaseDxe/ConfigRouting.c)。

最後要注意的是，以上所有測試都沒有呼叫 `Callback()` 函式。

