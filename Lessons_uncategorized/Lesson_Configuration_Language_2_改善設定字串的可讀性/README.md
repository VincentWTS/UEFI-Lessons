# UEFI Configuration Language 2｜撰寫函式，讓設定字串更容易閱讀

[回到課程目錄](../../README.md#課程目錄)

要從 `EFI_HII_CONFIG_ROUTING_PROTOCOL.ExportConfig()` 函式的原始輸出中找到想看的資料非常困難。我們來寫個 `PrintConfigString` 函式，整理輸出格式。
```cpp
- gST->ConOut->OutputString(gST->ConOut, Result);
+ PrintConfigString(Result);
```

`PrintConfigString` 會依關鍵字分隔符號 `&` 切割設定字串，再呼叫另一個 `PrintConfigSubString` 函式，逐組印出 `<key>=<data>`。
```cpp
VOID PrintConfigString(
  IN EFI_STRING ConfigString
  )
{
  UINTN StartIndex=0;
  for (UINTN i=0; ConfigString[i] != 0; i++) {
    if (ConfigString[i] == L'&') {
      ConfigString[i] = 0;                                         <--- we can modify the string as we wouldn't need it after this function
      PrintConfigSubString(&ConfigString[StartIndex]);
      StartIndex = i+1;
    }
  }
  PrintConfigSubString(&ConfigString[StartIndex]);
}
```

`PrintConfigSubString` 函式的寫法如下。
```cpp
VOID PrintConfigSubString(
  IN EFI_STRING ConfigString
  )
{
  EFI_STATUS Status;
  if (StrStr(ConfigString, L"GUID=")) {
    <...>						// display the full string and actual guid
  } else if (StrStr(ConfigString, L"NAME=")) {
    <...>                                               // display the full string and actual name
  } else if (StrStr(ConfigString, L"PATH=")) {
    <...>
  } else if (StrStr(ConfigString, L"VALUE=")) {
    <...>                                               // display the full string and actual value
  } else if (StrStr(ConfigString, L"OFFSET=") || StrStr(ConfigString, L"WIDTH=")) {
    Print(L"%s  ", ConfigString);                       // don't print '\n', so we could see the "OFFSET=<...>  WIDTH=<...>  VALUE=<...>" on the same string
  } else {
    Print(L"%s\n", ConfigString);
  }
}
```

每一種鍵都需要各自的輸出處理方式。
字串若以 `GUID=`、`NAME=` 或 `PATH=` 開頭，就解析其內容，以易讀的標準格式顯示 GUID、Name 或 DevicePath。若以 `VALUE=` 開頭，就用類似 hexdump 的格式顯示十六進位資料。若以 `OFFSET=` 或 `WIDTH=` 開頭，就照原樣顯示，先不換行，讓 `OFFSET`、`WIDTH` 和 `VALUE` 排在同一行。

## `GUID=`

先處理 `GUID=`。首先用 `Print(L"\n")` 換行，因為 `GUID=` 代表新設定標頭的開頭。接著把鍵後面的字串交給自訂的 `GuidFromCfgString` 函式，依照字串內容在 Heap 上建立 `EFI_GUID`。
```cpp
Print(L"\n");
EFI_GUID* Guid;
Status = GuidFromCfgString(&ConfigString[StrLen(L"GUID=")], StrLen(ConfigString) - StrLen(L"GUID="), &Guid);
if (!EFI_ERROR(Status))
  Print(L"%s (%g)\n", ConfigString, Guid);
else
  Print(L"%s\n", ConfigString);
FreePool(Guid);
```

`GuidFromCfgString` 會再呼叫輔助函式 `ByteCfgStringToBuffer`，以陣列形式取得 `EFI_GUID` 資料。
```cpp
EFI_STATUS GuidFromCfgString(CHAR16* CfgString, UINTN Size, EFI_GUID** Guid)
{
  UINTN GuidSize;
  ByteCfgStringToBuffer(CfgString, Size, (UINT8**)Guid, &GuidSize);
  if (GuidSize != sizeof(EFI_GUID))
    return EFI_NOT_FOUND;
  return EFI_SUCCESS;
}
```

以下是 `ByteCfgStringToBuffer` 函式。它接受設定字串及其長度，傳回位元組緩衝區及其大小。
```cpp
VOID ByteCfgStringToBuffer(CHAR16* CfgString, UINTN CfgStringLen, UINT8** Buffer, UINTN* BufferSize)
{
  *BufferSize = (CfgStringLen + 1) / 2;
  *Buffer = (UINT8*)AllocateZeroPool(*BufferSize);
  UINT8  DigitUint8;
  CHAR16 TempStr[2] = {0};
  for (UINTN Index = 0; Index < CfgStringLen; Index++) {
    TempStr[0] = CfgString[Index];
    DigitUint8 = (UINT8)StrHexToUint64(TempStr);
    if ((Index & 1) == 0) {
      (*Buffer)[Index/2] = DigitUint8;
    } else {
      (*Buffer)[Index/2] = (UINT8)(((*Buffer)[Index/2] << 4) + DigitUint8);
    }
  }
}
```

這個函式做了什麼？以輸出中的一段為例。
```
GUID=1cc53572800cab4c87ac3b084a6304b1
```
在這個例子中，`ByteCfgStringToBuffer` 只會收到字串的資料部分。
```
1cc53572800cab4c87ac3b084a6304b1
```
接著建立如下的位元組陣列。
```cpp
{0x1c, 0xc5, 0x35, 0x72, 0x80, 0x0c, 0xab, 0x4c, 0x87, 0xac, 0x3b, 0x08, 0x4a, 0x63, 0x04, 0xb1}
```
也就是以下內容。
```cpp
{{0x7235c51c}, {0x0c80}, {0x4cab}, {0x87, 0xac, 0x3b, 0x08, 0x4a, 0x63, 0x04, 0xb1}}
```
這正是 [OvmfPkg.dec](https://github.com/tianocore/edk2/blob/master/OvmfPkg/OvmfPkg.dec) 中的 GUID `gOvmfPlatformConfigGuid`。
```
[Guids]
  ...
  gOvmfPlatformConfigGuid               = {0x7235c51c, 0x0c80, 0x4cab, {0x87, 0xac, 0x3b, 0x08, 0x4a, 0x63, 0x04, 0xb1}}
```
因此只要將傳回的緩衝區轉型為 `EFI_GUID`，就能照常用 `%g` 印出。由於 `EFI_GUID` 是在 Heap 上配置的，印完要呼叫 `FreePool` 釋放。

## `NAME=`

要印出 `NAME=` 的資料，我們使用輔助函式 `NameFromCfgString`。
```cpp
CHAR16* Name;
NameFromCfgString(&ConfigString[StrLen(L"NAME=")], StrLen(ConfigString) - StrLen(L"NAME="), &Name);
Print(L"%s (%s)\n", ConfigString, Name);
FreePool(Name);
```

函式內容如下。
```cpp
EFI_STATUS NameFromCfgString(CHAR16* CfgString, UINTN Size, CHAR16** Name)
{
  *Name = AllocateZeroPool(Size * sizeof(CHAR16));
  CHAR16 TempStr[4];
  for (UINTN i=0; i<Size; i+=4) {
    StrnCpyS(TempStr, sizeof(TempStr), CfgString+i, 4);
    (*Name)[i/4] = (CHAR16)StrHexToUint64(TempStr);
  }
  return EFI_SUCCESS;
}
```

再用輸出中的一段來看。
```
NAME=004d00610069006e0046006f0072006d00530074006100740065
```
這次 `NameFromCfgString` 也只會收到字串的資料部分。
```
004d00610069006e0046006f0072006d00530074006100740065
```
它會將資料轉為 `CHAR16` 陣列。
```cpp
{ 0x004d, 0x0061, 0x0069, 0x006e, 0x0046, 0x006f, 0x0072, 0x006d, 0x0053, 0x0074, 0x0061, 0x0074, 0x0065 }
```
也就是以下內容。
```cpp
{ L'M', L'a', L'i', L'n', L'F', L'o', L'r', L'm', L'S', L't', L'a', L't', L'e' }
```
對應的字串如下。
```cpp
MainFormState
```

## `PATH=`

`PATH=` 的資料是以位元組編碼的 Device Path。輔助函式 `DevicePathFromCfgString` 會將字串還原成 Device Path。
```cpp
EFI_DEVICE_PATH_PROTOCOL* DevicePath;
Status = DevicePathFromCfgString(&ConfigString[StrLen(L"PATH=")], StrLen(ConfigString) - StrLen(L"PATH="), &DevicePath);
if (!EFI_ERROR(Status))
  Print(L"%s (%s)\n", ConfigString, ConvertDevicePathToText((EFI_DEVICE_PATH_PROTOCOL*) DevicePath, FALSE, FALSE));
else
  Print(L"%s\n", ConfigString);
FreePool(DevicePath);
```

實作如下。這裡沿用 `ByteCfgStringToBuffer` 函式，把字串資料轉成緩衝區，做法與處理 `GUID=` 時相同。最後再驗證緩衝區內容是否為有效的 Device Path。
```cpp
EFI_STATUS DevicePathFromCfgString(CHAR16* CfgString, UINTN Size, EFI_DEVICE_PATH_PROTOCOL** DevicePath)
{
  UINTN DevicePathSize;
  ByteCfgStringToBuffer(CfgString, Size, (UINT8**)DevicePath, &DevicePathSize);

  EFI_DEVICE_PATH_PROTOCOL* DevicePathTest = *DevicePath;
  while (!IsDevicePathEnd(DevicePathTest)) {
    if ((DevicePathTest->Type == 0) || (DevicePathTest->SubType == 0) || (DevicePathNodeLength(DevicePathTest) < sizeof(EFI_DEVICE_PATH_PROTOCOL)))
      return EFI_NOT_FOUND;
    DevicePathTest = NextDevicePathNode (DevicePathTest);
  }

  return EFI_SUCCESS;
}
```

這裡用到了 Device Path Library 的工具函式，記得把 `DevicePathLib` 加到 `[LibraryClasses]` 區段（`UefiLessonsPkg/HIIConfig/HIIConfig.inf`），並在原始碼中加入標頭檔引用敘述 `#include <Library/DevicePathLib.h>`（`UefiLessonsPkg/HIIConfig/HIIConfig.c`）。

## `VALUE=`

`VALUE=` 的處理程式碼如下。
```cpp
PrintLongString(ConfigString);
Print(L"\n");
UINT8* Buffer;
UINTN BufferSize;
ByteCfgStringToBufferReversed(&ConfigString[StrLen(L"VALUE=")], StrLen(&ConfigString[StrLen(L"VALUE=")]), &Buffer, &BufferSize);
PrintBuffer(Buffer, BufferSize);
FreePool(Buffer);
```
先以字串形式印出資料。長度可能超過 `gEfiMdePkgTokenSpaceGuid.PcdUefiLibMaxPrintBufferSize`，所以不能只用一般的 `Print`。自訂的 `PrintLongString` 函式會在原本會被截斷的字串末尾加上 `<...>`，讓我們一眼就能看出輸出是否完整。
```cpp
VOID PrintLongString(CHAR16* Str)
{
  UINT32 MaxPrintBufferSize = PcdGet32(PcdUefiLibMaxPrintBufferSize);
  if (StrLen(Str) > MaxPrintBufferSize) {
    EFI_STRING TempStr = (EFI_STRING)AllocateZeroPool(MaxPrintBufferSize * sizeof (CHAR16));
    CopyMem(TempStr, Str, MaxPrintBufferSize * sizeof (CHAR16));
    TempStr[MaxPrintBufferSize-1]=0;
    TempStr[MaxPrintBufferSize-2]=L'>';
    TempStr[MaxPrintBufferSize-3]=L'.';
    TempStr[MaxPrintBufferSize-4]=L'.';
    TempStr[MaxPrintBufferSize-5]=L'.';
    TempStr[MaxPrintBufferSize-6]=L'<';
    Print(L"%s", TempStr);
    FreePool(TempStr);
  } else {
    Print(L"%s", Str);
  }
}
```
接著要將實際資料放進陣列。`VALUE=` 後面的資料以位元組編碼，順序則是反過來的。例如以下資料。
```
VALUE=112233445566
```
實際對應的位元組陣列如下。
```cpp
{0x66, 0x55, 0x44, 0x33, 0x22, 0x11}
```
因此，取得位元組陣列的函式與處理 `GUID=` 或 `PATH=` 時不同。請比較 `ByteCfgStringToBufferReversed` 與 `ByteCfgStringToBuffer` 的差異。
```cpp
VOID ByteCfgStringToBufferReversed(CHAR16* CfgString, UINTN CfgStringLen, UINT8** Buffer, UINTN* BufferSize)
{
  *BufferSize = (CfgStringLen + 1) / 2;
  *Buffer = (UINT8*)AllocateZeroPool(*BufferSize);
  UINT8  DigitUint8;
  CHAR16 TempStr[2] = {0};
  for (INTN Index = (CfgStringLen-1); Index >= 0; Index--) {
    TempStr[0] = CfgString[Index];
    DigitUint8 = (UINT8)StrHexToUint64(TempStr);
    if (((CfgStringLen-1-Index) & 1) == 0) {
      (*Buffer)[(CfgStringLen-1-Index)/2] = DigitUint8;
    } else {
      (*Buffer)[(CfgStringLen-1-Index)/2] = (UINT8)((DigitUint8 << 4) + (*Buffer)[(CfgStringLen-1-Index)/2]);
    }
  }
}
```

最後，以類似 Linux `hexdump -C` 工具的格式顯示緩衝區內容。
```cpp
VOID PrintBuffer(UINT8* Buffer, UINTN Size)
{
  UINTN i = 0;
  while (i < Size) {
    Print(L"%02x ", Buffer[i]);
    i++;
    if (!(i%16)) {
      Print(L" | ");
      for (UINTN j=16; j>0; j--)
        if ((Buffer[i-j] >= 0x20) && (Buffer[i-j] < 0x7E))
          Print(L"%c", Buffer[i-j]);
        else
          Print(L".");
      Print(L"\n");
    }
  }

  if (i%16) {
    for (UINTN j=0; j<=15; j++) {
      if ((i+j)%16)
        Print(L"   ");
      else
        break;
    }
    Print(L" | ");

    for (UINTN j=(i%16); j>0; j--) {
      if ((Buffer[i-j] >= 0x20) && (Buffer[i-j] < 0x7E))
        Print(L"%c", Buffer[i-j]);
      else
        Print(L".");
    }
    Print(L"\n");
  }
}
```

# 整合與測試

解析程式碼都寫好了，現在可以測試了。以下是 `HIIConfig.efi dump` 的輸出，為了方便閱讀，省略了中間一長串的 0。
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

GUID=16d6474bd6a852459d44ccad2e0f4cf9 (4B47D616-A8D6-4552-9D44-CCAD2E0F4CF9)
NAME=00490053004300530049005f0043004f004e004600490047005f004900460052005f004e00560044004100540041 (ISCSI_CONFIG_IFR_NVDATA)
PATH=0104140016d6474bd6a852459d44ccad2e0f4cf97fff0400 (VenHw(4B47D616-A8D6-4552-9D44-CCAD2E0F4CF9))
OFFSET=0  WIDTH=000000000000453c  VALUE=00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000<...>
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  | ................
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  | ................
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  | ................
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  | ................
...                                                                             <----- truncated output
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  | ................
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  | ................
00 00 00 00 00 00 00 00 00 00 00 00              | ............

GUID=16d6474bd6a852459d44ccad2e0f4cf9 (4B47D616-A8D6-4552-9D44-CCAD2E0F4CF9)
NAME=00490053004300530049005f0043004f004e004600490047005f004900460052005f004e00560044004100540041 (ISCSI_CONFIG_IFR_NVDATA)
PATH=0104140016d6474bd6a852459d44ccad2e0f4cf97fff0400 (VenHw(4B47D616-A8D6-4552-9D44-CCAD2E0F4CF9))
ALTCFG=0000
OFFSET=01d8  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=01d9  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=01da  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=01dc  WIDTH=0002  VALUE=03e8
E8 03                                            | ..
OFFSET=01de  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=01df  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=05fe  WIDTH=0002  VALUE=0000
00 00                                            | ..
OFFSET=062a  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=062b  WIDTH=0001  VALUE=01
01                                               | .
OFFSET=0fd4  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fd5  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fd6  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fd7  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fd8  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fd9  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fda  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fdb  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fdc  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fdd  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fde  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fdf  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fe0  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fe1  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fe2  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fe3  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fe4  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fe5  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fe6  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fe7  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fe8  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fe9  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fea  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0feb  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fec  WIDTH=0002  VALUE=0064
64 00                                            | d.
OFFSET=0fee  WIDTH=0002  VALUE=0064
64 00                                            | d.
OFFSET=0ff0  WIDTH=0002  VALUE=0064
64 00                                            | d.
OFFSET=0ff2  WIDTH=0002  VALUE=0064
64 00                                            | d.
OFFSET=0ff4  WIDTH=0002  VALUE=0064
64 00                                            | d.
OFFSET=0ff6  WIDTH=0002  VALUE=0064
64 00                                            | d.
OFFSET=0ff8  WIDTH=0002  VALUE=0064
64 00                                            | d.
OFFSET=0ffa  WIDTH=0002  VALUE=0064
64 00                                            | d.
OFFSET=0ffc  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0ffd  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0ffe  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fff  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1000  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1001  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1002  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1003  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1004  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1005  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1006  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1007  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1008  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1009  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=100a  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=100b  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=100c  WIDTH=0002  VALUE=0000
00 00                                            | ..
OFFSET=100e  WIDTH=0002  VALUE=0000
00 00                                            | ..
OFFSET=1010  WIDTH=0002  VALUE=0000
00 00                                            | ..
OFFSET=1012  WIDTH=0002  VALUE=0000
00 00                                            | ..
OFFSET=1014  WIDTH=0002  VALUE=0000
00 00                                            | ..
OFFSET=1016  WIDTH=0002  VALUE=0000
00 00                                            | ..
OFFSET=1018  WIDTH=0002  VALUE=0000
00 00                                            | ..
OFFSET=101a  WIDTH=0002  VALUE=0000
00 00                                            | ..
OFFSET=101c  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=101d  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=101e  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=101f  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1020  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1021  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1022  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1023  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1024  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1025  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1026  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1027  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1028  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1029  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=102a  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=102b  WIDTH=0001  VALUE=00
00                                               | .

GUID=16d6474bd6a852459d44ccad2e0f4cf9 (4B47D616-A8D6-4552-9D44-CCAD2E0F4CF9)
NAME=00490053004300530049005f0043004f004e004600490047005f004900460052005f004e00560044004100540041 (ISCSI_CONFIG_IFR_NVDATA)
PATH=0104140016d6474bd6a852459d44ccad2e0f4cf97fff0400 (VenHw(4B47D616-A8D6-4552-9D44-CCAD2E0F4CF9))
ALTCFG=0001
OFFSET=01d8  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=01d9  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=01da  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=01dc  WIDTH=0002  VALUE=03e8
E8 03                                            | ..
OFFSET=01de  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=01df  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=05fe  WIDTH=0002  VALUE=0000
00 00                                            | ..
OFFSET=062a  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=062b  WIDTH=0001  VALUE=01
01                                               | .
OFFSET=0fd4  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fd5  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fd6  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fd7  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fd8  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fd9  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fda  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fdb  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fdc  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fdd  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fde  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fdf  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fe0  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fe1  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fe2  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fe3  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fe4  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fe5  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fe6  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fe7  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fe8  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fe9  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fea  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0feb  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fec  WIDTH=0002  VALUE=0064
64 00                                            | d.
OFFSET=0fee  WIDTH=0002  VALUE=0064
64 00                                            | d.
OFFSET=0ff0  WIDTH=0002  VALUE=0064
64 00                                            | d.
OFFSET=0ff2  WIDTH=0002  VALUE=0064
64 00                                            | d.
OFFSET=0ff4  WIDTH=0002  VALUE=0064
64 00                                            | d.
OFFSET=0ff6  WIDTH=0002  VALUE=0064
64 00                                            | d.
OFFSET=0ff8  WIDTH=0002  VALUE=0064
64 00                                            | d.
OFFSET=0ffa  WIDTH=0002  VALUE=0064
64 00                                            | d.
OFFSET=0ffc  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0ffd  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0ffe  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0fff  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1000  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1001  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1002  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1003  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1004  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1005  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1006  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1007  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1008  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1009  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=100a  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=100b  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=100c  WIDTH=0002  VALUE=0000
00 00                                            | ..
OFFSET=100e  WIDTH=0002  VALUE=0000
00 00                                            | ..
OFFSET=1010  WIDTH=0002  VALUE=0000
00 00                                            | ..
OFFSET=1012  WIDTH=0002  VALUE=0000
00 00                                            | ..
OFFSET=1014  WIDTH=0002  VALUE=0000
00 00                                            | ..
OFFSET=1016  WIDTH=0002  VALUE=0000
00 00                                            | ..
OFFSET=1018  WIDTH=0002  VALUE=0000
00 00                                            | ..
OFFSET=101a  WIDTH=0002  VALUE=0000
00 00                                            | ..
OFFSET=101c  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=101d  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=101e  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=101f  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1020  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1021  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1022  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1023  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1024  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1025  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1026  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1027  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1028  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=1029  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=102a  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=102b  WIDTH=0001  VALUE=00
00                                               | .
```

