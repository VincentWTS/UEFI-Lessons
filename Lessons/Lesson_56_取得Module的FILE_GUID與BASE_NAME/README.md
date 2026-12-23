# Lesson 56｜在程式碼中取得 Module 的 `FILE_GUID` 和 `BASE_NAME`，認識自動產生的變數 `gEfiCallerIdGuid`、`gEdkiiDscPlatformGuid` 和 `gEfiCallerBaseName`

[回到課程目錄](../../README.md#課程目錄)

先前介紹過 `PlatformDxe` Module 的 HII 資源（<https://github.com/tianocore/edk2/blob/master/OvmfPkg/PlatformDxe>）。你可能已經注意到，註冊這些資源所用的 GUID 值，在 Package 的 DEC 檔和各個 *.c 檔中都找不到。
```
PackageList[9]: GUID=D9DCC5DF-4007-435E-9098-8970935504B2; size=0x855
        Package[0]: type=FORMS; size=0x1F6
        Package[1]: type=STRINGS; size=0x62B
        Package[2]: type=DEVICE_PATH; size=0x1C
        Package[3]: type=END; size=0x4
```

這個 GUID 的值和 Module 的 INF 檔中的 `FILE_GUID` 相同，詳見 https://github.com/tianocore/edk2/blob/master/OvmfPkg/PlatformDxe/Platform.inf
```
[Defines]
  ...
  BASE_NAME                      = PlatformDxe
  FILE_GUID                      = D9DCC5DF-4007-435E-9098-8970935504B2
  ...
  
```

要如何在 C 程式碼中取得這個 GUID？使用 EDK II 建置系統就很簡單。建置工具會將 INF 檔中的 `FILE_GUID` 和其他幾個值自動寫入 AutoGen 產生的檔案，實作見 https://github.com/tianocore/edk2/blob/master/BaseTools/Source/Python/AutoGen/GenC.py
```
def CreateHeaderCode(Info, AutoGenC, AutoGenH):
    ...
    #
    # Publish the CallerId Guid
    #
    AutoGenC.Append('\nGLOBAL_REMOVE_IF_UNREFERENCED GUID gEfiCallerIdGuid = %s;\n' % GuidStringToGuidStructureString(Info.Guid))
    AutoGenC.Append('\nGLOBAL_REMOVE_IF_UNREFERENCED GUID gEdkiiDscPlatformGuid = %s;\n' % GuidStringToGuidStructureString(Info.PlatformInfo.Guid))
    AutoGenC.Append('\nGLOBAL_REMOVE_IF_UNREFERENCED CHAR8 *gEfiCallerBaseName = "%s";\n' % Info.Name)
```

可以在 `Build/OvmfX64/RELEASE_GCC5/X64/OvmfPkg/PlatformDxe/Platform/DEBUG/AutoGen.h` 查看這些變數的宣告。
```
extern GUID  gEfiCallerIdGuid;
extern GUID  gEdkiiDscPlatformGuid;
extern CHAR8 *gEfiCallerBaseName;

#define EFI_CALLER_ID_GUID \
  {0xD9DCC5DF, 0x4007, 0x435E, {0x90, 0x98, 0x89, 0x70, 0x93, 0x55, 0x04, 0xB2}}
#define EDKII_DSC_PLATFORM_GUID \
  {0x5a9e7754, 0xd81b, 0x49ea, {0x85, 0xad, 0x69, 0xea, 0xa7, 0xb1, 0x53, 0x9b}}
```

再到 `Build/OvmfX64/RELEASE_GCC5/X64/OvmfPkg/PlatformDxe/Platform/DEBUG/AutoGen.c` 查看對應的定義。
```
GLOBAL_REMOVE_IF_UNREFERENCED GUID gEfiCallerIdGuid = {0xD9DCC5DF, 0x4007, 0x435E, {0x90, 0x98, 0x89, 0x70, 0x93, 0x55, 0x04, 0xB2}};

GLOBAL_REMOVE_IF_UNREFERENCED GUID gEdkiiDscPlatformGuid = {0x5a9e7754, 0xd81b, 0x49ea, {0x85, 0xad, 0x69, 0xea, 0xa7, 0xb1, 0x53, 0x9b}};

GLOBAL_REMOVE_IF_UNREFERENCED CHAR8 *gEfiCallerBaseName = "PlatformDxe";
```

每個 Module 的 AutoGen 檔案中都有以下三個變數，我們自己寫的 Module 也不例外。
- `gEfiCallerIdGuid` 取自 Module 的 INF 檔中的 `FILE_GUID`。
- `gEdkiiDscPlatformGuid` 取自建置該 Module 所用的 DSC 檔中的 `PLATFORM_GUID`。
- `gEfiCallerBaseName` 取自 Module 的 INF 檔中的 `BASE_NAME`，以 ASCII 字串儲存。

以下可以看到實際使用 `gEfiCallerIdGuid` 的程式碼，來源為 https://github.com/tianocore/edk2/blob/master/OvmfPkg/PlatformDxe/Platform.c
```
EFI_STATUS
EFIAPI
PlatformInit (
  IN  EFI_HANDLE        ImageHandle,
  IN  EFI_SYSTEM_TABLE  *SystemTable
  )
  ...
  mInstalledPackages = HiiAddPackages (
                         &gEfiCallerIdGuid,  // PackageListGuid
                         ImageHandle,        // associated DeviceHandle
                         PlatformDxeStrings, // 1st package
                         PlatformFormsBin,   // 2nd package
                         NULL                // terminator
                         );
  ...
```

我在這版 EDK II 原始碼中沒看到使用 `gEdkiiDscPlatformGuid` 的例子，不過它的用法和其他 GUID 相同。

至於 `gEfiCallerBaseName`，則經常用來印出除錯訊息。
```
DEBUG ((DEBUG_ERROR, "%a: %a: MyFunction(): %r\n",  gEfiCallerBaseName, __FUNCTION__, Status));
```
由於 `gEfiCallerBaseName` 採用 ASCII 編碼（`=CHAR8*`），印出時要使用 `%a` 格式指定符。

