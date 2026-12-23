# Lesson 01｜建立最簡單的應用程式並在 OVMF 執行

[回到課程目錄](../../README.md#課程目錄)

上一課建置的應用程式已經包含在 TianoCore 的原始碼裡。

這一課就來一步步建立自己的應用程式。
我們要撰寫一支能在 UEFI Shell 執行的 UEFI 應用程式。

先為應用程式建立目錄。
```
mkdir SimplestApp
```

接著建立 *.c 原始碼檔，填入以下內容。
```
$ cat SimplestApp/SimplestApp.c

EFI_STATUS
EFIAPI
UefiMain (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  return EFI_SUCCESS;
}
```

還需要為應用程式建立 edk2 設定檔。edk2 使用 *.inf 格式描述這些設定。
INF 檔案可包含多個區段，例如下列各項。
- Defines
- Sources
- Packages
- LibraryClasses
- Guids
- Ppis
- Protocols
- FeaturePcd
- Pcd
- ...

這個最小範例只會用到以下四個區段。
- Defines — 描述 Module 的基本資訊，包含下列欄位。

BASE_NAME — 應用程式名稱。

FILE_GUID — 前面提過，UEFI 使用 GUID 識別各個元件。可以使用免費的[線上 GUID 產生器](https://www.guidgenerator.com/) 取得隨機 GUID，或直接執行命令列工具 `uuidgen`。
```
$ uuidgen
e7218aab-998e-4d88-af9b-9573a5bf90ea
```
MODULE_TYPE — 我們要建置能從 UEFI Shell 執行的應用程式，因此填入 `UEFI_APPLICATION`。UEFI 應用程式就像一般從 Shell 執行的程式，載入記憶體後開始執行，回傳結果後就會釋放所占的記憶體。另一個可用的值是 UEFI_DRIVER。Driver 成功載入後，即使初始化函式已經回傳，仍會留在記憶體中。
其他可用的值請參閱 [Module Types](https://edk2-docs.gitbook.io/edk-ii-inf-specification/appendix_f_module_types)。

ENTRY_POINT — 指定 *.c 原始碼檔中的主函式名稱。本例的函式名為 `UefiMain`，所以這裡就填入這個名稱。

- Sources — 列出 edk2 Module 使用的原始碼檔。
- LibraryClasses — 這個最小範例需要加入 `UefiApplicationEntryPoint` Library Class。
- Packages — `MdePkg/MdePkg.dec` 描述提供基本 UEFI 服務的 edk2 Package，其中包含編譯本例所需的 `UefiApplicationEntryPoint` 宣告。

vi SimplestApp/SimplestApp.inf
```
[Defines]
  INF_VERSION                    = 1.25
  BASE_NAME                      = SimplestApp
  FILE_GUID                      = 4a298956-fbe0-47fb-ae3a-2d5a0a959a26
  MODULE_TYPE                    = UEFI_APPLICATION
  VERSION_STRING                 = 1.0
  ENTRY_POINT                    = UefiMain

[Sources]
  SimplestApp.c

[Packages]
  MdePkg/MdePkg.dec

[LibraryClasses]
  UefiApplicationEntryPoint
```
完整格式請參閱 [Module Information (INF) File Specification](https://edk2-docs.gitbook.io/edk-ii-inf-specification/)。

建立 INF 檔案後，還需要把應用程式加入某個 Package 才能建置。

我們還沒有自己的 Package，先把它加入之前編譯過的 `OvmfPkg/OvmfPkgX64.dsc`。
在 Components 區段加入應用程式的 *.inf 檔案路徑。
```
 ################################################################################
 [Components]
+  SimplestApp/SimplestApp.inf
   OvmfPkg/ResetVector/ResetVector.inf

```

接著建置 OVMF。
```
build --platform=OvmfPkg/OvmfPkgX64.dsc --arch=X64 --buildtarget=RELEASE --tagname=GCC5
```

編譯完成的應用程式會放在 `Build/OvmfX64/RELEASE_GCC5/X64` 目錄。
```
$ ls -lh Build/OvmfX64/RELEASE_GCC5/X64/SimplestApp.efi
-rw-r--r-- 1 kostr kostr 832 Jun 13 10:14 Build/OvmfX64/RELEASE_GCC5/X64/SimplestApp.efi
```

建立一個能讓 UEFI Shell 存取的目錄，將應用程式複製進去。
```
mkdir ~/UEFI_disk
cp Build/OvmfX64/RELEASE_GCC5/X64/SimplestApp.efi ~/UEFI_disk
```

啟動 OVMF 時，將這個目錄一併掛入。
```
$ qemu-system-x86_64 -drive if=pflash,format=raw,file=Build/OvmfX64/RELEASE_GCC5/FV/OVMF.fd \
                     -drive format=raw,file=fat:rw:~/UEFI_disk \
                     -nographic \
                     -net none
```

順利的話，畫面會像下面這樣。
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
Press ESC in 3 seconds to skip startup.nsh or any other key to continue.
```

可以看到對應表多了幾筆資料。應用程式位於 `FS0`，接著切換至這個檔案系統，再執行應用程式。
```
Shell> fs0:
FS0:\> SimplestApp.efi
FS0:\>
```


