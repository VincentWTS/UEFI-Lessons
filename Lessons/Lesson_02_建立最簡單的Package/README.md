# Lesson 02｜建立最簡單的 Package

[回到課程目錄](../../README.md#課程目錄)

上一課為了建置應用程式，我們把它的 *.inf 檔案加到另一個 Package 的 Components 區段，再建置整個 Package。這樣做不太方便，這一課就來建立自己的 Package。

先從 `OvmfPkg/OvmfPkgX64.dsc` 移除上一課加入的應用程式。
```
 ################################################################################
 [Components]
-  SimplestApp/SimplestApp.inf
   OvmfPkg/ResetVector/ResetVector.inf

```

在 edk2 目錄下建立 `UefiLessonsPkg` 目錄，再把應用程式移進去。
```
mkdir UefiLessonsPkg
mv SimplestApp UefiLessonsPkg/SimplestApp
```

接著為新 Package 建立 Platform Description (DSC) 檔案。
```
$ vi UefiLessonsPkg/UefiLessonsPkg.dsc
[Defines]
  DSC_SPECIFICATION              = 0x0001001C
  PLATFORM_GUID                  = 3db7270f-ffac-4139-90a4-0ae68f3f8167
  PLATFORM_VERSION               = 0.01
  PLATFORM_NAME                  = UefiLessonsPkg
  SKUID_IDENTIFIER               = DEFAULT
  SUPPORTED_ARCHITECTURES        = X64
  BUILD_TARGETS                  = RELEASE

[Components]
  UefiLessonsPkg/SimplestApp/SimplestApp.inf
```
這個範例在 `Defines` 區段列出的欄位都要填寫。
完整格式請參閱 [Platform Description (DSC) File Specification](https://edk2-docs.gitbook.io/edk-ii-dsc-specification/)。

SimplestApp Module 現在已經放進自己的 Package 了。試著建置看看。
```
$ . edksetup.sh
$ build --platform=UefiLessonsPkg/UefiLessonsPkg.dsc \
        --module=UefiLessonsPkg/SimplestApp/SimplestApp.inf \
        --arch=X64 \
        --buildtarget=RELEASE \
        --tagname=GCC5
```

這次建置會失敗。
```
build.py...
/home/kostr/edk2/UefiLessonsPkg/UefiLessonsPkg.dsc(...): error 4000: Instance of library class [UefiApplicationEntryPoint] is not found
        in [/home/kostr/edk2/UefiLessonsPkg/SimplestApp/SimplestApp.inf] [X64]
        consumed by module [/home/kostr/edk2/UefiLessonsPkg/SimplestApp/SimplestApp.inf]
```

要解決這個問題，必須把 `UefiApplicationEntryPoint` 加到 `UefiLessonsPkg.dsc` 的 `LibraryClasses` 區段。

1. 用錯誤訊息裡的名稱，在 edk2 根目錄下搜尋官方的 `.dsc`：
```
$ grep "UefiApplicationEntryPoint|" MdeModulePkg/MdeModulePkg.dsc
```
找不到時，改搜尋全部的 `.dsc`：
```
$ grep -rh "UefiApplicationEntryPoint|" --include="*.dsc" ./ | sort -u
```

2. 把找到的那一行，貼到 `UefiLessonsPkg.dsc`：
```
[LibraryClasses]
  UefiApplicationEntryPoint|MdePkg/Library/UefiApplicationEntryPoint/UefiApplicationEntryPoint.inf
```

根據搜尋結果，在 *.dsc 檔案中加入以下內容。
```
[LibraryClasses]
  UefiApplicationEntryPoint|MdePkg/Library/UefiApplicationEntryPoint/UefiApplicationEntryPoint.inf
```
每筆設定的格式如下。
```
LibraryClassName|Path/To/LibInstanceName.inf
```
一個 Library Class 可能有多種實作（Library Instance），因此要同時填入 `LibraryClassName` 和 `LibraryInstanceName`。

最後，產生的 Makefile 會多出這一行。
```
LIBS = $(LIBS) $(LIB_DIR)/$(LibInstanceName)
```
關於 `LibraryClasses` 區段的處理方式，請參閱 [DSC 規格書](https://edk2-docs.gitbook.io/edk-ii-dsc-specification/2_dsc_overview/26_-libraryclasses-_section_processing)。

再建置一次看看。
```
$ build --platform=UefiLessonsPkg/UefiLessonsPkg.dsc \
        --module=UefiLessonsPkg/SimplestApp/SimplestApp.inf \
        --arch=X64 \
        --buildtarget=RELEASE \
        --tagname=GCC5
```

建置又失敗了。
```
build.py...
/home/kostr/tiano/edk2/UefiLessonsPkg/UefiLessonsPkg.dsc(...): error 4000: Instance of library class [UefiBootServicesTableLib] is not found
        in [/home/kostr/tiano/edk2/MdePkg/Library/UefiApplicationEntryPoint/UefiApplicationEntryPoint.inf] [X64]
        consumed by module [/home/kostr/tiano/edk2/UefiLessonsPkg/SimplestApp/SimplestApp.inf]
```

錯誤訊息和上次一樣。看來剛加入的 `UefiApplicationEntryPoint` 本身也需要其他 Library。繼續搜尋所需的 Library，逐一補齊，直到所有相依項目都有對應的實作。
最後，*.dsc 檔案的內容如下。
```
[Defines]
  PLATFORM_NAME                  = UefiLessonsPkg
  PLATFORM_GUID                  = 3db7270f-ffac-4139-90a4-0ae68f3f8167
  PLATFORM_VERSION               = 0.01
  DSC_SPECIFICATION              = 0x00010006
  OUTPUT_DIRECTORY               = Build/UefiLessonsPkg
  SUPPORTED_ARCHITECTURES        = X64
  BUILD_TARGETS                  = RELEASE
  SKUID_IDENTIFIER               = DEFAULT

[LibraryClasses]
  UefiApplicationEntryPoint|MdePkg/Library/UefiApplicationEntryPoint/UefiApplicationEntryPoint.inf
  UefiBootServicesTableLib|MdePkg/Library/UefiBootServicesTableLib/UefiBootServicesTableLib.inf
  DebugLib|MdePkg/Library/UefiDebugLibConOut/UefiDebugLibConOut.inf
  BaseLib|MdePkg/Library/BaseLib/BaseLib.inf
  PcdLib|MdePkg/Library/BasePcdLibNull/BasePcdLibNull.inf
  BaseMemoryLib|MdePkg/Library/BaseMemoryLib/BaseMemoryLib.inf
  RegisterFilterLib|MdePkg/Library/RegisterFilterLibNull/RegisterFilterLibNull.inf
  PrintLib|MdePkg/Library/BasePrintLib/BasePrintLib.inf
  DebugPrintErrorLevelLib|MdePkg/Library/BaseDebugPrintErrorLevelLib/BaseDebugPrintErrorLevelLib.inf

[Components]
  UefiLessonsPkg/SimplestApp/SimplestApp.inf
```

建置成功後，產生的執行檔位於 `Build/UefiLessonsPkg/RELEASE_GCC5/X64` 目錄。
```
$ ls -lh Build/UefiLessonsPkg/RELEASE_GCC5/X64/SimplestApp.efi
-rw-r--r-- 1 kostr kostr 960 Jun 13 12:47 Build/UefiLessonsPkg/RELEASE_GCC5/X64/SimplestApp.efi
```

把執行檔複製到 `UEFI_disk` 目錄，在 OVMF 中執行。
```
$ cp Build/UefiLessonsPkg/RELEASE_GCC5/X64/SimplestApp.efi ~/UEFI_disk/
$ qemu-system-x86_64 -drive if=pflash,format=raw,file=Build/OvmfX64/RELEASE_GCC5/FV/OVMF.fd \
                     -drive format=raw,file=fat:rw:~/UEFI_disk \
                     -nographic \
                     -net none
```

順利的話，結果會和上一課相同。
```
UEFI Interactive Shell v2.2
EDK II
UEFI v2.70 (EDK II, 0x00010000)
Mapping table
      FS0: Alias(s):HD0a1:;BLK1:
          PciRoot(0x0)/Pci(0x1,0x1)/Ata(0x0)/HD(1,MBR,0xBE1AFDFA,0x3F,0xFBFC1)
     BLK0: Alias(s):
          PciRoot(0x0)/Pci(0x1,0x1)/Ata(0x0)
     BLK2: Alias(s):
          PciRoot(0x0)/Pci(0x1,0x1)/Ata(0x0)
Press ESC in 4 seconds to skip startup.nsh or any other key to continue.
Shell> fs0:
FS0:\> SimplestApp.efi
FS0:\>
```
