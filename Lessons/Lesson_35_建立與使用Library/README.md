# Lesson 35｜建立簡單的 Library 並在應用程式中使用

[回到課程目錄](../../README.md#課程目錄)

這一課要試著建立一個最簡單的 Library。

Library 通常放在以下目錄。
```
<Pkg Name>/Library/<Library Name>/               <---- inf and source files for the library (=library implementation)
<Pkg Name>/Include/Library/                      <---- library headers (=library interface)
```

為 `SimpleLibrary` 建立資料夾。
```
$ mkdir -p UefiLessonsPkg/Library/SimpleLibrary/
$ mkdir -p UefiLessonsPkg/Include/Library/
```

先撰寫標頭檔，定義 Library 的介面。`SimpleLibrary` 只提供一個函式 `Plus2`，接收 `number` 並傳回 `number+2`。
因此，標頭檔（`UefiLessonsPkg/Include/Library/SimpleLibrary.h`）的內容如下。
```
UINTN Plus2(UINTN number);
```

Library 的實作檔 `UefiLessonsPkg/Library/SimpleLibrary/SimpleLibrary.c` 也很簡單。
```
#include <Library/SimpleLibrary.h>

UINTN Plus2(UINTN number) {
  return number+2;
}
```

這個 Library 果然和名稱一樣簡單！

接著為 Library 建立 INF 檔 `UefiLessonsPkg/Library/SimpleLibrary/SimpleLibrary.inf`。
```
[Defines]
  INF_VERSION                    = 1.25
  BASE_NAME                      = SimpleLibrary
  FILE_GUID                      = 826c8951-5bd2-4d72-a9d9-f7ab48684117
  MODULE_TYPE                    = UEFI_APPLICATION
  VERSION_STRING                 = 1.0
  LIBRARY_CLASS                  = SimpleLibrary | UEFI_APPLICATION

[Sources]
  SimpleLibrary.c

[Packages]
  MdePkg/MdePkg.dec
```

請注意這一行。
```
LIBRARY_CLASS = SimpleLibrary | UEFI_APPLICATION
```
這一行指定只有類型為 `UEFI_APPLICATION` 的 Module 才能使用這個 Library。如果改填 `DXE_DRIVER`，再嘗試把它連結到 UEFI Application，建置就會失敗，並出現類似以下的錯誤訊息。
```
build.py...
/home/kostr/tiano/edk2/UefiLessonsPkg/UefiLessonsPkg.dsc(...): error 1001: Module type [UEFI_APPLICATION] is not supported by library instance [/home/kostr/tiano/edk2/UefiLessonsPkg/Library/SimpleLibrary/SimpleLibrary.inf]
        consumed by [/home/kostr/tiano/edk2/UefiLessonsPkg/<path to your app inf file>]
```

接著把 Library 加入 Package 的 DSC 檔 `UefiLessonsPkg/UefiLessonsPkg.dsc`，這樣建置 Package 時就會一併建置 Library。
```
[Components]
  ...
  UefiLessonsPkg/Library/SimpleLibrary/SimpleLibrary.inf
```

不過，現在建置 Package 會失敗，並出現以下訊息。
```
/home/kostr/tiano/edk2/UefiLessonsPkg/Library/SimpleLibrary/SimpleLibrary.c:1:10: fatal error: Library/SimpleLibrary.h: No such file or directory
    1 | #include <Library/SimpleLibrary.h>
      |          ^~~~~~~~~~~~~~~~~~~~~~~~~
compilation terminated.
```
原因是建置系統不知道要到 `UefiLessonsPkg/Include/Library/` 資料夾尋找標頭檔。

解決方式是在 `UefiLessonsPkg/UefiLessonsPkg.dec` 檔中加入 `[Includes]` 區段。
```
[Includes]
  Include
```

再把 `UefiLessonsPkg/UefiLessonsPkg.dec` 加入 Library 的 INF 檔裡的 `[Packages]` 區段。
```
[Packages]
  MdePkg/MdePkg.dec
  UefiLessonsPkg/UefiLessonsPkg.dec
```

現在就能順利建置了。

# SimpleLibraryUser

接著寫一個使用這個 Library 的 Application。

UefiLessonsPkg/SimpleLibraryUser/SimpleLibraryUser.c:
```
#include <Library/UefiBootServicesTableLib.h>
#include <Library/UefiLib.h>

#include <Library/SimpleLibrary.h>

EFI_STATUS
EFIAPI
UefiMain (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  Print(L"%d\n", Plus2(3));

  return EFI_SUCCESS;
}
```

UefiLessonsPkg/SimpleLibraryUser/SimpleLibraryUser.inf
```
[Defines]
  INF_VERSION                    = 1.25
  BASE_NAME                      = SimpleLibraryUser
  FILE_GUID                      = 22a1f57c-21ca-4011-9133-e3df0d01dace
  MODULE_TYPE                    = UEFI_APPLICATION
  VERSION_STRING                 = 1.0
  ENTRY_POINT                    = UefiMain

[Sources]
  SimpleLibraryUser.c

[Packages]
  MdePkg/MdePkg.dec
  UefiLessonsPkg/UefiLessonsPkg.dec                  <--- we need to include this for the same reason as in library INF file (for the header search)

[LibraryClasses]
  UefiApplicationEntryPoint
  UefiLib
  SimpleLibrary                                      <--- library is included as usual
```

接著修改 `UefiLessonsPkg/UefiLessonsPkg.dsc`。
```
[LibraryClasses]
  ...
  SimpleLibrary|UefiLessonsPkg/Library/SimpleLibrary/SimpleLibrary.inf

[Components]
  ...
  UefiLessonsPkg/SimpleLibraryUser/SimpleLibraryUser.inf
```
這裡為 Library Class 指定了 Library Instance，也把新 Module 加到 Package 的 Components 區段。

全部建置完成後，在 OVMF 中執行，會看到以下結果。
```
FS0:\> SimpleLibraryUser.efi
5
```

`3+2` 確實等於 `5`，表示 Library 運作正常！

