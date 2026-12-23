# SKU｜區段名稱中的 SKU 指定方式

[回到課程目錄](../../README.md#課程目錄)

PCD 區段名稱的第二層限定詞用來指定要覆寫的 SKU。

SKU 是 `stock-keeping unit` 的縮寫，用來識別產品款式，同一款產品的各個個體共用同一個 SKU。例如，公司開發兩種主機板，一種有 4 個 PCI 插槽，另一種有 3 個 PCIe 插槽，兩款主機板就會各有一個 SKU 編號。

本課介紹如何在 EDK II 中為不同 SKU 自訂設定。

首先，Platform 支援的每個 SKU 都要在 DSC 的 `[SkuIds]` 區段以 `value|name` 配對宣告。系統一律隱含 `0|DEFAULT` 這個 SKU，因此先前的 `UefiLessonsPkg/UefiLessonsPkg.dsc` 省略了這個區段。也可以明確宣告如下。
```
[SkuIds]
  0|DEFAULT
```

目標 SKU 由 `SKUID_IDENTIFIER` 指定，位於 `[Defines]` 區段。目前設為 `DEFAULT`。
```
 [Defines]
   ...
   SKUID_IDENTIFIER = DEFAULT
   ...
```

也可以透過 `build` 的命令列參數覆寫。
```
$ build --help
...
  -x SKUID, --sku-id=SKUID
                        Using this name of SKU ID to build the platform,
                        overriding SKUID_IDENTIFIER in DSC file.
...
```

現在加入幾個自訂 SKU。
```
[SkuIds]
  0|DEFAULT
  0x55|MySKU1
  0x66|MySKU2
```

將 PCD 覆寫區段指定給 `MySKU1`。
```
[PcdsFixedAtBuild.common.MySKU1]
  gUefiLessonsPkgTokenSpaceGuid.PcdInt32Override|44
```

依照平常的方式建置，PCD 不會被覆寫。
```
$ build
...
$ grep _PCD_VALUE_PcdInt32Override Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/PCDLesson/PCDLesson/DEBUG/AutoGen.h
#define _PCD_VALUE_PcdInt32Override  43U
```

指定正確的 SKU 後，覆寫設定才會生效。可以修改 `SKUID_IDENTIFIER` 的值，或是傳入參數給 `build`。這裡採用第二種做法。
```
$ build --sku-id=MySKU1
...
$ grep _PCD_VALUE_PcdInt32Override Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/PCDLesson/PCDLesson/DEBUG/AutoGen.h
#define _PCD_VALUE_PcdInt32Override  44U
```

和 ARCH 一樣，可以用 `common` 表示適用於所有 SKU。
```
[PcdsFixedAtBuild.common.common]
```

# 同時建置多個 SKU

可以在 `SKUID_IDENTIFIER` 中指定多個 SKU，寫法如下。
```
SKUID_IDENTIFIER = MySKU1|MySKU2
```
不過，本課使用的版本無法以 `build` 命令列參數指定多個 SKU。
```
$ build -x MySKU1 -x MySKU2
```
稍後介紹 Dynamic PCD 時，就能看到同時建置多個 SKU 的用途。至於 `[PcdsFixedAtBuild]`、`[FeatureFlag]`、`[PatchableInModule]` 這些區段，若在 `SKUID_IDENTIFIER` 中指定多個 SKU，針對個別 SKU 的覆寫都會失效。

若想一次建置 `[SkuIds]` 區段列出的所有 SKU，可以使用 `ALL` 關鍵字。
```
SKUID_IDENTIFIER = ALL
```

# Dynamic PCD 的 SKU 差異資料

接著要研究 PCD Database，先看 `OvmfPkg/OvmfPkgX64.dsc`。
```
[Defines]
  ...
  SKUID_IDENTIFIER = DEFAULT
  ...

[SkuIds]
  0|DEFAULT
```

目前只有一個 SKU，再加幾個。
```
[Defines]
  ...
  SKUID_IDENTIFIER = ALL
  ...

[SkuIds]
  0|DEFAULT
  0x55|MySKU1
  0x66|MySKU2
```

重新建置 OVMF。
```
$ build --platform=OvmfPkg/OvmfPkgX64.dsc --arch=X64 --buildtarget=RELEASE --tagname=GCC5
```

查看 `parse_pcd_db` 的輸出，可以看到 PCD Database 檔案中已包含所有可用 SKU 的資訊。
```
$ parse_pcd_db \
    --peidb "Build/OvmfX64/RELEASE_GCC5/X64/MdeModulePkg/Universal/PCD/Pei/Pcd/OUTPUT/PEIPcdDataBase.raw" \
    --dxedb "Build/OvmfX64/RELEASE_GCC5/X64/MdeModulePkg/Universal/PCD/Dxe/Pcd/OUTPUT/DXEPcdDataBase.raw"

PEI PCD DB

Available SKUs: 0x0 0x55 0x66
_____

...

_____

DXE PCD DB

Available SKUs: 0x0 0x55 0x66
____

...
```

接著將 `PCDLesson` 應用程式使用的 Dynamic PCD 納入 OVMF 建置。還記得嗎？先把應用程式加入 DSC（`OvmfPkg/OvmfPkgX64.dsc`）的元件清單。
```
[Components]
  UefiLessonsPkg/PCDLesson/PCDLesson.inf
  ...
```

再透過 `OvmfPkg/OvmfPkgX64.fdf` 將它加入 Flash 映像檔。
```
[FV.DXEFV]
...
INF  UefiLessonsPkg/PCDLesson/PCDLesson.inf
```

本例要觀察的 DynamicEx PCD 是 `PcdDynamicExInt32`，定義在 `UefiLessonsPkg/UefiLessonsPkg.dec`。
```
[PcdsDynamicEx]
  gUefiLessonsPkgTokenSpaceGuid.PcdDynamicExInt32|0xBABEBABE|UINT32|0xAF35F3B2
```

在 Platform 的 DSC 檔 `OvmfPkg/OvmfPkgX64.dsc` 中為不同 SKU 定義幾組覆寫值。
```
[PcdsDynamicExDefault.common.MySKU1]
  gUefiLessonsPkgTokenSpaceGuid.PcdDynamicExInt32|0x11111111

[PcdsDynamicExDefault.common.MySKU2]
  gUefiLessonsPkgTokenSpaceGuid.PcdDynamicExInt32|0x22222222
```

重新建置 OVMF。
```
$ build --platform=OvmfPkg/OvmfPkgX64.dsc --arch=X64 --buildtarget=RELEASE --tagname=GCC5
```

現在檢查 PCD Database 檔案。照常執行 `parse_pcd_db`，可以看到 `PcdDynamicExInt32` 的值為 DEC 中的預設值 `0xBABEBABE`。
```
$ parse_pcd_db \
    --peidb "Build/OvmfX64/RELEASE_GCC5/X64/MdeModulePkg/Universal/PCD/Pei/Pcd/OUTPUT/PEIPcdDataBase.raw" \
    --dxedb "Build/OvmfX64/RELEASE_GCC5/X64/MdeModulePkg/Universal/PCD/Dxe/Pcd/OUTPUT/DXEPcdDataBase.raw"

...

42:
Token type = Data
Datum type = UINT32
DynamicEx Token = 0xaf35f3b2
DynamicEx GUID  = 150cab53-ad47-4385-b5ddbcfc76bacaf0 [gUefiLessonsPkgTokenSpaceGuid]
Value:
0xbabebabe (=3133061822)
```

若加上 `--sku=0x55` 參數，顯示的就會是 `PcdsDynamicExDefault.common.MySKU1` 區段指定的覆寫值。
```
$ parse_pcd_db \
    --peidb "Build/OvmfX64/RELEASE_GCC5/X64/MdeModulePkg/Universal/PCD/Pei/Pcd/OUTPUT/PEIPcdDataBase.raw" \
    --dxedb "Build/OvmfX64/RELEASE_GCC5/X64/MdeModulePkg/Universal/PCD/Dxe/Pcd/OUTPUT/DXEPcdDataBase.raw" \
    --sku=0x55

...

42:
Token type = Data
Datum type = UINT32
DynamicEx Token = 0xaf35f3b2
DynamicEx GUID  = 150cab53-ad47-4385-b5ddbcfc76bacaf0 [gUefiLessonsPkgTokenSpaceGuid]
Value:
0x11111111 (=286331153)
```

同樣地，`--sku=0x66` 參數會顯示 `PcdsDynamicExDefault.common.MySKU2` 區段指定的覆寫值。
```
$ parse_pcd_db \
    --peidb "Build/OvmfX64/RELEASE_GCC5/X64/MdeModulePkg/Universal/PCD/Pei/Pcd/OUTPUT/PEIPcdDataBase.raw" \
    --dxedb "Build/OvmfX64/RELEASE_GCC5/X64/MdeModulePkg/Universal/PCD/Dxe/Pcd/OUTPUT/DXEPcdDataBase.raw" \
    --sku=0x66

...

42:
Token type = Data
Datum type = UINT32
DynamicEx Token = 0xaf35f3b2
DynamicEx GUID  = 150cab53-ad47-4385-b5ddbcfc76bacaf0 [gUefiLessonsPkgTokenSpaceGuid]
Value:
0x22222222 (=572662306)
```

也就是說，每個 SKU 的覆寫資訊都已編入 PCD Database。

簡單來說，每個 SKU 的覆寫資料都以 `PCD_DATA_DELTA` 結構陣列表示。
```
typedef struct {
  UINT32    Offset : 24;
  UINT32    Value  : 8;
} PCD_DATA_DELTA;
```
每個結構代表將 PCD Database 中位於 `PCD_DATA_DELTA.Offset` 的位元組改為 `PCD_DATA_DELTA.Value`。換句話說，每筆 4 位元組的紀錄用來修改 PCD Database 中的 1 個位元組。

# 在執行期間切換 SKU

這項 SKU 功能的用途是在執行期間一次變更多個 PCD。接著觀察切換 SKU 對 PCD 值的影響。

我們需要一個可以變更目前 SKU 的應用程式。

這裡要用到 PI 規格定義的 `EFI_PCD_PROTOCOL` 中的一個函式。
```
EFI_PCD_PROTOCOL

Summary:
A platform database that contains a variety of current platform settings or directives that can be accessed by a driver or application.

GUID:

#define EFI_PCD_PROTOCOL_GUID \
 { 0x13a3f0f6, 0x264a, 0x3ef0, \
 { 0xf2, 0xe0, 0xde, 0xc5, 0x12, 0x34, 0x2f, 0x34 } }


Protocol Interface Structure:

typedef struct _EFI_PCD_PROTOCOL {
 EFI_PCD_PROTOCOL_SET_SKU SetSku;
 EFI_PCD_PROTOCOL_GET_8 Get8;
 EFI_PCD_PROTOCOL_GET_16 Get16;
 EFI_PCD_PROTOCOL_GET_32 Get32;
 EFI_PCD_PROTOCOL_GET_64 Get64;
 EFI_PCD_PROTOCOL_GET_POINTER GetPtr;
 EFI_PCD_PROTOCOL_GET_BOOLEAN GetBool;
 EFI_PCD_PROTOCOL_GET_SIZE GetSize;
 EFI_PCD_PROTOCOL_SET_8 Set8;
 EFI_PCD_PROTOCOL_SET_16 Set16;
 EFI_PCD_PROTOCOL_SET_32 Set32;
 EFI_PCD_PROTOCOL_SET_64 Set64;
 EFI_PCD_PROTOCOL_SET_POINTER SetPtr;
 EFI_PCD_PROTOCOL_SET_BOOLEAN SetBool;
 EFI_PCD_PROTOCOL_CALLBACK_ON_SET CallbackOnSet;
 EFI_PCD_PROTOCOL_CANCEL_CALLBACK CancelCallback;
 EFI_PCD_PROTOCOL_GET_NEXT_TOKEN GetNextToken;
 EFI_PCD_PROTOCOL_GET_NEXT_TOKEN_SPACE GetNextTokenSpace;
} EFI_PCD_PROTOCOL;
```

透過 Library 存取 Dynamic 和 DynamicEx PCD 時，底層也是使用這個 Protocol。

這次要用的是 `SetSku` 函式。
```
EFI_PCD_PROTOCOL.SetSku ()

Summary:
Sets the SKU value for subsequent calls to set or get PCD token values.\

Prototype:
typedef
VOID
(EFIAPI *EFI_PCD_PROTOCOL_SET_SKU) (
 IN UINTN SkuId
 );

Parameters:
SkuId		The SKU value to set.

Description:
SetSku() sets the SKU Id to be used for subsequent calls to set or get PCD values. SetSku() is normally called only once by the system.
For each item (token), the database can hold a single value that applies to all SKUs, or multiple values, where each value is associated with a specific SKU Id. Items with multiple, SKU-specific values are called SKU enabled.
The SKU Id of zero is reserved as a default. For tokens that are not SKU enabled, the system ignores any set SKU Id and works with the single value for that token. For SKU-enabled tokens, the system will use the SKU Id set by the last call to SetSku(). If no SKU Id is set or the currently set SKU Id isn’t valid for the specified token, the system uses the default SKU Id. If the system attempts to use the default SKU Id and no value has been set for that Id, the results are unpredictable.
```

取得目前的 SkuId 則使用另一個 Protocol，也就是 `EFI_GET_PCD_INFO_PROTOCOL`。
```
EFI_GET_PCD_INFO_PROTOCOL

Summary:
The protocol that provides additional information about items that reside in the PCD database.

GUID:
#define EFI_GET_PCD_INFO_PROTOCOL_GUID \
 { 0xfd0f4478, 0xefd, 0x461d, \
 { 0xba, 0x2d, 0xe5, 0x8c, 0x45, 0xfd, 0x5f, 0x5e } }


Protocol Interface Structure:

typedef struct _EFI_GET_PCD_INFO_PROTOCOL {
 EFI_GET_PCD_INFO_PROTOCOL_GET_INFO GetInfo;
 EFI_GET_PCD_INFO_PROTOCOL_GET_SKU GetSku;
} EFI_GET_PCD_INFO_PROTOCOL;
```

具體來說，會呼叫它的 `GetSku` 函式。
```
EFI_GET_PCD_INFO_PROTOCOL.GetSku ()

Summary:
Retrieve the currently set SKU Id.

Prototype:
typedef
UINTN
(EFIAPI *EFI_GET_PCD_INFO_PROTOCOL_GET_SKU) (
 VOID
 );

Description:
GetSku() returns the currently set SKU Id. If the platform has not set at a SKU Id, then the default SKU Id value of 0 is returned. If the platform has set a SKU Id, then the currently set SKU Id is returned.
```

現在撰寫 Shell 應用程式 `SetSku`，依輸入參數設定 SkuId。
```cpp
#include <Library/UefiBootServicesTableLib.h>
#include <Library/UefiLib.h>

#include <Pi/PiMultiPhase.h>
#include <Protocol/PiPcd.h>
#include <Protocol/PiPcdInfo.h>


VOID Usage()
{
  Print(L"Program to set Sku number\n\n");
  Print(L"  Usage: SetSku <SkuNumber in hex>\n");
}

INTN
EFIAPI
ShellAppMain (
  IN UINTN Argc,
  IN CHAR16 **Argv
  )
{
  EFI_STATUS Status;

  if (Argc != 2) {
    Usage();
    return EFI_INVALID_PARAMETER;
  }

  UINTN SkuNumber;
  RETURN_STATUS ReturnStatus;
  ReturnStatus = StrHexToUintnS(Argv[1], NULL, &SkuNumber);
  if (RETURN_ERROR(ReturnStatus)) {
    Print(L"Error! Can't convert SkuId string to number\n");
    return EFI_INVALID_PARAMETER;
  }

  EFI_PCD_PROTOCOL* pcdProtocol;
  Status = gBS->LocateProtocol(&gEfiPcdProtocolGuid,
                               NULL,
                               (VOID **)&pcdProtocol);
  if (EFI_ERROR(Status)) {
    Print(L"Error! Can't find EFI_PCD_PROTOCOL\n");
    return EFI_UNSUPPORTED;
  }

  EFI_GET_PCD_INFO_PROTOCOL* getPcdInfoProtocol;
  Status = gBS->LocateProtocol(&gEfiGetPcdInfoProtocolGuid,
                               NULL,
                               (VOID **)&getPcdInfoProtocol);
  if (EFI_ERROR(Status)) {
    Print(L"Error! Can't find EFI_GET_PCD_INFO_PROTOCOL\n");
    return EFI_UNSUPPORTED;
  }


  pcdProtocol->SetSku(SkuNumber);

  UINTN SkuId = getPcdInfoProtocol->GetSku();
  if (SkuId != SkuNumber) {
    Print(L"Failed to change SkuId to 0x%lx, SkuId is still 0x%lx\n", SkuNumber, SkuId);
    return EFI_UNSUPPORTED;
  }

  Print(L"Sku is changed successfully to 0x%lx\n", SkuNumber);

  return EFI_SUCCESS;
}
```

程式很簡單，這裡就不逐行說明了。

建置後到 UEFI Shell 執行。

先用 `DumpDynPcd` 檢查 PCD 的初始值。
```
FS0:\> DumpDynPcd.efi
...
150CAB53-AD47-4385-B5DD-BCFC76BACAF0
  Token = 0xAF35F3B2 - Type = UINT32:DYNAMICEX  - Size = 0x4 - Value = 0xBABEBABE
```
接著使用 `SetSku` 變更 SkuId。
```
FS0:\> SetSku.efi 0x55
Sku is changed successfully to 0x55
```
再次確認 PCD 的值。
```
FS0:\> DumpDynPcd.efi
...
150CAB53-AD47-4385-B5DD-BCFC76BACAF0
  Token = 0xAF35F3B2 - Type = UINT32:DYNAMICEX  - Size = 0x4 - Value = 0x11111111
```
可以看到設定 SkuId 後，PCD 的值也跟著改變。這正是切換 SkuId 的用途。

韌體通常會在開機時檢查硬體組態，辨識主機板款式。例如，可以用幾個 GPIO 腳位的輸入值表示硬體組態。韌體解讀後設定 SkuId，就能載入該款主機板專用的一整組 PCD，讓不同主機板共用同一份韌體。

# SkuId 只能設定一次

再來研究 SkuId 的運作方式。首先，每次開機只能設定一次 SkuId。若再次執行 `SetSku`，就無法切換。
```
FS0:\> SetSku.efi 0x66
Failed to change SkuId to 0x66, SkuId is still 0x55
```
PCD 的值也不會改成新 SKU 的覆寫值。
```
FS0:\> DumpDynPcd.efi
...
150CAB53-AD47-4385-B5DD-BCFC76BACAF0
  Token = 0xAF35F3B2 - Type = UINT32:DYNAMICEX  - Size = 0x4 - Value = 0x11111111
```
第一次執行能成功，是因為 OVMF 在開機期間沒有呼叫 `EFI_PCD_PROTOCOL->SetSku`。

EDK II 的檢查方式請參閱 [https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/PCD/Dxe/Pcd.c](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/PCD/Dxe/Pcd.c)。
```cpp
VOID
EFIAPI
DxePcdSetSku (
  IN  UINTN  SkuId
  )
{
...
  if (mPcdDatabase.DxeDb->SystemSkuId != (SKU_ID)0) {
    DEBUG ((DEBUG_ERROR, "PcdDxe - The SKU Id could be changed only once."));
    DEBUG ((
      DEBUG_ERROR,
      "PcdDxe - The SKU Id was set to 0x%lx already, it could not be set to 0x%lx any more.",
      mPcdDatabase.DxeDb->SystemSkuId,
      (SKU_ID)SkuId
      ));
    ASSERT (FALSE);
    return;
  }
...
}
```

可以驗證，只要第一次就指定 0x66，仍能將 SkuId 設為該值。重新啟動 QEMU 並執行以下操作。
```
FS0:\> DumpDynPcd.efi
...
150CAB53-AD47-4385-B5DD-BCFC76BACAF0
  Token = 0xAF35F3B2 - Type = UINT32:DYNAMICEX  - Size = 0x4 - Value = 0xBABEBABE

FS0:\> SetSku.efi 0x66
Sku is changed successfully to 0x66

FS0:\> DumpDynPcd.efi
...
150CAB53-AD47-4385-B5DD-BCFC76BACAF0
  Token = 0xAF35F3B2 - Type = UINT32:DYNAMICEX  - Size = 0x4 - Value = 0x22222222
```

可以看到 PCD 已成功改為 SkuId 0x66 的覆寫值。

# 無效的 SkuId

重新啟動 QEMU，試著設定一個不在可用清單中的 SkuId。
```
FS0:\> SetSku 0x99
Failed to change SkuId to 0x99, SkuId is still 0x0
```
指定未知的 SkuId 時，目前的 SkuId 會維持不變。


# 修改 PCD 後再變更 SkuId

若先將 PCD 改成預設值以外的值，再變更 SkuId，會發生什麼事？

可以用 `PCDLesson.efi` 驗證，因為這個應用程式會在執行期間修改 PCD。
```
FS0:\> DumpDynPcd.efi
...
150CAB53-AD47-4385-B5DD-BCFC76BACAF0
  Token = 0xAF35F3B2 - Type = UINT32:DYNAMICEX  - Size = 0x4 - Value = 0xBABEBABE

FS0:\> PCDLesson.efi

FS0:\> DumpDynPcd.efi
...
150CAB53-AD47-4385-B5DD-BCFC76BACAF0
  Token = 0xAF35F3B2 - Type = UINT32:DYNAMICEX  - Size = 0x4 - Value = 0x88888888

FS0:\> SetSku.efi 0x55
Sku is changed successfully to 0x55

FS0:\> DumpDynPcd.efi
...
150CAB53-AD47-4385-B5DD-BCFC76BACAF0
  Token = 0xAF35F3B2 - Type = UINT32:DYNAMICEX  - Size = 0x4 - Value = 0x11111111
```

切換 SkuId 會重新設定所有受影響的 PCD，即使先前修改過也一樣。

# PEI 階段

我們的 `SetSku` 應用程式是為 DXE 階段設計的，因此前面使用 DXE 階段的 PCD Database Protocol。

PEI 階段也會使用 PCD Database，對應的 PPI 是 `EFI_PEI_PCD_PPI`。
```
#define EFI_PEI_PCD_PPI_GUID \
 { 0x1f34d25, 0x4de2, 0x23ad, \
 { 0x3f, 0xf3, 0x36, 0x35, 0x3f, 0xf3, 0x23, 0xf1 } }

typedef struct {
 EFI_PEI_PCD_PPI_SET_SKU SetSku;
 EFI_PEI_PCD_PPI_GET_8 Get8;
 EFI_PEI_PCD_PPI_GET_16 Get16;
 EFI_PEI_PCD_PPI_GET_32 Get32;
 EFI_PEI_PCD_PPI_GET_64 Get64;
 EFI_PEI_PCD_PPI_GET_POINTER GetPtr;
 EFI_PEI_PCD_PPI_GET_BOOLEAN GetBool;
 EFI_PEI_PCD_PPI_GET_SIZE GetSize;
 EFI_PEI_PCD_PPI_SET_8 Set8;
 EFI_PEI_PCD_PPI_SET_16 Set16;
 EFI_PEI_PCD_PPI_SET_32 Set32;
 EFI_PEI_PCD_PPI_SET_64 Set64;
 EFI_PEI_PCD_PPI_SET_POINTER SetPtr;
 EFI_PEI_PCD_PPI_SET_BOOLEAN SetBool;
 EFI_PEI_PCD_PPI_CALLBACK_ON_SET CallbackOnSet;
 EFI_PEI_PCD_PPI_CANCEL_CALLBACK CancelCallback;
 EFI_PEI_PCD_PPI_GET_NEXT_TOKEN GetNextToken;
 EFI_PEI_PCD_PPI_GET_NEXT_TOKEN_SPACE GetNextTokenSpace;
} EFI_PEI_PCD_PPI;
```

其中的 `SetSku` 函式與先前使用的版本相似。
```
EFI_PEI_PCD_PPI.SetSku ()

Summary:
Sets the SKU value for subsequent calls to set or get PCD token values.

Prototype:
typedef
VOID
(EFIAPI *EFI_PEI_PCD_PPI_SET_SKU) (
 IN UINTN SkuId
 );

Parameters:
SkuId		The SKU value to set.

Description:
 ...
```

`EFI_GET_PCD_INFO_PROTOCOL` 及其 `GetSku` 函式也有 PEI 階段的對應版本，如下所示。
```
#define EFI_GET_PCD_INFO_PPI_GUID \
 { 0xa60c6b59, 0xe459, 0x425d, \
 { 0x9c, 0x69, 0xb, 0xcc, 0x9c, 0xb2, 0x7d, 0x81 } }

typedef struct _EFI_GET_PCD_INFO_PPI {
 EFI_GET_PCD_INFO_PPI_GET_INFO GetInfo;
 EFI_GET_PCD_INFO_PPI_GET_SKU GetSku;
} EFI_GET_PCD_INFO_PPI;
```
```
EFI_GET_PCD_INFO_PPI.GetSku ()

Summary:
Retrieve the currently set SKU Id.

Prototype:

typedef
UINTN
(EFIAPI *EFI_GET_PCD_INFO_PPI_GET_SKU) (
 VOID
 );


Description:
GetSku() returns the currently set SKU Id. If the platform has not set at a SKU Id, then the default SKU Id value of 0 is returned. If the platform has set a SKU Id, then the currently set SKU Id is returned.
```

有時必須盡早取得目標 SKU 的正確 PCD，因此韌體常在 PEI 階段就用上述函式設定 SkuId。

# `LibPcdSetSku`/`LibPcdGetSku`

PCD Library 提供幾個函式，讓讀取和設定 SKU 更方便，請參閱 [https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Library/PcdLib.h](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Library/PcdLib.h)。
```cpp
/**
  This function provides a means by which SKU support can be established in the PCD infrastructure.
  Sets the current SKU in the PCD database to the value specified by SkuId.  SkuId is returned.
  @param  SkuId   The SKU value that will be used when the PCD service retrieves and sets values
                  associated with a PCD token.
  @return  Return the SKU ID that was set.
**/
UINTN
EFIAPI
LibPcdSetSku (
  IN UINTN  SkuId
  );
```
```cpp
/**
  Retrieve the currently set SKU Id.
  @return   The currently set SKU Id. If the platform has not set at a SKU Id, then the
            default SKU Id value of 0 is returned. If the platform has set a SKU Id, then the currently set SKU
            Id is returned.
**/
UINTN
EFIAPI
LibPcdGetSku (
  VOID
  );
```

這些函式在 PEI（[https://github.com/tianocore/edk2/blob/master/MdePkg/Library/PeiPcdLib/PeiPcdLib.c](https://github.com/tianocore/edk2/blob/master/MdePkg/Library/PeiPcdLib/PeiPcdLib.c)）和 DXE（[https://github.com/tianocore/edk2/blob/master/MdePkg/Library/DxePcdLib/DxePcdLib.c](https://github.com/tianocore/edk2/blob/master/MdePkg/Library/DxePcdLib/DxePcdLib.c)）的實作不同，因為兩階段存取 PCD Database 的介面不同。基本上，這些 Library 函式呼叫的仍是範例程式使用的那些函式。

透過這些函式，可以簡化應用程式。
```cpp
#include <Library/UefiBootServicesTableLib.h>
#include <Library/UefiLib.h>
#include <Library/PcdLib.h>

VOID Usage()
{
  Print(L"Program to set Sku number\n\n");
  Print(L"Usage: SetSku <SkuNumber>\n");
}

INTN
EFIAPI
ShellAppMain (
  IN UINTN Argc,
  IN CHAR16 **Argv
  )
{
  if (Argc != 2) {
    Usage();
    return EFI_INVALID_PARAMETER;
  }

  UINTN SkuNumber;
  RETURN_STATUS ReturnStatus;
  ReturnStatus = StrHexToUintnS(Argv[1], NULL, &SkuNumber);
  if (RETURN_ERROR(ReturnStatus)) {
    Print(L"Error! Can't convert SkuId string to number\n");
    return EFI_INVALID_PARAMETER;
  }

  LibPcdSetSku(SkuNumber);
  UINTN SkuId = LibPcdGetSku();
  if (SkuId != SkuNumber) {
    Print(L"Failed to change SkuId to %ld, SkuId is still %ld\n", SkuNumber, SkuId);
    return EFI_UNSUPPORTED;
  }

  Print(L"Sku is changed successfully to %ld\n", SkuNumber);

  return EFI_SUCCESS;
}
```

# 參考連結

- [https://edk2-docs.gitbook.io/edk-ii-build-specification/2_design_discussion/27_sku_support](https://edk2-docs.gitbook.io/edk-ii-build-specification/2_design_discussion/27_sku_support)

