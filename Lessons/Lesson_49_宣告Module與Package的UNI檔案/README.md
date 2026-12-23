# Lesson 49｜使用 `MODULE_UNI_FILE`、`PACKAGE_UNI_FILE` 和 `[UserExtensions.TianoCore."ExtraFiles"]` 宣告 UNI 檔案

[回到課程目錄](../../README.md#課程目錄)

上一課將存放字串的 UNI 檔宣告在 Application 的 INF 檔裡的 `Sources` 區段。
```
[Sources]
  ...
  Strings.uni
```
在 EDK II 原始碼中，還會看到其他幾種引入 UNI 檔的方式。
- 在 INF 檔中指定 `MODULE_UNI_FILE` 的值。
- 列在 INF 檔的 `[UserExtensions.TianoCore."ExtraFiles"]` 區段。
- 在 DEC 檔中指定 `PACKAGE_UNI_FILE` 的值。
- 列在 DEC 檔的 `[UserExtensions.TianoCore."ExtraFiles"]` 區段。

最重要的是，EDK II 建置工具不會處理以上述方式引入的 UNI 檔！這些檔案與 UEFI Packaging Specification（<https://uefi.org/sites/default/files/resources/Dist_Package_Spec_1_1.pdf>）有關，供 `The Intel(R) UEFI Packaging Tool` 使用。如果沒有用這個工具散布 Package，就可以略過這些檔案。

我自己也沒用這個工具，因此不深入介紹細節。以下用幾個例子說明這些檔案的內容。

# INF 檔中的 MODULE_UNI_FILE 和 [UserExtensions.TianoCore."ExtraFiles"]

先看 https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/ResetSystemPei/ResetSystemPei.inf
```
[Defines]
 ...
 MODULE_UNI_FILE                = ResetSystemPei.uni

...

[UserExtensions.TianoCore."ExtraFiles"]
  ResetSystemPeiExtra.uni
```
`MODULE_UNI_FILE` 指定的 UNI 檔通常和 INF 檔使用相同的主檔名。

這類檔案通常只包含兩個字串，分別是 `STR_MODULE_ABSTRACT` 和 `STR_MODULE_DESCRIPTION`。
範例見 https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/ResetSystemPei/ResetSystemPei.uni
```
#string STR_MODULE_ABSTRACT             #language en-US "Implements Reset2, ResetFilter and ResetHandler PPIs"

#string STR_MODULE_DESCRIPTION          #language en-US "This driver implements Reset2, ResetFilter and ResetHandler PPIs."
```

`[UserExtensions.TianoCore."ExtraFiles"]` 區段中的 UNI 檔通常會在 INF 的主檔名後加上 `Extra`。

這類檔案通常只包含一個字串 `STR_PROPERTIES_MODULE_NAME`。
範例見 https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/ResetSystemPei/ResetSystemPeiExtra.uni
```
#string STR_PROPERTIES_MODULE_NAME
#language en-US
"Reset System PEIM"
```

# DEC 檔中的 PACKAGE_UNI_FILE 和 [UserExtensions.TianoCore."ExtraFiles"]

以下以這份檔案為例。 https://github.com/tianocore/edk2/blob/master/MdeModulePkg/MdeModulePkg.dec
```
[Defines]
  PACKAGE_UNI_FILE = MdeModulePkg.uni

...

[UserExtensions.TianoCore."ExtraFiles"]
  MdeModulePkgExtra.uni
```
可以看到，命名方式和 INF 檔中的做法類似。
- `PACKAGE_UNI_FILE` 指定的檔案與 DEC 檔使用相同的主檔名。
- `[UserExtensions.TianoCore."ExtraFiles"]` 區段中宣告的檔案則在主檔名後加上 `Extra`。

檔案內容也與 INF 對應的 UNI 檔類似，差別在於字串 Token 名稱中的 `<MODULE>` 都換成了 `<PACKAGE>`。

- MdeModulePkg.uni (https://github.com/tianocore/edk2/blob/master/MdeModulePkg/MdeModulePkg.uni)
```
#string STR_PACKAGE_ABSTRACT            #language en-US "Provides the modules that conform to UEFI/PI Industry standards"

#string STR_PACKAGE_DESCRIPTION         #language en-US "It also provides the definitions (including PPIs/PROTOCOLs/GUIDs and library classes) and libraries instances, which are used for those modules."
```
- MdeModulePkgExtra.uni (https://github.com/tianocore/edk2/blob/master/MdeModulePkg/MdeModulePkgExtra.uni)
```
#string STR_PROPERTIES_PACKAGE_NAME
#language en-US
"MdeModule package"
```

此外，MdeModulePkg.uni 也包含一些用來說明 PCD 的字串。
```
#string STR_gEfiMdeModulePkgTokenSpaceGuid_PcdProgressCodeOsLoaderLoad_PROMPT  #language en-US "Progress Code for OS Loader LoadImage start."

#string STR_gEfiMdeModulePkgTokenSpaceGuid_PcdProgressCodeOsLoaderLoad_HELP  #language en-US "Progress Code for OS Loader LoadImage start.<BR><BR>\n"
                                                                                             "PROGRESS_CODE_OS_LOADER_LOAD   = (EFI_SOFTWARE_DXE_BS_DRIVER | (EFI_OEM_SPECIFIC | 0x00000000)) = 0x03058000<BR>"

#string STR_gEfiMdeModulePkgTokenSpaceGuid_ERR_80000003 #language en-US "Incorrect progress code provided."
```

# 結語

再提醒一次，建置工具不會處理這幾類 UNI 檔。不過，EDK II 原始碼中隨處可見這些檔案，因此值得先認識它們的用途。
