# Lesson 04｜使用 edk2 的 Library 簡化 `HelloWorld`

[回到課程目錄](../../README.md#課程目錄)

這一課繼續改進「Hello World」應用程式。

只是想像 printf 那樣印一行字，每次都得寫這麼長一串，實在有點麻煩。
```
  SystemTable->ConOut->OutputString(SystemTable->ConOut, L"Hello World!\n");
```

來試著簡化它。

開發 UEFI／edk2 程式時，經常會用到 `SystemTable` 指標、其中的 `SystemTable->BootServices` 欄位，以及主函式的另一個參數 `ImageHandle`。

為了方便存取這些值，edk2 的 Library 提供了對應的全域變數 gST、gBS 和 gImageHandle。

可以查看 UefiBootServicesTableLib.c 的原始碼與對應的標頭檔。

https://github.com/tianocore/edk2/blob/master/MdePkg/Library/UefiBootServicesTableLib/UefiBootServicesTableLib.c

https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Library/UefiBootServicesTableLib.h

```
EFI_HANDLE         gImageHandle = NULL;
EFI_SYSTEM_TABLE   *gST         = NULL;
EFI_BOOT_SERVICES  *gBS         = NULL;

EFI_STATUS
EFIAPI
UefiBootServicesTableLibConstructor (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  //
  // Cache the Image Handle
  //
  gImageHandle = ImageHandle;
  ASSERT (gImageHandle != NULL);

  //
  // Cache pointer to the EFI System Table
  //
  gST = SystemTable;
  ASSERT (gST != NULL);

  //
  // Cache pointer to the EFI Boot Services Table
  //
  gBS = SystemTable->BootServices;
  ASSERT (gBS != NULL);

  return EFI_SUCCESS;
}
```

試著在函式裡使用這些全域變數。

```
gST->ConOut->OutputString(gST->ConOut, L"Hello again!\n");
```

重新編譯看看。
```
$ build --platform=UefiLessonsPkg/UefiLessonsPkg.dsc \
        --module=UefiLessonsPkg/HelloWorld/HelloWorld.inf \
        --arch=X64 \
        --buildtarget=RELEASE --tagname=GCC5
```

這段程式碼無法編譯。
```
/home/kostr/edk2/UefiLessonsPkg/HelloWorld/HelloWorld.c: In function ‘UefiMain’:
/home/kostr/edk2/UefiLessonsPkg/HelloWorld/HelloWorld.c:12:3: error: ‘gST’ undeclared (first use in this function)
   12 |   gST->ConOut->OutputString(gST->ConOut, L"Hello again!\n");
      |   ^~~
```

這個錯誤訊息很眼熟，原始碼裡少了 `#include`。把它補上。
```
#include <Library/UefiBootServicesTableLib.h>
```

這個 Library 已經列在 *.dsc 檔案裡，因此這部分的設定已經就緒。
```
[LibraryClasses]
  ...
  UefiBootServicesTableLib|MdePkg/Library/UefiBootServicesTableLib/UefiBootServicesTableLib.inf
  ...
```

目前原始碼檔的內容如下。
```
// for gBS
#include <Library/UefiBootServicesTableLib.h>

EFI_STATUS
EFIAPI
UefiMain (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  SystemTable->ConOut->OutputString(SystemTable->ConOut, L"Hello World!\n");
  gST->ConOut->OutputString(gST->ConOut, L"Hello again!\n");
  return EFI_SUCCESS;
}
```

再檢查一次能否順利編譯。
```
$ build --platform=UefiLessonsPkg/UefiLessonsPkg.dsc \
        --module=UefiLessonsPkg/HelloWorld/HelloWorld.inf \
        --arch=X64 \
        --buildtarget=RELEASE --tagname=GCC5
```

如果只是要像 printf 那樣輸出文字，還可以更簡單。這項功能非常常用，edk2 已經提供對應的 Library 函式。請在原始碼中加入以下內容。
```
Print(L"Bye!\n");
```

重新編譯時，又會看到缺少 `#include` 的錯誤訊息。
```
/home/kostr/tiano/edk2/UefiLessonsPkg/HelloWorld/HelloWorld.c: In function ‘UefiMain’:
/home/kostr/tiano/edk2/UefiLessonsPkg/HelloWorld/HelloWorld.c:13:3: error: implicit declaration of function ‘Print’ [-Werror=implicit-function-declaration]
   13 |   Print(L"Bye!\n");
      |   ^~~~~
```

這次要找的是 `Print` 函式的標頭檔與原始碼檔。
- https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Library/UefiLib.h
- https://github.com/tianocore/edk2/blob/master/MdePkg/Library/UefiLib/UefiLibPrint.c

把 `UefiLib.h` 加入原始碼。
```
#include <Library/UefiLib.h>
```
再重新編譯一次。
```
$ build --platform=UefiLessonsPkg/UefiLessonsPkg.dsc \
        --module=UefiLessonsPkg/HelloWorld/HelloWorld.inf \
        --arch=X64 \
        --buildtarget=RELEASE --tagname=GCC5
```

建置失敗，訊息如下。
```
/home/kostr/edk2/MdePkg/Library/BasePrintLib/PrintLibInternal.c:821: undefined reference to `Print'
collect2: error: ld returned 1 exit status
make: *** [GNUmakefile:307: /home/kostr/edk2/Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/HelloWorld/HelloWorld/DEBUG/HelloWorld.dll] Error 1
```

這次編譯已經成功，失敗的是連結步驟。這通常表示編譯器找得到 *.h 檔案，但連結器沒有連結實際的 Library。

```
$ grep UefiLib -r ./ --include=*.inf | grep LIBRARY_CLASS
./MdePkg/Library/UefiLib/UefiLib.inf:  LIBRARY_CLASS                  = UefiLib|DXE_CORE DXE_DRIVER DXE_RUNTIME_DRIVER DXE_SMM_DRIVER UEFI_APPLICATION UEFI_DRIVER SMM_CORE
```

在 `UefiLessonsPkg/UefiLessonsPkg.dsc` 加入以下內容。
```
[LibraryClasses]
  ...
+ UefiLib|MdePkg/Library/UefiLib/UefiLib.inf
```
再把這一行加到 `UefiLessonsPkg/HelloWorld/HelloWorld.inf`。
```
[LibraryClasses]
  UefiApplicationEntryPoint
+ UefiLib
```

試著建置，結果又是 `Failed`。
```
/home/kostr/edk2/UefiLessonsPkg/UefiLessonsPkg.dsc(...): error 4000: Instance of library class [MemoryAllocationLib] is not found
        in [/home/kostr/edk2/MdePkg/Library/UefiLib/UefiLib.inf] [X64]
        consumed by module [/home/kostr/edk2/UefiLessonsPkg/HelloWorld/HelloWorld.inf]
```

試著找出缺少的 Library。
```
$ grep MemoryAllocationLib -r ./ --include=*.inf | grep LIBRARY_CLASS | grep MdePkg
./MdePkg/Library/PeiMemoryAllocationLib/PeiMemoryAllocationLib.inf:  LIBRARY_CLASS                  = MemoryAllocationLib|PEIM PEI_CORE SEC
./MdePkg/Library/SmmMemoryAllocationLib/SmmMemoryAllocationLib.inf:  LIBRARY_CLASS                  = MemoryAllocationLib|DXE_SMM_DRIVER
./MdePkg/Library/UefiMemoryAllocationLib/UefiMemoryAllocationLib.inf:  LIBRARY_CLASS                  = MemoryAllocationLib|DXE_DRIVER DXE_RUNTIME_DRIVER DXE_SMM_DRIVER UEFI_APPLICATION UEFI_DRIVER
```

在 *.dsc 檔案中加入以下內容。
```
[LibraryClasses]
  ...
+ MemoryAllocationLib|MdePkg/Library/UefiMemoryAllocationLib/UefiMemoryAllocationLib.inf
```

接下來建置仍會失敗，訊息也很類似。重複剛才的步驟，找出對應的 Library。最後還要加入以下兩個 Library。
```
[LibraryClasses]
  ...
+ DevicePathLib|MdePkg/Library/UefiDevicePathLib/UefiDevicePathLib.inf
+ UefiRuntimeServicesTableLib|MdePkg/Library/UefiRuntimeServicesTableLib/UefiRuntimeServicesTableLib.inf
```

這次終於能順利完成建置了。

實際測試看看。
```
cp Build/UefiLessonsPkg/RELEASE_GCC5/X64/HelloWorld.efi ~/UEFI_disk/
$ qemu-system-x86_64 -drive if=pflash,format=raw,file=Build/OvmfX64/RELEASE_GCC5/FV/OVMF.fd \
                     -drive format=raw,file=fat:rw:~/UEFI_disk \
                     -nographic \
                     -net none
```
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
Press ESC in 1 seconds to skip startup.nsh or any other key to continue.
Shell> fs0:
FS0:\> HelloWorld.efi
Hello World!
Hello again!
Bye!
FS0:\>
```
