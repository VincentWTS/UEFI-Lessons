# Lesson 50｜使用 `UEFI_HII_RESOURCE_SECTION` 發布含 String Package 的 HII Package List

[回到課程目錄](../../README.md#課程目錄)

這一課介紹另一種讓 Application 發布 HII String Package 的方法，把 HII 資料嵌入輸出 EFI 檔的 PE/COFF 資源中。

# 建立 Application

照慣例建立新的 Application。
```
./createNewApp.sh HIIStringsUNIRC
```

將它加入 Package 的 DSC 檔 UefiLessonsPkg/UefiLessonsPkg.dsc。
```
[Components]
  ...
  UefiLessonsPkg/HIIStringsUNI/HIIStringsUNI.inf
```

和上次一樣，Package List 需要一個 GUID。請在 Package 的 DEC 檔 UefiLessonsPkg/UefiLessonsPkg.dec 中宣告。
```
[Guids]
  ...
  gHIIStringsUNIRCGuid = { 0x785693b4, 0x623e, 0x40fa, { 0x9a, 0x45, 0x68, 0xda, 0x38, 0x30, 0x89, 0xdd }}
```

接著參照 `HIIStringsUNI` 修改 Application。建立 `Strings.uni`，並修改 Application 的 INF 檔和 *.c 檔。
- `UefiLessonsPkg/HIIStringsUNIRC/HIIStringsUNIRC.inf`
- `UefiLessonsPkg/HIIStringsUNIRC/HIIStringsUNIRC.c`
- `UefiLessonsPkg/HIIStringsUNIRC/Strings.uni`

完成後，執行結果應該和 `HIIStringsUNI` 相同。
```
FS0:\> HIIStringsUNIRC.efi
en-US ID=1: English
en-US ID=2: Hello!
en-US ID=3: Bye!
fr-FR ID=1: Francais
fr-FR ID=2: Bonjour!
fr-FR ID=3: Au revoir!
Best language ID=1: English
Best language ID=2: Hello!
Best language ID=3: Bye!
fr ID=3: Au revoir!
```

現在可以開始修改了。

# UEFI_HII_RESOURCE_SECTION

將以下內容加入 `UefiLessonsPkg/HIIStringsUNIRC/HIIStringsUNIRC.inf`。
```
[Defines]
  ...
  UEFI_HII_RESOURCE_SECTION      = TRUE
```

`UEFI_HII_RESOURCE_SECTION` 旗標決定是否在 PE 映像檔中產生 HII Resource Section。

現在建置 Application 會失敗，並出現以下錯誤。
```
UefiLessonsPkg/HIIStringsUNIRC/HIIStringsUNIRC.c:15:42: error: ‘HIIStringsUNIRCStrings’ undeclared (first use in this function);
```

查看 `Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/HIIStringsUNIRC/HIIStringsUNIRC/DEBUG/HIIStringsUNIRCStrDefs.h`，會發現檔案中還有字串 Token，卻已經找不到 `HIIStringsUNIRCStrings`。

`AutoGen.c` 也不再包含 `HIIStringsUNIRCStrings` 陣列的初始化程式碼（`Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/HIIStringsUNIRC/HIIStringsUNIRC/DEBUG/AutoGen.c`）。

現在字串已經直接編碼到輸出 *.efi 映像檔的特定 Section 中。

要取得這些字串，必須尋找 `EFI_HII_PACKAGE_LIST_PROTOCOL`。它安裝在 Application 的 `EFI_HANDLE ImageHandle` 上。

Shell 載入各個程式時會呼叫 `EFI_BOOT_SERVICES.LoadImage()`。以下摘錄 UEFI 規格中與本例相關的說明。
```
Once the image is loaded, LoadImage() installs EFI_HII_PACKAGE_LIST_PROTOCOL on the handle if
the image contains a custom PE/COFF resource with the type 'HII'. The protocol's interface pointer points
to the HII package list which is contained in the resource's data
```

`EFI_HII_PACKAGE_LIST_PROTOCOL` 的識別碼是 `gEfiHiiPackageListProtocolGuid`，定義見 https://github.com/tianocore/edk2/blob/master/MdePkg/MdePkg.dec
```
[Protocols]
  ...
  ## Include/Protocol/HiiPackageList.h
  gEfiHiiPackageListProtocolGuid  = { 0x6a1ee763, 0xd47a, 0x43b4, {0xaa, 0xbe, 0xef, 0x1d, 0xe2, 0xab, 0x56, 0xfc}}
```

由於 INF 檔的 `[Packages]` 區段已列出 `MdePkg/MdePkg.dec`，只需將這個 GUID 加入 `[Protocols]` 區段。
```
[Protocols]
  gEfiHiiPackageListProtocolGuid
```

程式中可以取得 `PackageList` Protocol，做法是對 Application 的 `ImageHandle` 呼叫 `OpenProtocol` 這個 Boot Service。
```
...

EFI_STATUS
EFIAPI
UefiMain (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  EFI_STATUS Status;
  EFI_HII_PACKAGE_LIST_HEADER *PackageList;
  //
  // Retrieve HII package list from ImageHandle.
  //
  Status = gBS->OpenProtocol (
                  ImageHandle,
                  &gEfiHiiPackageListProtocolGuid,
                  (VOID **)&PackageList,
                  ImageHandle,
                  NULL,
                  EFI_OPEN_PROTOCOL_GET_PROTOCOL
                  );
  if (EFI_ERROR (Status)) {
    Print(L"Error! Can't open EFI_HII_PACKAGE_LIST_PROTOCOL\n");
    return Status;
  }
  ...
```

取得的 `PackageList` 和先前的做法有別。當時 `StrGather` 指令碼為 `HIIStringsUNI` 產生的陣列只包含大小標頭和 String Package。這次取得的是完整的 Package List，格式和 `HIIStringsC` 中手動建立的相同。
因此，這次要將 `HiiAddPackages` 這個 Library 函式換成直接呼叫 `EFI_HII_DATABASE_PROTOCOL.NewPackageList()`。
```
EFI_HII_HANDLE Handle;
Status = gHiiDatabase->NewPackageList(gHiiDatabase, PackageList, NULL, &Handle);
if (EFI_ERROR(Status))
{
  Print(L"Can't register HII Package list %g, status = %r\n", gHIIStringsUNIRCGuid, Status);
  return Status;
}
```

這裡使用了 `gHiiDatabase`，因此別忘了引入標頭檔 ```#include <Library/UefiHiiServicesLib.h>```，並在 Application 的 INF 檔中將 `UefiHiiServicesLib` 加入 LibraryClasses 區段。
```
[LibraryClasses]
  ...
  UefiHiiServicesLib
```

現在就能建置並驗證結果。
```
FS0:\> HIIStringsUNIRC.efi
Status = Success
en-US ID=1: English
en-US ID=2: Hello!
en-US ID=3: Bye!
fr-FR ID=1: Francais
fr-FR ID=2: Bonjour!
fr-FR ID=3: Au revoir!
Best language ID=1: English
Best language ID=2: Hello!
Best language ID=3: Bye!
fr ID=3: Au revoir!
```

# 類型為 'HII' 的 PE/COFF 資源

用 `objdump` 工具查看 Application 的標頭。加上 `-x` 選項可以列出所有標頭的內容。
```
objdump -x  Build/UefiLessonsPkg/RELEASE_GCC5/X64/HIIStringsUNIRC.efi
```

請注意以下幾項。
```
...

The Data Directory
Entry 0 0000000000000000 00000000 Export Directory [.edata (or where ever we found it)]
Entry 1 0000000000000000 00000000 Import Directory [parts of .idata]
Entry 2 00000000000023c0 00000180 Resource Directory [.rsrc]                <---------- Resource Directory has data
Entry 3 0000000000000000 00000000 Exception Directory [.pdata]
Entry 4 0000000000000000 00000000 Security Directory
Entry 5 0000000000000000 00000000 Base Relocation Directory [.reloc]
Entry 6 00000000000022cc 0000001c Debug Directory
Entry 7 0000000000000000 00000000 Description Directory
Entry 8 0000000000000000 00000000 Special Directory
Entry 9 0000000000000000 00000000 Thread Storage Directory [.tls]
Entry a 0000000000000000 00000000 Load Configuration Directory
Entry b 0000000000000000 00000000 Bound Import Directory
Entry c 0000000000000000 00000000 Import Address Table Directory
Entry d 0000000000000000 00000000 Delay Import Directory
Entry e 0000000000000000 00000000 CLR Runtime Header
Entry f 0000000000000000 00000000 Reserved

...

The .rsrc Resource Directory section:
000  Type Table: Char: 0, Time: 00000000, Ver: 0/0, Num Names: 1, IDs: 0
010   Entry: name: [val: 80000048 len 3]: HII, Value: 0x80000018           <--------- Data has type HII
018    Name Table: Char: 0, Time: 00000000, Ver: 0/0, Num Names: 1, IDs: 0
028     Entry: name: [val: 80000050 len 3]: EFI, Value: 0x80000030
030      Language Table: Char: 0, Time: 00000000, Ver: 0/0, Num Names: 1, IDs: 0
040       Entry: name: [val: 80000058 len 3]: BIN, Value: 0x000060
060        Leaf: Addr: 0x002430, Size: 0x0000ea, Codepage: 0
 String table starts at offset: 0x48
 Resources start at offset: 0x70

Sections:
Idx Name          Size      VMA               LMA               File off  Algn
  0 .text         00001fc0  0000000000000240  0000000000000240  00000240  2**4
                  CONTENTS, ALLOC, LOAD, READONLY, CODE
  1 .data         000001c0  0000000000002200  0000000000002200  00002200  2**4
                  CONTENTS, ALLOC, LOAD, DATA
  2 .rsrc         00000180  00000000000023c0  00000000000023c0  000023c0  2**2       <----- .rsrc is displayed here as well
                  CONTENTS, ALLOC, LOAD, READONLY, DATA
SYMBOL TABLE:
no symbols
```

現在將 `UEFI_HII_RESOURCE_SECTION` 那一行註解掉，檔案是 `UefiLessonsPkg/HIIStringsUNIRC/HIIStringsUNIRC.inf`。
```
[Defines]
  ...
  #UEFI_HII_RESOURCE_SECTION      = TRUE
```
重新建置 Application，再執行一次 `objdump`。
```
...

The Data Directory
Entry 0 0000000000000000 00000000 Export Directory [.edata (or where ever we found it)]
Entry 1 0000000000000000 00000000 Import Directory [parts of .idata]
Entry 2 0000000000000000 00000000 Resource Directory [.rsrc]                 <----- Resource directory is empty
Entry 3 0000000000000000 00000000 Exception Directory [.pdata]
Entry 4 0000000000000000 00000000 Security Directory
Entry 5 0000000000000000 00000000 Base Relocation Directory [.reloc]
Entry 6 00000000000022cc 0000001c Debug Directory
Entry 7 0000000000000000 00000000 Description Directory
Entry 8 0000000000000000 00000000 Special Directory
Entry 9 0000000000000000 00000000 Thread Storage Directory [.tls]
Entry a 0000000000000000 00000000 Load Configuration Directory
Entry b 0000000000000000 00000000 Bound Import Directory
Entry c 0000000000000000 00000000 Import Address Table Directory
Entry d 0000000000000000 00000000 Delay Import Directory
Entry e 0000000000000000 00000000 CLR Runtime Header
Entry f 0000000000000000 00000000 Reserved

...                                                                          <----- No .rsrc Resource Directory section

Sections:
Idx Name          Size      VMA               LMA               File off  Algn
  0 .text         00001fc0  0000000000000240  0000000000000240  00000240  2**4
                  CONTENTS, ALLOC, LOAD, READONLY, CODE
  1 .data         000001c0  0000000000002200  0000000000002200  00002200  2**4   <---- No .rsrc section here as well
                  CONTENTS, ALLOC, LOAD, DATA
SYMBOL TABLE:
no symbols
```

如果嘗試執行這個版本的 Application，會看到以下結果。
```
FS0:\> HIIStringsUNIRC.efi
Error! Can't open EFI_HII_PACKAGE_LIST_PROTOCOL
```

