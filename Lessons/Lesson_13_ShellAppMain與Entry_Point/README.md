# Lesson 13｜認識 `ShellAppMain` Entry Point

[回到課程目錄](../../README.md#課程目錄)

上一課使用 `EFI_SHELL_PARAMETERS_PROTOCOL` 取得傳給應用程式的命令列參數。
這個方法可行。對 Shell 應用程式來說，還有更簡單的寫法。

我們可以採用以下格式的 Entry Point。
https://github.com/tianocore/edk2/blob/master/ShellPkg/Include/Library/ShellCEntryLib.h
```
INTN
EFIAPI
ShellAppMain (
  IN UINTN Argc,
  IN CHAR16 **Argv
  );
```
這樣就能像一般 C 程式一樣，直接將 `Argc` 和 `Argv` 傳入應用程式的 Entry Point。

這次要建立的 `SimpleShellApp` 以先前的 `HelloWorld` 應用程式為基礎。

修改後的 INF 檔案如下。
```
[Defines]
  INF_VERSION                    = 1.25
  BASE_NAME                      = SimpleShellApp
  FILE_GUID                      = 2afd1202-545e-4f8d-b8fb-bc179e84ddc8
  MODULE_TYPE                    = UEFI_APPLICATION
  VERSION_STRING                 = 1.0
  ENTRY_POINT                    = ShellCEntryLib

[Sources]
  SimpleShellApp.c

[Packages]
  MdePkg/MdePkg.dec

[LibraryClasses]
  UefiLib
  ShellCEntryLib
```
主要有兩處變動。
- 將 `ENTRY_POINT = ShellCEntryLib` 加入 `[Defines]` 區段。
- 將 `ShellCEntryLib` 加入 `[LibraryClasses]` 區段，取代原本的 `UefiApplicationEntryPoint`。

背後的運作方式如下。Shell C Library 負責提供標準的 UEFI 應用程式 Entry Point。
```
EFI_STATUS
EFIAPI
UefiMain (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
```
和上一課一樣，它先透過 `EFI_SHELL_PARAMETERS_PROTOCOL` 解析傳入的參數，再呼叫我們撰寫的 Entry Point，將解析出的參數一併傳入。
```
INTN
EFIAPI
ShellAppMain (
  IN UINTN Argc,
  IN CHAR16 **Argv
  );
```
呼叫 `ShellAppMain` 的原始碼可在 [UefiShellCEntryLib.c](https://github.com/tianocore/edk2/blob/master/ShellPkg/Library/UefiShellCEntryLib/UefiShellCEntryLib.c) 找到。

比較一下兩種寫法。上一課使用的是 `HandleProtocol` API。
```
Status = gBS->HandleProtocol(
  ImageHandle,
  &gEfiShellParametersProtocolGuid,
  (VOID **) &ShellParameters
);
```
Library 使用的是 `OpenProtocol` API。為了方便對照，我稍微調整了這段程式碼。
```
Status = gBS->OpenProtocol(
  ImageHandle,
  &gEfiShellParametersProtocolGuid,
  (VOID **)&ShellParameters,
  ImageHandle,
  NULL,
  EFI_OPEN_PROTOCOL_GET_PROTOCOL
);
```
根據 UEFI 規格，`HandleProtocol` 是較早期的 API，建議改用 `OpenProtocol`。
`OpenProtocol` 的用途更廣，能處理更多情況。開始開發 UEFI Driver 時，這些差異就很重要，細節可以查閱 UEFI 規格書。目前只要知道，對本例的 UEFI 應用程式而言，這兩種呼叫方式能取得相同的結果。

回到程式碼。照慣例先搜尋 `ShellCEntryLib` Library Class 的實作。
```
$ grep ShellCEntryLib -r ./ --include=*.inf | grep LIBRARY_CLASS
./ShellPkg/Library/UefiShellCEntryLib/UefiShellCEntryLib.inf:  LIBRARY_CLASS                  = ShellCEntryLib|UEFI_APPLICATION UEFI_DRIVER
```

將這個 Library Class 的對應設定加入 `UefiLessonsPkg/UefiLessonsPkg.dsc`。
```
ShellCEntryLib|ShellPkg/Library/UefiShellCEntryLib/UefiShellCEntryLib.inf
```
別忘了把新應用程式也加到 `[Components]` 區段。
```
UefiLessonsPkg/SimpleShellApp/SimpleShellApp.inf
```


現在來看 `*.c` 檔案。

新的 Entry Point 沒有 `SystemTable` 參數，因此最早的輸出寫法不能直接沿用。不過，我們仍然可以存取 `SystemTable`，只要使用 `gST` 指標即可。
```
#include <Library/UefiBootServicesTableLib.h>
#include <Library/UefiLib.h>

INTN EFIAPI ShellAppMain(IN UINTN Argc, IN CHAR16 **Argv)
{
  Print(L"Argc=%d\n", Argc);
//  SystemTable->ConOut->OutputString(SystemTable->ConOut, L"Hello World!\n");
  gST->ConOut->OutputString(gST->ConOut, L"Hello again!\n");
  Print(L"Bye!\n");
  return 0;
}
```

再加入處理參數的程式碼。
```
for (UINTN i=Argc; i>0; i--) {
  Print(L"Arg[%d]=%s\n", Argc-i, Argv[Argc-i]);
}
```

在 OVMF 中測試應用程式，會得到以下結果。
```
FS0:\> SimpleShellApp.efi kkk ggg
Hello again!
Bye!
Arg[0]=FS0:\SimpleShellApp.efi
Arg[1]=kkk
Arg[2]=ggg
FS0:\> SimpleShellApp.efi
Hello again!
Bye!
Arg[0]=FS0:\SimpleShellApp.efi
```
