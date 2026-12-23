# Lesson 06｜Handle／Protocol 資料庫內部結構（一）基本概念與直接讀取應用程式的 ImageHandle

[回到課程目錄](../../README.md#課程目錄)

這次要建立的應用程式叫做 `ImageHandle`，放在 `UefiLessonsPkg` 裡。

先產生隨機 GUID。
```
$ uuidgen
b68d3472-70c7-4928-841b-6566032e0a23
```

接著以 `HelloWorld` 應用程式的程式碼為基礎，建立 *.inf 和 *.c 檔案。
```
$ cat UefiLessonsPkg/ImageHandle/ImageHandle.inf
[Defines]
  INF_VERSION                    = 1.25
  BASE_NAME                      = ImageHandle
  FILE_GUID                      = b68d3472-70c7-4928-841b-6566032e0a23
  MODULE_TYPE                    = UEFI_APPLICATION
  VERSION_STRING                 = 1.0
  ENTRY_POINT                    = UefiMain

[Sources]
  ImageHandle.c

[Packages]
  MdePkg/MdePkg.dec

[LibraryClasses]
  UefiApplicationEntryPoint
  UefiLib
```
```
$ cat UefiLessonsPkg/ImageHandle/ImageHandle.c
#include <Library/UefiBootServicesTableLib.h>
#include <Library/UefiLib.h>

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
將新建的應用程式加入 `UefiLessonsPkg/UefiLessonsPkg.dsc`。
```
[Components]
  ...
+ UefiLessonsPkg/ImageHandle/ImageHandle.inf
```

現在開始動手。

*.c 檔案裡的主函式有兩個輸入參數，分別是 `EFI_HANDLE ImageHandle` 和 `EFI_SYSTEM_TABLE *SystemTable`。
```
UefiMain (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
```
我們已經初步認識了 `EFI_SYSTEM_TABLE`。這一課來看看 `ImageHandle` 代表什麼。

`ImageHandle` 參數是這支程式本身的映像檔所對應的 Handle。

`EFI_HANDLE` 型別的定義可在 [UefiBaseType.h](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Uefi/UefiBaseType.h) 找到。
```
///
/// A collection of related interfaces.
///
typedef VOID                      *EFI_HANDLE;
```
它只是個 void 指標。單看這個型別，無法知道它實際指向什麼。

在本例使用的 edk2 DXE Core 實作中，它指向 [Handle.h](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Core/Dxe/Hand/Handle.h) 裡的這個結構。
```
#define EFI_HANDLE_SIGNATURE            SIGNATURE_32('h','n','d','l')

///
/// IHANDLE - contains a list of protocol handles
///
typedef struct {
  UINTN               Signature;
  /// All handles list of IHANDLE
  LIST_ENTRY          AllHandles;
  /// List of PROTOCOL_INTERFACE's for this handle
  LIST_ENTRY          Protocols;
  UINTN               LocateRequest;
  /// The Handle Database Key value when this handle was last created or modified
  UINT64              Key;
} IHANDLE;
```
LIST_ENTRY 是雙向鏈結串列的節點。沿著串列可以走訪系統中的所有 Handle。這組資料也稱為 Handle Database。

想知道 LIST_ENTRY 的定義，可以查看 [Base.h](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Base.h)。
```
///
/// LIST_ENTRY structure definition.
///
typedef struct _LIST_ENTRY LIST_ENTRY;

///
/// _LIST_ENTRY structure definition.
///
struct _LIST_ENTRY {
  LIST_ENTRY  *ForwardLink;
  LIST_ENTRY  *BackLink;
};
```
每個 Handle 上都有一份 Protocol 清單。Protocol 就像一個介面，由一組函式與資料欄位組成。以下欄位用來追蹤安裝在該 Handle 上的 Protocol。
```
   /// List of PROTOCOL_INTERFACE's for this handle
   LIST_ENTRY          Protocols;
```
這是另一條雙向鏈結串列，串起下列結構。
```
#define PROTOCOL_INTERFACE_SIGNATURE  SIGNATURE_32('p','i','f','c')

///
/// PROTOCOL_INTERFACE - each protocol installed on a handle is tracked
/// with a protocol interface structure
///
typedef struct {
  UINTN                       Signature;
  /// Link on IHANDLE.Protocols
  LIST_ENTRY                  Link;
  /// Back pointer
  IHANDLE                     *Handle;
  /// Link on PROTOCOL_ENTRY.Protocols
  LIST_ENTRY                  ByProtocol;
  /// The protocol ID
  PROTOCOL_ENTRY              *Protocol;
  /// The interface value
  VOID                        *Interface;
  /// OPEN_PROTOCOL_DATA list
  LIST_ENTRY                  OpenList;
  UINTN                       OpenListCount;

} PROTOCOL_INTERFACE;
```

PROTOCOL_INTERFACE 在這裡扮演中介角色，指向另一個資料庫（Protocol Database）裡對應的 PROTOCOL_ENTRY 結構。
```
#define PROTOCOL_ENTRY_SIGNATURE        SIGNATURE_32('p','r','t','e')

///
/// PROTOCOL_ENTRY - each different protocol has 1 entry in the protocol
/// database.  Each handler that supports this protocol is listed, along
/// with a list of registered notifies.
///
typedef struct {
  UINTN               Signature;
  /// Link Entry inserted to mProtocolDatabase
  LIST_ENTRY          AllEntries;
  /// ID of the protocol
  EFI_GUID            ProtocolID;
  /// All protocol interfaces
  LIST_ENTRY          Protocols;
  /// Registerd notification handlers
  LIST_ENTRY          Notify;
} PROTOCOL_ENTRY;
```
文字描述有點複雜，直接看圖會比較清楚。
![Handle 與 Protocol 資料庫關係圖](Handle_Protocol_databases_scheme.jpg?raw=true "Handle 與 Protocol 資料庫關係圖")
先看圖中每個 Handle 對應到哪些項目。
- HANDLE 0 有 PROTOCOL_INTERFACE 0（指向 PROTOCOL_ENTRY 0）和 PROTOCOL_INTERFACE 1（指向 PROTOCOL_ENTRY 1）。
- HANDLE 1 有 PROTOCOL_INTERFACE 2（指向 PROTOCOL_ENTRY 2）和 PROTOCOL_INTERFACE 3（指向 PROTOCOL_ENTRY 1）。
- HANDLE 2 有 PROTOCOL_INTERFACE 4（指向 PROTOCOL_ENTRY 1）。
再看兩個資料庫各自如何串接。
- 所有 Handle 透過 `AllHandles` 欄位串接起來，每個 `IHANDLE` 結構都有這個欄位。
- 所有 Protocol 透過 `AllEntries` 欄位串接起來，每個 `PROTOCOL_ENTRY` 結構都有這個欄位。
圖中的紅線代表從 Handle 出發的關係。
- 每個 Handle 都有一條雙向鏈結串列，透過 `Link` 欄位串起屬於該 Handle 的所有 PROTOCOL_INTERFACE。
圖中的綠線代表從 Protocol 出發的關係。
- 從每個 PROTOCOL_ENTRY 都能找到所有使用它的 PROTOCOL_INTERFACE。

接下來驗證在這個實作中，`EFI_HANDLE ImageHandle` 是否真的指向 `IHANDLE` 結構。

做法是將 `ImageHandle` 轉型成指向 `IHANDLE` 的指標，再印出結構的 Signature。

```
#include <Library/UefiBootServicesTableLib.h>
#include <Library/UefiLib.h>


typedef struct {
  UINTN               Signature;
  /// All handles list of IHANDLE
  LIST_ENTRY          AllHandles;
  /// List of PROTOCOL_INTERFACE's for this handle
  LIST_ENTRY          Protocols;
  UINTN               LocateRequest;
  /// The Handle Database Key value when this handle was last created or modified
  UINT64              Key;
} IHANDLE;

EFI_STATUS
EFIAPI
UefiMain (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  IHANDLE* MyHandle = ImageHandle;
  Print(L"Signature: %c %c %c %c\n", (MyHandle->Signature >>  0) & 0xff,
                                     (MyHandle->Signature >>  8) & 0xff,
                                     (MyHandle->Signature >> 16) & 0xff,
                                     (MyHandle->Signature >> 24) & 0xff);

  return EFI_SUCCESS;
}
```

這裡重新定義 `IHANDLE` 是有原因的。IHANDLE、PROTOCOL_ENTRY 和 PROTOCOL_INTERFACE 都是私有結構，原本只供 `MdeModulePkg` 內部使用。連 [StandaloneMmCore.h](https://github.com/tianocore/edk2/blob/master/StandaloneMmPkg/Core/StandaloneMmCore.h) 也自行定義了這三個結構。

```
$ . edksetup.sh
$ build
$ cp Build/UefiLessonsPkg/RELEASE_GCC5/X64/ImageHandle.efi ~/UEFI_disk/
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
FS0:\> ImageHandle.efi
Signature: h n d l
```



