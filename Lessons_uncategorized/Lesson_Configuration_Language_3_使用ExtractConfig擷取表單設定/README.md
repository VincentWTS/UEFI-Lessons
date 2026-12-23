# UEFI Configuration Language 3｜透過 `EFI_HII_CONFIG_ROUTING_PROTOCOL.ExtractConfig()` 函式擷取個別表單元素的設定

[回到課程目錄](../../README.md#課程目錄)

`ExportConfig` 函式會列出整個 HII Database 目前的設定。即使整理過輸出格式，只想查一個設定值時仍然很不方便。

這時可以使用 `EFI_HII_CONFIG_ROUTING_PROTOCOL.ExtractConfig()` 函式。
```
EFI_HII_CONFIG_ROUTING_PROTOCOL.ExtractConfig()

Summary:
This function allows a caller to extract the current configuration for one or more named elements from one or more drivers.

Prototype:

typedef
EFI_STATUS
 (EFIAPI * EFI_HII_EXTRACT_CONFIG ) (
 IN CONST EFI_HII_CONFIG_ROUTING_PROTOCOL *This,
 IN CONST EFI_STRING Request,
 OUT EFI_STRING *Progress,
 OUT EFI_STRING *Results
 );

Parameters:
This		Points to the EFI_HII_CONFIG_ROUTING_PROTOCOL instance
Request		A null-terminated string in <MultiConfigRequest> format
Progress	On return, points to a character in the Request string. Points to the string’s null terminator if request was successful
		Points to the most recent ‘&’ before the first failing name / value pair (or the beginning of the string if the failure is in the first name / value pair)
		if the request was not successful
Results		A null-terminated string in <MultiConfigAltResp> format which has all values filled in for the names in the Request string

Description:
This function allows the caller to request the current configuration for one or more named elements from one or more drivers. The resulting string is in the standard HII configuration string format.
```

這一課要新增 3 種取得設定的方式。
- 提供完整的設定請求字串。
- 以易讀格式提供設定標頭的 GUID、NAME、PATH，取得對應儲存區的所有設定。
- 除了以易讀格式提供 GUID、NAME、PATH，再指定 OFFSET 和 WIDTH，取得對應儲存區的個別設定。

這一課的說明訊息會更新如下。
```cpp
VOID Usage()
{
  Print(L"Usage:\n");
  Print(L"HIIConfig.efi dump\n");
  Print(L"HIIConfig.efi extract <ConfigStr>\n");
  Print(L"HIIConfig.efi extract <Guid> <Name> <Path>\n");
  Print(L"HIIConfig.efi extract <Guid> <Name> <Path> <Offset> <Width>\n");
}
```

# `HIIConfig.efi extract <ConfigStr>`

先來寫 `HIIConfig.efi extract <ConfigStr>` 的處理程式。
```cpp
EFI_STRING Request;
EFI_STRING Progress;
EFI_STRING Result;
if (!StrCmp(Argv[1], L"dump")) {
  <...>
} else if (!StrCmp(Argv[1], L"extract")) {
  if (Argc == 3) {                                // <--- HIIConfig.efi extract <ConfigStr>
    Request = Argv[2];
  } else {
    Print(L"Error! Wrong arguments\n");
    Usage();
    return EFI_INVALID_PARAMETER;
  }
  Status = gHiiConfigRouting->ExtractConfig(gHiiConfigRouting,
                                            Request,
                                            &Progress,
                                            &Result);

  if (StrCmp(Progress, L'\0')) {
    Print(L"Part of string was unparsed %s\n", Progress);
  }
  if (EFI_ERROR(Status)) {
    Print(L"Error! ExtractConfig returned %r\n", Status);
    return Status;
  }
  Print(L"Response: ");
  PrintLongString(Result);
  Print(L"\n\n");
  PrintConfigString(Result);
  FreePool(Result);
}
```

`ExtractConfig` 會依序解析傳入的請求字串，可能只解析了其中一部分。因此呼叫後要檢查 `Progress`。若字串有未解析的部分，`Progress` 就會指出相應的位置。

結果會編碼成設定字串。先用 `PrintLongString` 印出長字串，再用 `PrintConfigString` 解析輸出。

最後要釋放 `Result` 字串，因為它是 `ExtractConfig` 在 Heap 上配置的。`Progress` 指向原本的請求字串，無須另行釋放。

測試時，先從 `dump` 指令的輸出擷取資料，組成請求字串。還記得開頭顯示的是 `MainFormState` 設定嗎？
```
FS0:\> HIIConfig.efi dump
Full configuration for the HII Database (Size = 42018):

GUID=1cc53572800cab4c87ac3b084a6304b1 (7235C51C-0C80-4CAB-87AC-3B084A6304B1)
NAME=004d00610069006e0046006f0072006d00530074006100740065 (MainFormState)
PATH=01041400dfc5dcd907405e4390988970935504b27fff0400 (VenHw(D9DCC5DF-4007-435E-9098-8970935504B2))
OFFSET=0000  WIDTH=0020  VALUE=00000000000000000000000000000000000000000000007400650073006e0055
55 00 6E 00 73 00 65 00 74 00 00 00 00 00 00 00  | U.n.s.e.t.......
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  | ................
OFFSET=0020  WIDTH=0004  VALUE=00000000
00 00 00 00                                      | ....

GUID=1cc53572800cab4c87ac3b084a6304b1 (7235C51C-0C80-4CAB-87AC-3B084A6304B1)
NAME=004d00610069006e0046006f0072006d00530074006100740065 (MainFormState)
PATH=01041400dfc5dcd907405e4390988970935504b27fff0400 (VenHw(D9DCC5DF-4007-435E-9098-8970935504B2))
ALTCFG=0000
OFFSET=0020  WIDTH=0004  VALUE=00000000
00 00 00 00                                      | ....

GUID=1cc53572800cab4c87ac3b084a6304b1 (7235C51C-0C80-4CAB-87AC-3B084A6304B1)
NAME=004d00610069006e0046006f0072006d00530074006100740065 (MainFormState)
PATH=01041400dfc5dcd907405e4390988970935504b27fff0400 (VenHw(D9DCC5DF-4007-435E-9098-8970935504B2))
ALTCFG=0001
OFFSET=0020  WIDTH=0004  VALUE=00000000
00 00 00 00                                      | ....

<...>
```

用這段輸出組成以下請求字串。
```
FS0:\> HIIConfig.efi extract GUID=1cc53572800cab4c87ac3b084a6304b1&NAME=004d00610069006e0046006f0072006d00530074006100740065&PATH=01041400dfc5dcd907405e4390988970935504b27fff0400

Response: GUID=1cc53572800cab4c87ac3b084a6304b1&NAME=004d00610069006e0046006f0072006d00530074006100740065&PATH=01041400dfc5dcd907405e4390988970935504b27fff0400&OFFSET=0000&WIDTH=0020&VALUE=00000000000000000000000000000000000000000000007400650073006e0055&OFFSET=0020&WIDTH=0004&VALUE=00000000&GUID=1cc53572800cab4c87ac3b084a6<...>


GUID=1cc53572800cab4c87ac3b084a6304b1 (7235C51C-0C80-4CAB-87AC-3B084A6304B1)
NAME=004d00610069006e0046006f0072006d00530074006100740065 (MainFormState)
PATH=01041400dfc5dcd907405e4390988970935504b27fff0400 (VenHw(D9DCC5DF-4007-435E-9098-8970935504B2))
OFFSET=0000  WIDTH=0020  VALUE=00000000000000000000000000000000000000000000007400650073006e0055
55 00 6E 00 73 00 65 00 74 00 00 00 00 00 00 00  | U.n.s.e.t.......
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  | ................
OFFSET=0020  WIDTH=0004  VALUE=00000000
00 00 00 00                                      | ....

GUID=1cc53572800cab4c87ac3b084a6304b1 (7235C51C-0C80-4CAB-87AC-3B084A6304B1)
NAME=004d00610069006e0046006f0072006d00530074006100740065 (MainFormState)
PATH=01041400dfc5dcd907405e4390988970935504b27fff0400 (VenHw(D9DCC5DF-4007-435E-9098-8970935504B2))
ALTCFG=0000
OFFSET=0020  WIDTH=0004  VALUE=00000000
00 00 00 00                                      | ....

FS0:\> c53572800cab4c87ac3b084a6304b1 (7235C51C-0C80-4CAB-87AC-3B084A6304B1)
NAME=004d00610069006e0046006f0072006d00530074006100740065 (MainFormState)
PATH=01041400dfc5dcd907405e4390988970935504b27fff0400 (VenHw(D9DCC5DF-4007-435E-9098-8970935504B2))
ALTCFG=0001
OFFSET=0020  WIDTH=0004  VALUE=00000000
00 00 00 00                                      | ....
```

可以看到，`MainFormState` 的內容和使用 `dump` 指令時相同，這次的結果字串只包含 `MainFormState`。

在深入探討各種設定請求之前，先為程式增加幾種更方便的呼叫方式。

# `HIIConfig.efi extract <Guid> <Name> <Path>`

我們通常知道的是標準格式的 `Guid`、`Name` 和 `DevicePath`，要手動轉成各自對應的設定字串格式並不容易。讓程式來做這件事吧。

這樣就能用類似下列的方式呼叫程式。
```
FS0:\> HIIConfig.efi extract 7235C51C-0C80-4CAB-87AC-3B084A6304B1 MainFormState VenHw(D9DCC5DF-4007-435E-9098-8970935504B2)
```

更新應用程式以支援這種呼叫方式。以下已標出修改處。
```cpp
EFI_STRING Request;
EFI_STRING Progress;
EFI_STRING Result;
if (!StrCmp(Argv[1], L"dump")) {
  <...>
} else if (!StrCmp(Argv[1], L"extract")) {
  if (Argc == 3) {
    Request = Argv[2];
  } else if (Argc == 5) {                                           // <--- HIIConfig.efi extract <Guid> <Name> <Path>
    Status = CreateCfgHeader(Argv[2], Argv[3], Argv[4], &Request);
    if (EFI_ERROR(Status)) {
      return Status;
    }
    Print(L"Request: %s\n", Request);
  } else {
    Print(L"Error! Wrong arguments\n");
    Usage();
    return EFI_INVALID_PARAMETER;
  }
  Status = gHiiConfigRouting->ExtractConfig(gHiiConfigRouting,
                                            Request,
                                            &Progress,
                                            &Result);

  if (StrCmp(Progress, L'\0')) {
    Print(L"Part of string was unparsed %s\n", Progress);
  }

  if (Argc == 5)                                                    // <--- if Request string was allocated on heap we need to free it
    FreePool(Request);

  if (EFI_ERROR(Status)) {
    Print(L"Error! ExtractConfig returned %r\n", Status);
    return Status;
  }
  Print(L"Response: ");
  PrintLongString(Result);
  Print(L"\n\n");
  PrintConfigString(Result);
  FreePool(Result);
}
```

這裡用自訂的 `CreateCfgHeader` 函式建立 `GUID=<Guid>&NAME=<Name>&PATH=<DevicePath>` 請求。它會呼叫 `HiiConstructConfigHdr` 函式，實作見 `HiiLib` 的 [https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Library/UefiHiiLib/HiiLib.c](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Library/UefiHiiLib/HiiLib.c)。
```cpp
/**
  Allocates and returns a Null-terminated Unicode <ConfigHdr> string using routing
  information that includes a GUID, an optional Unicode string name, and a device
  path.  The string returned is allocated with AllocatePool().  The caller is
  responsible for freeing the allocated string with FreePool().
  The format of a <ConfigHdr> is as follows:
    GUID=<HexCh>32&NAME=<Char>NameLength&PATH=<HexChar>DevicePathSize<Null>
  @param[in]  Guid          Pointer to an EFI_GUID that is the routing information
                            GUID.  Each of the 16 bytes in Guid is converted to
                            a 2 Unicode character hexadecimal string.  This is
                            an optional parameter that may be NULL.
  @param[in]  Name          Pointer to a Null-terminated Unicode string that is
                            the routing information NAME.  This is an optional
                            parameter that may be NULL.  Each 16-bit Unicode
                            character in Name is converted to a 4 character Unicode
                            hexadecimal string.
  @param[in]  DriverHandle  The driver handle which supports a Device Path Protocol
                            that is the routing information PATH.  Each byte of
                            the Device Path associated with DriverHandle is converted
                            to a 2 Unicode character hexadecimal string.
  @retval NULL   DriverHandle does not support the Device Path Protocol.
  @retval Other  A pointer to the Null-terminate Unicode <ConfigHdr> string
**/
EFI_STRING
EFIAPI
HiiConstructConfigHdr (
  IN CONST EFI_GUID  *Guid   OPTIONAL,
  IN CONST CHAR16    *Name   OPTIONAL,
  IN EFI_HANDLE      DriverHandle
  )
```

因為要使用 HII Library，記得將 `HiiLib` 加入 `[LibraryClasses]` 區段（`UefiLessonsPkg/HIIConfig/HIIConfig.inf`），並將 `#include <Library/HiiLib.h>` 加入 `UefiLessonsPkg/HIIConfig/HIIConfig.c`。

呼叫 `HiiConstructConfigHdr` 需要 GUID、Name 和 DriverHandle 三個參數。取得方式如下。
- 要取得 `Guid`，可以使用 `StrToGuid` 轉換函式。
- `Name` 可以直接從 `Argv` 取得。
- 要取得 `DriverHandle`，先建立 `EFI_DEVICE_PATH_PROTOCOL` 結構，做法是將引數傳給 `ConvertTextToDevicePath` 函式，再以這個 Device Path 呼叫 Boot Services 的 `LocateDevicePath`。
```
EFI_BOOT_SERVICES.LocateDevicePath()

Summary:
Locates the handle to a device on the device path that supports the specified protocol.

Prototype:

typedef
EFI_STATUS
(EFIAPI *EFI_LOCATE_DEVICE_PATH) (
 IN EFI_GUID *Protocol,
 IN OUT EFI_DEVICE_PATH_PROTOCOL **DevicePath,
 OUT EFI_HANDLE *Device
 );

Parameters:
Protocol 	The protocol to search for
DevicePath 	On input, a pointer to a pointer to the device path. On output, the device path pointer is modified to point to the remaining part of the
		device path—that is, when the function finds the closest handle, it splits the device path into two parts, stripping off the front part, and
		returning the remaining portion
Device 		A pointer to the returned device handle

Description:
The LocateDevicePath() function locates all devices on DevicePath that support Protocol and returns the handle to the device that is closest to DevicePath. DevicePath is advanced over the device path nodes that were matched.
```

`CreateCfgHeader` 的完整程式碼如下。
```cpp
EFI_STATUS CreateCfgHeader(EFI_STRING GuidStr, EFI_STRING NameStr, EFI_STRING DevicePathStr, EFI_STRING* Request)
{
  EFI_STATUS Status;
  EFI_GUID FormsetGuid;
  Status = StrToGuid(GuidStr, &FormsetGuid);
  if (Status != RETURN_SUCCESS) {
    Print(L"Error! Can't convert <FormsetGuid> argument to GUID\n");
    return EFI_INVALID_PARAMETER;
  }

  EFI_HANDLE DriverHandle = NULL;
  EFI_DEVICE_PATH_PROTOCOL* DevicePath = ConvertTextToDevicePath(DevicePathStr);

  Status = gBS->LocateDevicePath(&gEfiDevicePathProtocolGuid,
                                 &DevicePath,
                                 &DriverHandle
                                );
  FreePool(DevicePath);
  if (EFI_ERROR(Status) || (DriverHandle == NULL)) {
    Print(L"Error! Can't get DriverHandle\n");
    return EFI_INVALID_PARAMETER;
  }

  *Request = HiiConstructConfigHdr(&FormsetGuid, NameStr, DriverHandle);
  return EFI_SUCCESS;
}
```

建置並測試新指令。
```
FS0:\> HIIConfig.efi extract 7235C51C-0C80-4CAB-87AC-3B084A6304B1 MainFormState VenHw(D9DCC5DF-4007-435E-9098-8970935504B2)

Request: GUID=1cc53572800cab4c87ac3b084a6304b1&NAME=004d00610069006e0046006f0072006d00530074006100740065&PATH=01041400dfc5dcd907405e4390988970935504b27fff0400
Response: GUID=1cc53572800cab4c87ac3b084a6304b1&NAME=004d00610069006e0046006f0072006d00530074006100740065&PATH=01041400dfc5dcd907405e4390988970935504b27fff0400&OFFSET=0000&WIDTH=0020&VALUE=00000000000000000000000000000000000000000000007400650073006e0055&OFFSET=0020&WIDTH=0004&VALUE=00000000&GUID=1cc53572800cab4c87ac3b084a6<...>


GUID=1cc53572800cab4c87ac3b084a6304b1 (7235C51C-0C80-4CAB-87AC-3B084A6304B1)
NAME=004d00610069006e0046006f0072006d00530074006100740065 (MainFormState)
PATH=01041400dfc5dcd907405e4390988970935504b27fff0400 (VenHw(D9DCC5DF-4007-435E-9098-8970935504B2))
OFFSET=0000  WIDTH=0020  VALUE=00000000000000000000000000000000000000000000007400650073006e0055
55 00 6E 00 73 00 65 00 74 00 00 00 00 00 00 00  | U.n.s.e.t.......
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  | ................
OFFSET=0020  WIDTH=0004  VALUE=00000000
00 00 00 00                                      | ....

GUID=1cc53572800cab4c87ac3b084a6304b1 (7235C51C-0C80-4CAB-87AC-3B084A6304B1)
NAME=004d00610069006e0046006f0072006d00530074006100740065 (MainFormState)
PATH=01041400dfc5dcd907405e4390988970935504b27fff0400 (VenHw(D9DCC5DF-4007-435E-9098-8970935504B2))
ALTCFG=0000
OFFSET=0020  WIDTH=0004  VALUE=00000000
00 00 00 00                                      | ....

GUID=1cc53572800cab4c87ac3b084a6304b1 (7235C51C-0C80-4CAB-87AC-3B084A6304B1)
NAME=004d00610069006e0046006f0072006d00530074006100740065 (MainFormState)
PATH=01041400dfc5dcd907405e4390988970935504b27fff0400 (VenHw(D9DCC5DF-4007-435E-9098-8970935504B2))
ALTCFG=0001
OFFSET=0020  WIDTH=0004  VALUE=00000000
00 00 00 00                                      | ....
```

輸出和之前相同，表示程式運作正常。

# `HIIConfig.efi extract <Guid> <Name> <Path> <Offset> <Width>`

在請求中加上 `...&OFFSET=<Offset>&WIDTH=<Width>`，就能把回應範圍限縮到儲存區的特定部分。例如下列請求。
```
FS0:\> HIIConfig.efi extract GUID=1cc53572800cab4c87ac3b084a6304b1&NAME=004d00610069006e0046006f0072006d00530074006100740065&PATH=01041400dfc5dcd907405e4390988970935504b27fff0400&OFFSET=0000&WIDTH=0020
Response: GUID=1cc53572800cab4c87ac3b084a6304b1&NAME=004d00610069006e0046006f0072006d00530074006100740065&PATH=01041400dfc5dcd907405e4390988970935504b27fff0400&OFFSET=0000&WIDTH=0020&VALUE=00000000000000000000000000000000000000000000007400650073006e0055


GUID=1cc53572800cab4c87ac3b084a6304b1 (7235C51C-0C80-4CAB-87AC-3B084A6304B1)
NAME=004d00610069006e0046006f0072006d00530074006100740065 (MainFormState)
PATH=01041400dfc5dcd907405e4390988970935504b27fff0400 (VenHw(D9DCC5DF-4007-435E-9098-8970935504B2))
OFFSET=0000  WIDTH=0020  VALUE=00000000000000000000000000000000000000000000007400650073006e0055
55 00 6E 00 73 00 65 00 74 00 00 00 00 00 00 00  | U.n.s.e.t.......
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  | ................
```

同樣地，從一般格式的 Guid、Name、DevicePath 手動組成設定字串有點麻煩。我們再為 `extract` 指令增加一種呼叫方式。
```
HIIConfig.efi extract <Guid> <Name> <Path> <Offset> <Width>
```

為了簡化程式，這裡直接將 `<Offset>` 和 `<Width>` 引數放入請求，不做任何轉換。要重現上面的請求，引數就要這樣寫。
```
HIIConfig.efi extract 7235C51C-0C80-4CAB-87AC-3B084A6304B1 MainFormState VenHw(D9DCC5DF-4007-435E-9098-8970935504B2) 0000 0020
```
UEFI Configuration Language 允許省略前導零，所以也可以這樣寫。
```
HIIConfig.efi extract 7235C51C-0C80-4CAB-87AC-3B084A6304B1 MainFormState VenHw(D9DCC5DF-4007-435E-9098-8970935504B2) 0 20
```
換句話說，`<Offset>` 和 `<Width>` 要用十六進位表示，前面不要加上 `0x`。

更新程式碼以處理新指令。
```cpp
EFI_STRING Request;
EFI_STRING Progress;
EFI_STRING Result;
if (!StrCmp(Argv[1], L"dump")) {
  <...>
} else if (!StrCmp(Argv[1], L"extract")) {
  if (Argc == 3) {
    Request = Argv[2];
  } else if ((Argc == 5) || (Argc == 7)) {                                         <---- create CfgHeader
    Status = CreateCfgHeader(Argv[2], Argv[3], Argv[4], &Request);
    if (EFI_ERROR(Status)) {
      return Status;
    }
    if (Argc == 7) {                                                               <---- append it with `&OFFSET=<Offset>&WIDTH=<Width>` string
      EFI_STRING OffsetStr = Argv[5];
      EFI_STRING WidthStr = Argv[6];
      UINTN Size = (StrLen(Request) + StrLen(L"&OFFSET=") + StrLen(OffsetStr) + StrLen(L"&WIDTH=") + StrLen(WidthStr) + 1) * sizeof(CHAR16);
      EFI_STRING TempRequest = AllocateZeroPool(Size);
      UnicodeSPrint(TempRequest, Size, L"%s&OFFSET=%s&WIDTH=%s", Request, OffsetStr, WidthStr);
      FreePool(Request);
      Request = TempRequest;
    }
    Print(L"Request: %s\n", Request);
  } else {
    Print(L"Error! Wrong arguments\n");
    Usage();
    return EFI_INVALID_PARAMETER;
  }
  Status = gHiiConfigRouting->ExtractConfig(gHiiConfigRouting,
                                            Request,
                                            &Progress,
                                            &Result);

  if (StrCmp(Progress, L'\0')) {
    Print(L"Part of string was unparsed %s\n", Progress);
  }

  if (Argc >= 5)                                                                     <---- don't forget to free dynamically allocated request string
    FreePool(Request);

  if (EFI_ERROR(Status)) {
    Print(L"Error! ExtractConfig returned %r\n", Status);
    return Status;
  }
  Print(L"Response: ");
  PrintLongString(Result);
  Print(L"\n\n");
  PrintConfigString(Result);
  FreePool(Result);
}
```

建置應用程式並測試新功能。
```
FS0:\> HIIConfig.efi extract 7235C51C-0C80-4CAB-87AC-3B084A6304B1 MainFormState VenHw(D9DCC5DF-4007-435E-9098-8970935504B2) 0 20

Request: GUID=1cc53572800cab4c87ac3b084a6304b1&NAME=004d00610069006e0046006f0072006d00530074006100740065&PATH=01041400dfc5dcd907405e4390988970935504b27fff0400&OFFSET=0&WIDTH=20
Response: GUID=1cc53572800cab4c87ac3b084a6304b1&NAME=004d00610069006e0046006f0072006d00530074006100740065&PATH=01041400dfc5dcd907405e4390988970935504b27fff0400&OFFSET=0&WIDTH=20&VALUE=00000000000000000000000000000000000000000000007400650073006e0055


GUID=1cc53572800cab4c87ac3b084a6304b1 (7235C51C-0C80-4CAB-87AC-3B084A6304B1)
NAME=004d00610069006e0046006f0072006d00530074006100740065 (MainFormState)
PATH=01041400dfc5dcd907405e4390988970935504b27fff0400 (VenHw(D9DCC5DF-4007-435E-9098-8970935504B2))
OFFSET=0  WIDTH=20  VALUE=00000000000000000000000000000000000000000000007400650073006e0055
55 00 6E 00 73 00 65 00 74 00 00 00 00 00 00 00  | U.n.s.e.t.......
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  | ................
```

結果與手動提供設定字串時完全相同。

