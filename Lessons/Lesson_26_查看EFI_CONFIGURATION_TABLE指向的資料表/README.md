# Lesson 26｜查看 `EFI_CONFIGURATION_TABLE` 指向的資料表

[回到課程目錄](../../README.md#課程目錄)

還記得 UEFI 程式的 Entry Point 嗎？

```
EFI_STATUS
EFIAPI
UefiMain (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
```

依照 UEFI 規格，傳入的 `EFI_SYSTEM_TABLE` 結構如下。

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

這個結構的大部分欄位都已經用過了。現在來看看以下幾個欄位的內容。
```
UINTN NumberOfTableEntries;
EFI_CONFIGURATION_TABLE *ConfigurationTable
```
UEFI 規格的說明如下。
```
NumberOfTableEntries	The number of system configuration tables in the buffer ConfigurationTable.
ConfigurationTable	A pointer to the system configuration tables. The number of entries in the table is NumberOfTableEntries.
```

EFI_CONFIGURATION_TABLE 型別的定義如下。
```
EFI_CONFIGURATION_TABLE

Summary:
Contains a set of GUID/pointer pairs comprised of the ConfigurationTable field in the EFI System Table.

typedef struct{
 EFI_GUID VendorGuid;
 VOID *VendorTable;
} EFI_CONFIGURATION_TABLE;

```

寫一個簡單的 `ShowTables` 程式，看看 OVMF 裡這個結構指向哪些資料表。
```
#include <Library/UefiBootServicesTableLib.h>
#include <Library/UefiLib.h>

EFI_STATUS
EFIAPI
UefiMain (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  for (UINTN i=0; i<SystemTable->NumberOfTableEntries; i++) {
    Print(L"%g, %p\n", SystemTable->ConfigurationTable[i].VendorGuid,
                       SystemTable->ConfigurationTable[i].VendorTable);
  }
  return EFI_SUCCESS;
}
```

建置後在 OVMF 下執行。
```
FS0:\> ShowTables.efi
EE4E5898-3914-4259-9D6E-DC7BD79403CF, 78EDF98
05AD34BA-6F02-4214-952E-4DA0398E2BB9, 7ED2AC0
7739F24C-93D7-11D4-9A3A-0090273FC14D, 78EA018
4C19049F-4137-4DD3-9C10-8B97A83FFDFA, 7ED3AA0
49152E77-1ADA-4764-B7A2-7AFEFED95E8B, 7ED5F10
060CC026-4C0D-4DDA-8F41-595FEF00A502, 7942018
EB9D2D31-2D88-11D3-9A16-0090273FC14D, 7941000
EB9D2D30-2D88-11D3-9A16-0090273FC14D, 7B7E000
8868E871-E4F1-11D3-BC22-0080C73C8881, 7B7E014
DCFA911D-26EB-469F-A220-38B7DC461220, 6E86018
```

_______

到 edk2 原始碼裡搜尋這些 GUID。
```
EE4E5898-3914-4259-9D6E-DC7BD79403CF, 78EDF98
```
`gLzmaCustomDecompressGuid`

LZMA_CUSTOM_DECOMPRESS_GUID

https://github.com/tianocore/edk2/tree/master/MdeModulePkg/Include/Guid/LzmaDecompress.h

這個 GUID 代表 LZMA 自訂壓縮與解壓縮演算法。
這個全域識別碼用來識別 FFS 檔案中類型為 EFI_SECTION_GUID_DEFINED、內容採用 LZMA 壓縮的區段。
```
05AD34BA-6F02-4214-952E-4DA0398E2BB9, 7ED2AC0
```
`gEfiDxeServicesTableGuid`

DXE_SERVICES_TABLE_GUID 

https://github.com/tianocore/edk2/tree/master/MdePkg/Include/Guid/DxeServices.h (DXE Services Table)

```
7739F24C-93D7-11D4-9A3A-0090273FC14D, 78EA018
```
`gEfiHobListGuid`

https://github.com/tianocore/edk2/tree/master/MdePkg/Include/Guid/HobList.h

從 PEI 傳給 DXE 的 HOB List

```
4C19049F-4137-4DD3-9C10-8B97A83FFDFA, 7ED3AA0
```
`gEfiMemoryTypeInformationGuid` 

https://github.com/tianocore/edk2/tree/master/MdeModulePkg/Include/Guid/MemoryTypeInformation.h

記錄記憶體類型資訊的 HOB

```
49152E77-1ADA-4764-B7A2-7AFEFED95E8B, 7ED5F10
```

`gEfiDebugImageInfoTableGuid`

https://github.com/tianocore/edk2/tree/master/MdePkg/Include/Guid/DebugImageInfoTable.h

Debug Image Info Table

```
060CC026-4C0D-4DDA-8F41-595FEF00A502, 7942018
```
`gMemoryStatusCodeRecordGuid`

https://github.com/tianocore/edk2/tree/master/MdeModulePkg/Include/Guid/MemoryStatusCodeRecord.h

記錄 PEI 階段 Status Code 的 HOB

```
EB9D2D31-2D88-11D3-9A16-0090273FC14D, 7941000
```
`gEfiSmbiosTableGuid` 

https://github.com/tianocore/edk2/tree/master/MdePkg/Include/Guid/SmBios.h

SMBIOS 資料表

```
EB9D2D30-2D88-11D3-9A16-0090273FC14D, 7B7E000
```

`gEfiAcpi10TableGuid` 

ACPI_10_TABLE_GUID     ACPI_TABLE_GUID

https://github.com/tianocore/edk2/tree/master/MdePkg/Include/Guid/Acpi.h

舊版規格的 ACPI 資料表

```
8868E871-E4F1-11D3-BC22-0080C73C8881, 7B7E014
```
gEfiAcpiTableGuid/gEfiAcpi20TableGuid

EFI_ACPI_20_TABLE_GUID EFI_ACPI_TABLE_GUID

https://github.com/tianocore/edk2/tree/master/MdePkg/Include/Guid/Acpi.h

新版規格的 ACPI 資料表

```
DCFA911D-26EB-469F-A220-38B7DC461220, 6E77018
```

gEfiMemoryAttributesTableGuid

https://github.com/tianocore/edk2/tree/master/MdePkg/Include/Guid/MemoryAttributesTable.h

UEFI Memory Attributes Table（定義於 UEFI 規格）


