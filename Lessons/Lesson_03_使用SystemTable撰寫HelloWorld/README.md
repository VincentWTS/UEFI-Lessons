# Lesson 03｜使用 SystemTable 提供的服務撰寫 `HelloWorld` 應用程式

[回到課程目錄](../../README.md#課程目錄)

終於可以動手寫「Hello World」了。

先比照先前的 `SimplestApp` Module，在 Package 目錄中建立新的 edk2 Module。
```
$ mkdir UefiLessonsPkg/HelloWorld
$ vi UefiLessonsPkg/HelloWorld/HelloWorld.inf
[Defines]
  INF_VERSION                    = 1.25
  BASE_NAME                      = HelloWorld
  FILE_GUID                      = 2e55fa38-f148-42d3-af90-1be247323e30
  MODULE_TYPE                    = UEFI_APPLICATION
  VERSION_STRING                 = 1.0
  ENTRY_POINT                    = UefiMain

[Sources]
  HelloWorld.c

[Packages]
  MdePkg/MdePkg.dec

[LibraryClasses]
  UefiApplicationEntryPoint
```
別忘了把新應用程式加到 Package 的 DSC 檔案中，放在 `Components` 區段。
```
[Components]
  UefiLessonsPkg/SimplestApp/SimplestApp.inf
+ UefiLessonsPkg/HelloWorld/HelloWorld.inf
```
接著要寫原始碼。先回顧一下 SimplestApp 的程式碼。
```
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
要在主控台顯示文字（本例是「Hello World」），需要使用傳入應用程式 Entry Point 的 `EFI_SYSTEM_TABLE` 所提供的服務。

`EFI_SYSTEM_TABLE` 的說明可在 [UEFI 規格書](https://uefi.org/sites/default/files/resources/UEFI_Spec_2_8_final.pdf) 中找到。

EFI_SYSTEM_TABLE 是由 UEFI 韌體填入內容的結構，內含指向 Runtime Services 和 Boot Services 兩張表的指標。
```
typedef struct {
 EFI_TABLE_HEADER Hdr;
 CHAR16 *FirmwareVendor;
 UINT32 FirmwareRevision;
 EFI_HANDLE ConsoleInHandle;
 EFI_SIMPLE_TEXT_INPUT_PROTOCOL *ConIn;
 EFI_HANDLE ConsoleOutHandle;
 EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL *ConOut;
 EFI_HANDLE StandardErrorHandle;
 EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL *StdErr;
 EFI_RUNTIME_SERVICES *RuntimeServices;
 EFI_BOOT_SERVICES *BootServices;
 UINTN NumberOfTableEntries;
 EFI_CONFIGURATION_TABLE *ConfigurationTable;
} EFI_SYSTEM_TABLE;
```
這裡要看的是 `ConOut` 欄位。`ConOut` 是 Console Output 的縮寫。根據 UEFI 規格，這個指標指向 `EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL` 介面，該介面與 `ConsoleOutHandle` 相關聯。

繼續查閱 UEFI 規格書，就能找到 `EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL` 的說明。
根據規格，`EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL` 定義了文字模式 ConsoleOut 裝置必須滿足的最低要求。

和其他 UEFI Protocol 一樣，它也有自己的 GUID。
```
#define EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL_GUID \
 {0x387477c2,0x69c7,0x11d2,\
 {0x8e,0x39,0x00,0xa0,0xc9,0x69,0x72,0x3b}}
```

介面定義如下。
```
typedef struct _EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL {
 EFI_TEXT_RESET Reset;
 EFI_TEXT_STRING OutputString;
 EFI_TEXT_TEST_STRING TestString;
 EFI_TEXT_QUERY_MODE QueryMode;
 EFI_TEXT_SET_MODE SetMode;
 EFI_TEXT_SET_ATTRIBUTE SetAttribute;
 EFI_TEXT_CLEAR_SCREEN ClearScreen;
 EFI_TEXT_SET_CURSOR_POSITION SetCursorPosition;
 EFI_TEXT_ENABLE_CURSOR EnableCursor;
 SIMPLE_TEXT_OUTPUT_MODE *Mode;
} EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL;
```
本例要使用的是 `OutputString` 方法。
```
OutputString     Displays the string on the device at the current cursor location.
```
這正是我們需要的功能。來看看函式說明。
```
EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL.OutputString()

Summary
Writes a string to the output device.

Prototype
typedef
EFI_STATUS
(EFIAPI *EFI_TEXT_STRING) (
 IN EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL *This,
 IN CHAR16 *String
 );

Parameters
This    A pointer to the EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL instance.
String  The Null-terminated string to be displayed on the output device(s).
```

在 edk2 中，`EFI_SIMPLE_TEXT_OUTPUT_PROTOCOL` 定義於以下標頭檔。
https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Protocol/SimpleTextOut.h


掌握這些資訊後，就能撰寫 `UefiLessonsPkg/HelloWorld/HelloWorld.c` 了。
```
EFI_STATUS
EFIAPI
UefiMain (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  SystemTable->ConOut->OutputString(SystemTable->ConOut, L"Hello World!\n");
  return EFI_SUCCESS;
}
```

`L""` 表示這是由 CHAR16 字元組成的字串，符合規格的要求。

`CHAR16` 是 UEFI 為基本型別定義的名稱之一。透過這類名稱，同一份程式碼可以在不同處理器架構上使用各自對應的底層型別。
以 X64 為編譯目標時，會採用 [ProcessorBind.h](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/X64/ProcessorBind.h) 中的定義。
```
typedef unsigned short      CHAR16;
```
以 RISC-V 為例，其 [ProcessorBind.h](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/RiscV64/ProcessorBind.h) 中的定義如下。
```
typedef unsigned short      CHAR16  __attribute__ ((aligned (2)));
```

以下列出 X64 的所有基本型別。
```
  ///
  /// 8-byte unsigned value
  ///
  typedef unsigned long long  UINT64;
  ///
  /// 8-byte signed value
  ///
  typedef long long           INT64;
  ///
  /// 4-byte unsigned value
  ///
  typedef unsigned int        UINT32;
  ///
  /// 4-byte signed value
  ///
  typedef int                 INT32;
  ///
  /// 2-byte unsigned value
  ///
  typedef unsigned short      UINT16;
  ///
  /// 2-byte Character.  Unless otherwise specified all strings are stored in the
  /// UTF-16 encoding format as defined by Unicode 2.1 and ISO/IEC 10646 standards.
  ///
  typedef unsigned short      CHAR16;
  ///
  /// 2-byte signed value
  ///
  typedef short               INT16;
  ///
  /// Logical Boolean.  1-byte value containing 0 for FALSE or a 1 for TRUE.  Other
  /// values are undefined.
  ///
  typedef unsigned char       BOOLEAN;
  ///
  /// 1-byte unsigned value
  ///
  typedef unsigned char       UINT8;
  ///
  /// 1-byte Character
  ///
  typedef char                CHAR8;
  ///
  /// 1-byte signed value
  ///
  typedef signed char         INT8;
```


現在來編譯這個 edk2 Module。
```
$ build --platform=UefiLessonsPkg/UefiLessonsPkg.dsc \
        --module=UefiLessonsPkg/HelloWorld/HelloWorld.inf \
        --arch=X64 \
        --buildtarget=RELEASE --tagname=GCC5
```

將應用程式複製到 `UEFI_disk` 目錄，再啟動 OVMF。
```
$ cp Build/UefiLessonsPkg/RELEASE_GCC5/X64/HelloWorld.efi ~/UEFI_disk/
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
Press ESC in 4 seconds to skip startup.nsh or any other key to continue.
Shell> fs0:
FS0:\> HelloWorld.efi
Hello World!
FS0:\>
```
