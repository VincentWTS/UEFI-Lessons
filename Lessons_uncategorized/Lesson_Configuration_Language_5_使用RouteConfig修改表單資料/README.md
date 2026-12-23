# UEFI Configuration Language 5｜使用 `EFI_HII_CONFIG_ROUTING_PROTOCOL.RouteConfig()` 函式修改表單資料

[回到課程目錄](../../README.md#課程目錄)

先前我們已用幾種方式呼叫 `EFI_HII_CONFIG_ROUTING_PROTOCOL.ExtractConfig()`，向 HII 子系統查詢資料，類似 HTTP GET 請求。現在來看如何送出變更設定的指令，類似 HTTP POST 請求。

這需要用到 `RouteConfig()` 函式，它由 `EFI_HII_CONFIG_ROUTING_PROTOCOL` 提供。
```
EFI_HII_CONFIG_ROUTING_PROTOCOL.RouteConfig()

Summary:
This function processes the results of processing forms and routes it to the appropriate handlers or storage.

Prototype:

typedef
EFI_STATUS
 (EFIAPI * EFI_HII_ROUTE_CONFIG ) (
 IN CONST EFI_HII_CONFIG_ROUTING_PROTOCOL *This,
 IN CONST EFI_STRING Configuration,
 OUT EFI_STRING *Progress
 );

Parameters:
This		Points to the EFI_HII_CONFIG_ROUTING_PROTOCOL instance.
Configuration	A null-terminated string in <MultiConfigResp> format.
Progress	A pointer to a string filled in with the offset of the most recent ‘&’ before the first
		failing name / value pair (or the beginning of the string if the failure is in the first
		name / value pair) or the terminating NULL if all was successful.

Description:
This function routes the results of processing forms to the appropriate targets.
```

我們會在 `HIIConfig` 應用程式中加入兩種送出變更請求（route）的方式。
- 提供 `<ConfigStr>`。
- 提供 `<Guid> <Name> <Path> <Offset> <Width> <Value>` 這組引數。

```cpp
VOID Usage()
{
  Print(L"Usage:\n");
  ...
  Print(L"HIIConfig.efi route <ConfigStr>\n");
  Print(L"HIIConfig.efi route <Guid> <Name> <Path> <Offset> <Width> <Value>\n");
}
```
這和先前為 `extract` 指令加入的介面類似。

# `HIIConfig.efi route <ConfigStr>`

以下程式碼實作了 `HIIConfig.efi route <ConfigStr>` 的功能。
```cpp
EFI_STRING Request;
EFI_STRING Progress;
EFI_STRING Result;
if (!StrCmp(Argv[1], L"dump")) {
  ...
} else if (!StrCmp(Argv[1], L"extract")) {
  ...
} else if (!StrCmp(Argv[1], L"route")) {
  if (Argc == 3) {
    Request = Argv[2];
  } else {
    Print(L"Error! Wrong arguments\n");
    Usage();
    return EFI_INVALID_PARAMETER;
  }
  Print(L"Request: %s\n", Request);
  Status = gHiiConfigRouting->RouteConfig(gHiiConfigRouting,
                                          Request,
                                          &Progress);
  if (StrCmp(Progress, L'\0')) {
    Print(L"Part of string was unparsed: %s\n", Progress);
    if (StrCmp(Progress, Request)) {
      Print(L"IMPORTANT: part of the data was written!\n");
    }
  }
  if (EFI_ERROR(Status)) {
    Print(L"Error! RouteConfig returned %r\n", Status);
    return Status;
  }
  FreePool(Result);
} else {
  Print(L"Error! Wrong arguments\n");
  Usage();
  return EFI_INVALID_PARAMETER;
}
```

程式碼與處理 `HIIConfig.efi extract <ConfigStr>` 時相似，這次沒有要印出的回應字串。

同樣地，呼叫後要檢查 `Progress` 字串是否為空。對 `route` 來說，這一步格外重要。如果 `Progress` 不為空，且沒有指向原始 `Request` 字串的開頭，表示請求只處理了一部分。即使整個 `gHiiConfigRouting->RouteConfig` 呼叫傳回錯誤，部分資料仍可能已寫入 HII 子系統！遇到這種情況要提醒使用者。

用 `HIIFormCheckbox.efi` 表單測試應用程式。先在 Shell 載入它的 Driver。
```
FS0:\> load HIIFormCheckbox.efi
```

之前我們使用 Form Browser 檢查表單的實際資料。對於 `efivarstore`，直接在命令列執行 `dmpstore` 就能取得所需資料。
```
FS0:\> dmpstore -guid ef2acc91-7b50-4ab9-ab67-2b04f8bc135e
Variable NV+BS 'EF2ACC91-7B50-4AB9-AB67-2B04F8BC135E:CheckboxValue' DataSize = 0x01
  00000000: 01                                               *.*
```

試著用 `...&OFFSET=0000&WIDTH=0001&VALUE=00` 把值改成 0。設定標頭可從先前執行 `HIIConfig.efi extract ef2acc91-7b50-4ab9-ab67-2b04f8bc135e CheckboxValue VenHw(ef2acc91-7b50-4ab9-ab67-2b04f8bc135e)` 的輸出取得。完整的 route 指令如下。
```
FS0:\> HIIConfig.efi route GUID=91cc2aef507bb94aab672b04f8bc135e&NAME=0043006800650063006b0062006f007800560061006c00750065&PATH=0104140091cc2aef507bb94aab672b04f8bc135e7fff0400&OFFSET=0000&WIDTH=0001&VALUE=00

Request: GUID=91cc2aef507bb94aab672b04f8bc135e&NAME=0043006800650063006b0062006f007800560061006c00750065&PATH=0104140091cc2aef507bb94aab672b04f8bc135e7fff0400&OFFSET=0000&WIDTH=0001&VALUE=00
```

接著確認資料確實已變更。
```
FS0:\> dmpstore -guid ef2acc91-7b50-4ab9-ab67-2b04f8bc135e
Variable NV+BS 'EF2ACC91-7B50-4AB9-AB67-2B04F8BC135E:CheckboxValue' DataSize = 0x01
  00000000: 00                                               *.*
```

你也可以到 Form Browser 確認顯示的值已更新。

現在用 `...&OFFSET=0000&WIDTH=0001&VALUE=01` 把 Checkbox 設回原值。
```
FS0:\> HIIConfig.efi route GUID=91cc2aef507bb94aab672b04f8bc135e&NAME=0043006800650063006b0062006f007800560061006c00750065&PATH=0104140091cc2aef507bb94aab672b04f8bc135e7fff0400&OFFSET=0000&WIDTH=0001&VALUE=01

Request: GUID=91cc2aef507bb94aab672b04f8bc135e&NAME=0043006800650063006b0062006f007800560061006c00750065&PATH=0104140091cc2aef507bb94aab672b04f8bc135e7fff0400&OFFSET=0000&WIDTH=0001&VALUE=01

FS0:\> dmpstore -guid ef2acc91-7b50-4ab9-ab67-2b04f8bc135e
Variable NV+BS 'EF2ACC91-7B50-4AB9-AB67-2B04F8BC135E:CheckboxValue' DataSize = 0x01
  00000000: 01                                               *.*
```

# `HIIConfig.efi route <Guid> <Name> <Path> <Offset> <Width> <Value>`

最後，讓 `route` 指令也能接受易讀格式的引數。
```
HIIConfig.efi route <Guid> <Name> <Path> <Offset> <Width> <Value>
```

程式碼需要做以下修改。
```cpp
EFI_STRING Request;
EFI_STRING Progress;
EFI_STRING Result;
if (!StrCmp(Argv[1], L"dump")) {
  ...
} else if (!StrCmp(Argv[1], L"extract")) {
  ...
} else if (!StrCmp(Argv[1], L"route")) {
  if (Argc == 3) {
    Request = Argv[2];
  } else if (Argc == 8) {                                                  // <---- HIIConfig.efi route <Guid> <Name> <Path> <Offset> <Width> <Value>
    Status = CreateCfgHeader(Argv[2], Argv[3], Argv[4], &Request);
    if (EFI_ERROR(Status)) {
      return Status;
    }
    EFI_STRING OffsetStr = Argv[5];
    EFI_STRING WidthStr = Argv[6];
    EFI_STRING ValueStr = Argv[7];
    UINTN Size = (StrLen(Request) + StrLen(L"&OFFSET=") + StrLen(OffsetStr) + StrLen(L"&WIDTH=") + StrLen(WidthStr) +
                  StrLen(L"&VALUE=") + StrLen(ValueStr) + 1) * sizeof(CHAR16);
    EFI_STRING TempRequest = AllocateZeroPool(Size);
    UnicodeSPrint(TempRequest, Size, L"%s&OFFSET=%s&WIDTH=%s&VALUE=%s", Request, OffsetStr, WidthStr, ValueStr);
    FreePool(Request);
    Request = TempRequest;
  } else {
    Print(L"Error! Wrong arguments\n");
    Usage();
    return EFI_INVALID_PARAMETER;
  }
  Print(L"Request: %s\n", Request);
  Status = gHiiConfigRouting->RouteConfig(gHiiConfigRouting,
                                          Request,
                                          &Progress);
  if (StrCmp(Progress, L'\0')) {
    Print(L"Part of string was unparsed: %s\n", Progress);
    if (StrCmp(Progress, Request)) {
      Print(L"IMPORTANT: part of the data was written!\n");
    }
  }
  if (Argc == 8) {                                                        // <----- don't forget to free Request if it was allocated dynamically
    FreePool(Request);
  }
  if (EFI_ERROR(Status)) {
    Print(L"Error! RouteConfig returned %r\n", Status);
    return Status;
  }
  FreePool(Result);
} else {
  Print(L"Error! Wrong arguments\n");
  Usage();
  return EFI_INVALID_PARAMETER;
}
```
和 `extract` 的做法一樣，先用 `CreateCfgHeader` 建立設定標頭，再呼叫 `UnicodeSPrint` 附加其他元素。這次 Request 字串是動態配置的，最後要釋放。由於 `Progress` 指向 `Request` 中的某個位置，必須等到檢查完 `Progress` 的錯誤資訊才能釋放。

以下是新功能的測試。
```
FS0:\> load HIIFormCheckbox.efi
Image 'FS0:\HIIFormCheckbox.efi' loaded at 6877000 - Success
FS0:\> dmpstore -guid ef2acc91-7b50-4ab9-ab67-2b04f8bc135e
Variable NV+BS 'EF2ACC91-7B50-4AB9-AB67-2B04F8BC135E:CheckboxValue' DataSize = 0x01
  00000000: 01                                               *.*

FS0:\> HIIConfig.efi route ef2acc91-7b50-4ab9-ab67-2b04f8bc135e CheckboxValue VenHw(ef2acc91-7b50-4ab9-ab67-2b04f8bc135e) 0 1 0
Request: GUID=91cc2aef507bb94aab672b04f8bc135e&NAME=0043006800650063006b0062006f007800560061006c00750065&PATH=0104140091cc2aef507bb94aab672b04f8bc135e7fff0400&OFFSET=0&WIDTH=1&VALUE=0

FS0:\> dmpstore -guid ef2acc91-7b50-4ab9-ab67-2b04f8bc135e
Variable NV+BS 'EF2ACC91-7B50-4AB9-AB67-2B04F8BC135E:CheckboxValue' DataSize = 0x01
  00000000: 00                                               *.*

FS0:\> HIIConfig.efi route ef2acc91-7b50-4ab9-ab67-2b04f8bc135e CheckboxValue VenHw(ef2acc91-7b50-4ab9-ab67-2b04f8bc135e) 0 1 1
Request: GUID=91cc2aef507bb94aab672b04f8bc135e&NAME=0043006800650063006b0062006f007800560061006c00750065&PATH=0104140091cc2aef507bb94aab672b04f8bc135e7fff0400&OFFSET=0&WIDTH=1&VALUE=1

FS0:\> dmpstore -guid ef2acc91-7b50-4ab9-ab67-2b04f8bc135e
Variable NV+BS 'EF2ACC91-7B50-4AB9-AB67-2B04F8BC135E:CheckboxValue' DataSize = 0x01
  00000000: 01                                               *.*

```

你也可以對 `HIIFormDataElements.efi` 表單的儲存區送出 route 請求。請留意以下幾點。
- 和 `extract` 一樣，OFFSET/WIDTH 不必對齊元素邊界。
- 注意 `VALUE=` 字串中的位元組順序與實際表單元素相反。因此傳入字串元素的資料時要反向排列（即 `VALUE=<o><l><l><e><H>`）。
- 呼叫 `RouteConfig()` 變更元素時，部分 VFR 限制可能不會生效。例如 Numeric 元素即使設定了以下 `minimum` 和 `maximum` 屬性，
```
numeric
  ...
  minimum = 0,
  maximum = 10,
  ...
endnumric
```
仍可能寫入超出限制的值。


