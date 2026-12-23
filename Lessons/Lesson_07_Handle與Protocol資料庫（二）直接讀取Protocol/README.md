# Lesson 07｜Handle／Protocol 資料庫內部結構（二）直接讀取應用程式的 Protocol

[回到課程目錄](../../README.md#課程目錄)

這一課要印出 `IMAGE_HANDLE` 上所有 Protocol 的 GUID。

先看看 edk2 原始碼如何定義 `EFI_GUID`。

https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Uefi/UefiBaseType.h
```
///
/// 128-bit buffer containing a unique identifier value.
///
typedef GUID                      EFI_GUID;
```
`GUID` 結構的定義可在 [Base.h](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Base.h) 找到。
```
///
/// 128 bit buffer containing a unique identifier value.
/// Unless otherwise specified, aligned on a 64 bit boundary.
///
typedef struct {
  UINT32  Data1;
  UINT16  Data2;
  UINT16  Data3;
  UINT8   Data4[8];
} GUID;
```
幸好我們不必逐一印出這些欄位。`Print` 函式提供專門用來印出 GUID 的格式指定字 `%g`，因此只要寫成下面這樣。
```
Print("GUID=%g\n", myGUID);
```
關於 `Print` 支援的其他格式，請參閱 [PrintLib.h](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Library/PrintLib.h)。


我們想印出的是 `EFI_GUID` 型別的欄位。它位於 `PROTOCOL_ENTRY` 結構中，這個結構又由 `PROTOCOL_INTERFACE` 指向。和先前自行定義 `IHANDLE` 的原因一樣，這次也要在原始碼檔裡定義這兩個結構。

```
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

同一個 Handle 上的所有 `PROTOCOL_INTERFACE` 結構，透過各自的 `LIST_ENTRY Link` 欄位串成一條雙向鏈結串列。

還記得 `LIST_ENTRY` 的定義嗎？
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
結構中的這兩個欄位各自指向另一個 `LIST_ENTRY` 節點，該節點位於另一個 `PROTOCOL_INTERFACE` 結構裡。

串接方式如下。

```
typedef struct {                                         typedef struct {
  UINTN                       Signature;                   UINTN                       Signature;
  struct LIST_ENTRY {                          |---------> struct LIST_ENTRY {
    LIST_ENTRY  *ForwardLink; -----------------|             LIST_ENTRY  *ForwardLink;
    LIST_ENTRY  *BackLink;                                   LIST_ENTRY  *BackLink;
  } Link;                                                  } Link;
  IHANDLE                     *Handle;                     IHANDLE                     *Handle;
  LIST_ENTRY                  ByProtocol;                  LIST_ENTRY                  ByProtocol;
  PROTOCOL_ENTRY              *Protocol;                   PROTOCOL_ENTRY              *Protocol;
  VOID                        *Interface;                  VOID                        *Interface;
  LIST_ENTRY                  OpenList;                    LIST_ENTRY                  OpenList;
  UINTN                       OpenListCount;               UINTN                       OpenListCount;
} PROTOCOL_INTERFACE;                                    } PROTOCOL_INTERFACE;
```

沿著指標走，只會到達 `Link` 欄位。這個欄位位於下一個 `PROTOCOL_INTERFACE` 結構裡，我們真正需要的是指向整個 `PROTOCOL_INTERFACE` 結構的指標。

因此還需要以下兩個巨集。
```
#define offsetof(a,b) ((INTN)(&(((a*)(0))->b)))

#define container_of(ptr, type, member) ({                      \
        const typeof( ((type *)0)->member ) *__mptr = (ptr);    \
        (type *)( (char *)__mptr - offsetof(type,member) );})
```
如果你研究過 Linux 核心程式設計，可能對它們很熟悉。這兩個巨集就是從那裡借來的。

只要有指向某個欄位的指標，`container_of` 巨集就能回推出指向外層結構的指標。

想了解它在 C 語言中的運作原理，建議閱讀 [Stack Overflow 上的說明](https://stackoverflow.com/questions/15832301/understanding-container-of-macro-in-the-linux-kernel)。

把以上內容整合起來，`UefiMain` 函式的完整程式碼如下。
```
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

  Print(L"Back Protocol Interface Link: %p\n", MyHandle->Protocols.BackLink);
  Print(L"Forward Protocol Interface Link: %p\n", MyHandle->Protocols.ForwardLink);

  LIST_ENTRY *FirstLink = MyHandle->Protocols.ForwardLink;
  LIST_ENTRY *CurrentLink = FirstLink;
  do {
        PROTOCOL_INTERFACE* MyProtocolInterface = container_of(CurrentLink, PROTOCOL_INTERFACE, Link);

        Print(L"\n");
        Print(L"Current Link: %p\n", CurrentLink);
        Print(L"Signature: %c %c %c %c\n", (MyProtocolInterface->Signature >>  0) & 0xff,
                                           (MyProtocolInterface->Signature >>  8) & 0xff,
                                           (MyProtocolInterface->Signature >> 16) & 0xff,
                                           (MyProtocolInterface->Signature >> 24) & 0xff);

        Print(L"Back Link: %p\n", MyProtocolInterface->Link.BackLink);
        Print(L"Forward Link: %p\n", MyProtocolInterface->Link.ForwardLink);
        Print(L"GUID=%g\n", MyProtocolInterface->Protocol->ProtocolID);
        CurrentLink = MyProtocolInterface->Link.ForwardLink;
  } while (CurrentLink != FirstLink);

  return EFI_SUCCESS;
}
```

編譯並在 OVMF 中執行應用程式，結果如下。到這裡，相信你已經熟悉操作步驟了。
```
FS0:\> ImageHandle.efi
h n d l
Back Protocol Interface Link: 68D4320
Forward Protocol Interface Link: 6891520

Current Link: 6891520
p i f c
Back Link: 6891430
Forward Link: 6891B20
GUID=752F3136-4E16-4FDC-A22A-E5F46812F4CA

Current Link: 6891B20
p i f c
Back Link: 6891520
Forward Link: 68D4320
GUID=BC62157E-3E33-4FEC-9920-2D3B36D750DF

Current Link: 68D4320
p i f c
Back Link: 6891B20
Forward Link: 6891430
GUID=5B1B31A1-9562-11D2-8E3F-00A0C969723B

Current Link: 6891430
  ? ? ?
Back Link: 68D4320
Forward Link: 6891520
GUID=00000000-0000-0000-0000-000000000000
```

先用 grep 搜尋 edk2 原始碼，找出第一個 GUID。
```
$ grep -i 752F3136 -r ./ --exclude-dir=Build
./MdePkg/Include/Protocol/ShellParameters.h:  0x752f3136, 0x4e16, 0x4fdc, { 0xa2, 0x2a, 0xe5, 0xf4, 0x68, 0x12, 0xf4, 0xca } \
./MdePkg/MdePkg.dec:  gEfiShellParametersProtocolGuid      = { 0x752f3136, 0x4e16, 0x4fdc, {0xa2, 0x2a, 0xe5, 0xf4, 0x68, 0x12, 0xf4, 0xca }}
```

https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Protocol/ShellParameters.h
```
#define EFI_SHELL_PARAMETERS_PROTOCOL_GUID \
  { \
  0x752f3136, 0x4e16, 0x4fdc, { 0xa2, 0x2a, 0xe5, 0xf4, 0x68, 0x12, 0xf4, 0xca } \
  }
```
在 [MdePkg.dec](https://github.com/tianocore/edk2/blob/master/MdePkg/MdePkg.dec) 裡也能找到它。
```
  ## Include/Protocol/ShellParameters.h
  gEfiShellParametersProtocolGuid      = { 0x752f3136, 0x4e16, 0x4fdc, {0xa2, 0x2a, 0xe5, 0xf4, 0x68, 0x12, 0xf4, 0xca }}
```

接下來兩個 GUID 可以在 UEFI 規格書中找到。

`EFI_LOADED_IMAGE_DEVICE_PATH_PROTOCOL` — 安裝後，Loaded Image Device Path Protocol 會指出 EFI Boot Service LoadImage() 載入 PE/COFF 映像檔時使用的 Device Path。

```
#define EFI_LOADED_IMAGE_DEVICE_PATH_PROTOCOL_GUID \
{0xbc62157e,0x3e33,0x4fec,\
 {0x99,0x20,0x2d,0x3b,0x36,0xd7,0x50,0xdf}}
```

`EFI_LOADED_IMAGE_PROTOCOL` — 可用於任何 Image Handle，取得已載入映像檔的相關資訊。
```
#define EFI_LOADED_IMAGE_PROTOCOL_GUID\
 {0x5B1B31A1,0x9562,0x11d2,\
 {0x8E,0x3F,0x00,0xA0,0xC9,0x69,0x72,0x3B}}
```

最後讀到的 `PROTOCOL_INTERFACE` 沒有有效的「p i f c」Signature（我這裡讀到的是 0x20 0x0E 0xED 0x06），因此不必再查看它的 GUID。

