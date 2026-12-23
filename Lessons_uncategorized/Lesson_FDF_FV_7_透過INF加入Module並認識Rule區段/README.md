# FDF FV 7｜透過 INF 檔案將 Module 加入 FDF，認識 `Rule` 區段

[回到課程目錄](../../README.md#課程目錄)

來看看 UEFI 如何從 Flash 載入 Module。

Foundation 會檢查自己的 Firmware Volume（FV），載入特定類型的 Module。例如，DXE Foundation 會載入 `EFI_FV_FILETYPE_DRIVER=0x07`（DXE Driver）。載入後，DXE Foundation 將執行權交給 Module 中的 `EFI_SECTION_PE32=0x10`（PE32+ 可執行映像檔）。還記得規格要求這類檔案必須有這種 Section。

如何將這類檔案加入 Flash 映像檔？可以用以下寫法。
```
FILE DRIVER = 15c658f6-eb5c-4b8f-b232-d6bd7368a73e {
  SECTION PE32 = $(WORKDIR)/Build/UefiLessonsPkg/RELEASE_GCC5/X64/SimplestApp.efi
}
```
為了避免寫死路徑，可以使用各種建置巨集。
```
FILE DRIVER = 15c658f6-eb5c-4b8f-b232-d6bd7368a73e {
  SECTION PE32 = $(OUTPUT_DIRECTORY)/$(TARGET)_$(TOOL_CHAIN_TAG)/$(ARCH)/SimplestApp.efi
}
```
但若 Flash 映像檔需要大量 Module，就會出現許多重複的程式碼。

此外，這裡還得指定檔案類型和 Section，兩者都必須符合實際的 Module 類型。這代表我們得先查看 Module 本身，日後若有變更，還得記得同步更新 FDF 中的 Section。這樣的相依關係不易維護。

最後，還得在每份納入這個 Module 的 FDF 中重複填入檔案 GUID。

好在 EDK II 還有另一種做法！

除了使用 `*.inf` 建置後產生的 `*.efi` 檔，也可以直接引用 `*.inf`。
```
[FV.SimpleVolume]
FvAlignment        = 16

INF UefiLessonsPkg/SimplestApp/SimplestApp.inf
```
這很合理，因為 `*.inf` 已經包含編譯方式、Module 類型（`MODULE_TYPE`）和檔案 GUID（`FILE_GUID`）。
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

若直接用剛才的 FDF 建置 Flash 映像檔，會遇到以下錯誤。
```
build.py...
 : error F003: Don't Find common rule RULE.COMMON.UEFI_APPLICATION for INF UefiLessonsPkg/SimplestApp/SimplestApp.inf
```

EDK II 透過 `rule` 機制從 Module 的 INF 產生 FFS 檔案。錯誤訊息指出 FDF 缺少適用於這個 Module（類型為 `UEFI_APPLICATION`）的規則。

來寫一條這樣的規則。
```
[Rule.Common.UEFI_APPLICATION]
  FILE APPLICATION = $(NAMED_GUID) {
    PE32     PE32                    $(INF_OUTPUT)/$(MODULE_NAME).efi
  }
```
每納入一個 `*.inf` 檔，只要其中指定 `MODULE_TYPE = UEFI_APPLICATION`，就在 FFS 中加入一個 `FILE`，類型為 `APPLICATION`。

檔名取自 `FILE_GUID`，這個值定義在 `*.inf` 中。這就是 `$(NAMED_GUID)` 的意義。

檔案中有一個 `PE32` Section，內容為建置 Module 所產生的 `$(INF_OUTPUT)/$(MODULE_NAME).efi`。`MODULE_NAME` 取自 `BASE_NAME`，後者定義在 `*.inf` 中。`INF_OUTPUT` 則依建置方式而定。本例展開後如下。
```
Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/SimplestApp/SimplestApp/OUTPUT/SimplestApp.efi
```
這和先前在檔案中定義 Section 的語法很像，只是省略 `SECTION` 關鍵字，並寫了兩次 `PE32`。各欄位的意義如下。
```
<SectionType> <SectionFileType> <File>
```
- `<SectionType>` 是先前用過的標準 Section 類型。
- `<SectionFileType>` 比較特別，稍後說明。
- `<File>` 是 Section 資料的檔案路徑。

`<SectionFileType>` 是 EDK II 建置系統的參數，通常和 `<SectionType>` 相同。`RAW` Section 是例外，還可以填 `BIN`、`ASL` 或 `ACPI`。介紹二進位 Module 時會再說明。現在先填入與 `<SectionType>` 相同的值即可。

套用這條規則就能建置映像檔。要檢查產生的 `FV`，可使用 `VolInfo`。
```
$ VolInfo Build/UefiLessonsPkg/RELEASE_GCC5/FV/SIMPLEVOLUME.Fv -x Build/UefiLessonsPkg/RELEASE_GCC5/FV/Guid.xref
VolInfo Version 1.0 Build Developer Build based on Revision: Unknown
%36s %511s
ParseGuidBaseNameFile: Build/UefiLessonsPkg/RELEASE_GCC5/FV/Guid.xref
Signature:        _FVH (4856465F)
Attributes:       40800
       EFI_FVB2_ERASE_POLARITY
       EFI_FVB2_ALIGNMENT_16
Header Length:         0x00000048
File System ID:        8c8ce578-8a3d-4f1c-9935-896185c32dd3
Revision:              0x0002
Number of Blocks:      0x00000428
Block Length:          0x00000001
Total Volume Size:     0x00000428
============================================================
File Name:        4A298956-FBE0-47FB-AE3A-2D5A0A959A26  SimplestApp
File Offset:      0x00000048
File Length:      0x000003DC
File Attributes:  0x00
File State:       0xF8
        EFI_FILE_DATA_VALID
File Type:        0x09  EFI_FV_FILETYPE_APPLICATION
------------------------------------------------------------
  Type:  EFI_SECTION_PE32
  Size:  0x000003C4
There are a total of 1 files in this FV
```
結果完全符合預期。

若要再納入一個 `UEFI_APPLICATION` Module，只要多加一個 `*.inf` 到 `FV` 即可。
```
[FV.SimpleVolume]
FvAlignment        = 16

INF UefiLessonsPkg/SimplestApp/SimplestApp.inf
INF UefiLessonsPkg/HelloWorld/HelloWorld.inf
```

用 `VolInfo` 查看這次的結果，可以看到 FV 中有兩個檔案，各有一個 PE32 Section。
```
$ VolInfo Build/UefiLessonsPkg/RELEASE_GCC5/FV/SIMPLEVOLUME.Fv -x Build/UefiLessonsPkg/RELEASE_GCC5/FV/Guid.xref
VolInfo Version 1.0 Build Developer Build based on Revision: Unknown
%36s %511s
ParseGuidBaseNameFile: Build/UefiLessonsPkg/RELEASE_GCC5/FV/Guid.xref
Signature:        _FVH (4856465F)
Attributes:       40800
       EFI_FVB2_ERASE_POLARITY
       EFI_FVB2_ALIGNMENT_16
Header Length:         0x00000048
File System ID:        8c8ce578-8a3d-4f1c-9935-896185c32dd3
Revision:              0x0002
Number of Blocks:      0x00001B88
Block Length:          0x00000001
Total Volume Size:     0x00001B88
============================================================
File Name:        4A298956-FBE0-47FB-AE3A-2D5A0A959A26  SimplestApp
File Offset:      0x00000048
File Length:      0x000003DC
File Attributes:  0x00
File State:       0xF8
        EFI_FILE_DATA_VALID
File Type:        0x09  EFI_FV_FILETYPE_APPLICATION
------------------------------------------------------------
  Type:  EFI_SECTION_PE32
  Size:  0x000003C4
============================================================
File Name:        2E55FA38-F148-42D3-AF90-1BE247323E30  HelloWorld
File Offset:      0x00000428
File Length:      0x0000175C
File Attributes:  0x00
File State:       0xF8
        EFI_FILE_DATA_VALID
File Type:        0x09  EFI_FV_FILETYPE_APPLICATION
------------------------------------------------------------
  Type:  EFI_SECTION_PE32
  Size:  0x00001744
There are a total of 2 files in this FV
```

透過規則也能輕鬆加入其他 Section。例如，加入 `UI` Section，以 `MODULE_NAME` 巨集的值作為內容，套用至每個由 `UEFI_APPLICATION` Module 建置而成的檔案。規則中同樣可以直接初始化 `UI` Section。
```
[Rule.Common.UEFI_APPLICATION]
  FILE APPLICATION = $(NAMED_GUID) {
    PE32     PE32                    $(INF_OUTPUT)/$(MODULE_NAME).efi
    UI       STRING="$(MODULE_NAME)"
  }
```
從 `VolInfo` 的輸出可見，每個檔案都多了 `EFI_SECTION_USER_INTERFACE` Section，並填入對應的字串。
```
$ VolInfo Build/UefiLessonsPkg/RELEASE_GCC5/FV/SIMPLEVOLUME.Fv -x Build/UefiLessonsPkg/RELEASE_GCC5/FV/Guid.xref
VolInfo Version 1.0 Build Developer Build based on Revision: Unknown
%36s %511s
ParseGuidBaseNameFile: Build/UefiLessonsPkg/RELEASE_GCC5/FV/Guid.xref
Signature:        _FVH (4856465F)
Attributes:       40800
       EFI_FVB2_ERASE_POLARITY
       EFI_FVB2_ALIGNMENT_16
Header Length:         0x00000048
File System ID:        8c8ce578-8a3d-4f1c-9935-896185c32dd3
Revision:              0x0002
Number of Blocks:      0x00001BB8
Block Length:          0x00000001
Total Volume Size:     0x00001BB8
============================================================
File Name:        4A298956-FBE0-47FB-AE3A-2D5A0A959A26  SimplestApp
File Offset:      0x00000048
File Length:      0x000003F8
File Attributes:  0x00
File State:       0xF8
        EFI_FILE_DATA_VALID
File Type:        0x09  EFI_FV_FILETYPE_APPLICATION
------------------------------------------------------------
  Type:  EFI_SECTION_PE32
  Size:  0x000003C4
------------------------------------------------------------
  Type:  EFI_SECTION_USER_INTERFACE
  Size:  0x0000001C
  String: SimplestApp
============================================================
File Name:        2E55FA38-F148-42D3-AF90-1BE247323E30  HelloWorld
File Offset:      0x00000440
File Length:      0x00001776
File Attributes:  0x00
File State:       0xF8
        EFI_FILE_DATA_VALID
File Type:        0x09  EFI_FV_FILETYPE_APPLICATION
------------------------------------------------------------
  Type:  EFI_SECTION_PE32
  Size:  0x00001744
------------------------------------------------------------
  Type:  EFI_SECTION_USER_INTERFACE
  Size:  0x0000001A
  String: HelloWorld
There are a total of 2 files in this FV
```

另一個常用的 Section 是 `VERSION`，也一起加進來。
```
[Rule.Common.UEFI_APPLICATION]
  FILE APPLICATION = $(NAMED_GUID) {
    PE32     PE32                    $(INF_OUTPUT)/$(MODULE_NAME).efi
    UI       STRING="$(MODULE_NAME)"
    VERSION  STRING="$(INF_VERSION)" BUILD_NUM=$(BUILD_NUMBER)
  }
```

這次 `VolInfo` 的輸出如下。
```
$ VolInfo Build/UefiLessonsPkg/RELEASE_GCC5/FV/SIMPLEVOLUME.Fv -x Build/UefiLessonsPkg/RELEASE_GCC5/FV/Guid.xref
VolInfo Version 1.0 Build Developer Build based on Revision: Unknown
%36s %511s
ParseGuidBaseNameFile: Build/UefiLessonsPkg/RELEASE_GCC5/FV/Guid.xref
Signature:        _FVH (4856465F)
Attributes:       40800
       EFI_FVB2_ERASE_POLARITY
       EFI_FVB2_ALIGNMENT_16
Header Length:         0x00000048
File System ID:        8c8ce578-8a3d-4f1c-9935-896185c32dd3
Revision:              0x0002
Number of Blocks:      0x00001BD8
Block Length:          0x00000001
Total Volume Size:     0x00001BD8
============================================================
File Name:        4A298956-FBE0-47FB-AE3A-2D5A0A959A26  SimplestApp
File Offset:      0x00000048
File Length:      0x00000406
File Attributes:  0x00
File State:       0xF8
        EFI_FILE_DATA_VALID
File Type:        0x09  EFI_FV_FILETYPE_APPLICATION
------------------------------------------------------------
  Type:  EFI_SECTION_PE32
  Size:  0x000003C4
------------------------------------------------------------
  Type:  EFI_SECTION_USER_INTERFACE
  Size:  0x0000001C
  String: SimplestApp
------------------------------------------------------------
  Type:  EFI_SECTION_VERSION
  Size:  0x0000000E
  Build Number:  0x0000
  Version String:  1.0
============================================================
File Name:        2E55FA38-F148-42D3-AF90-1BE247323E30  HelloWorld
File Offset:      0x00000450
File Length:      0x00001786
File Attributes:  0x00
File State:       0xF8
        EFI_FILE_DATA_VALID
File Type:        0x09  EFI_FV_FILETYPE_APPLICATION
------------------------------------------------------------
  Type:  EFI_SECTION_PE32
  Size:  0x00001744
------------------------------------------------------------
  Type:  EFI_SECTION_USER_INTERFACE
  Size:  0x0000001A
  String: HelloWorld
------------------------------------------------------------
  Type:  EFI_SECTION_VERSION
  Size:  0x0000000E
  Build Number:  0x0000
  Version String:  1.0
There are a total of 2 files in this FV
```

# Rule 區段名稱中的架構參數

我們先前的規則定義如下。
```
[Rule.Common.UEFI_APPLICATION]
```
第一個句點後的字代表目標架構。這裡填 `Common`，表示適用於所有架構。

可以驗證，使用以下規則也能成功建置。
```
[Rule.X64.UEFI_APPLICATION]
```
也可以為 IA32 架構另訂一條規則（原文誤寫為 `X32`）。

# 覆寫規則

可以針對個別 Module 指定另一條規則來覆寫原本的規則。先前 `SimplestApp.inf` 和 `HelloWorld.inf` 產生的檔案結構相同。現在另訂一條規則，只套用至其中一個 Module。
```
[FV.SimpleVolume]
FvAlignment        = 16

INF RuleOverride=MyCompressed UefiLessonsPkg/SimplestApp/SimplestApp.inf
INF UefiLessonsPkg/HelloWorld/HelloWorld.inf

[Rule.Common.UEFI_APPLICATION]
  FILE APPLICATION = $(NAMED_GUID) {
    PE32     PE32                    $(INF_OUTPUT)/$(MODULE_NAME).efi
    UI       STRING="$(MODULE_NAME)"
    VERSION  STRING="$(INF_VERSION)" BUILD_NUM=$(BUILD_NUMBER)
  }

[Rule.Common.UEFI_APPLICATION.MyCompressed]
  FILE APPLICATION = $(NAMED_GUID) {
    GUIDED EE4E5898-3914-4259-9D6E-DC7BD79403CF {                        # LzmaCompress
      PE32     PE32                    $(INF_OUTPUT)/$(MODULE_NAME).efi
      VERSION  STRING="$(INF_VERSION)" BUILD_NUM=$(BUILD_NUMBER)
    }
    UI       STRING="$(MODULE_NAME)"
  }
```

現在兩個 Module 產生的檔案結構就不同了。
```
$ VolInfo Build/UefiLessonsPkg/RELEASE_GCC5/FV/SIMPLEVOLUME.Fv -x Build/UefiLessonsPkg/RELEASE_GCC5/FV/Guid.xref
VolInfo Version 1.0 Build Developer Build based on Revision: Unknown
%36s %511s
ParseGuidBaseNameFile: Build/UefiLessonsPkg/RELEASE_GCC5/FV/Guid.xref
Signature:        _FVH (4856465F)
Attributes:       40800
       EFI_FVB2_ERASE_POLARITY
       EFI_FVB2_ALIGNMENT_16
Header Length:         0x00000048
File System ID:        8c8ce578-8a3d-4f1c-9935-896185c32dd3
Revision:              0x0002
Number of Blocks:      0x00001970
Block Length:          0x00000001
Total Volume Size:     0x00001970
============================================================
File Name:        4A298956-FBE0-47FB-AE3A-2D5A0A959A26  SimplestApp
File Offset:      0x00000048
File Length:      0x000001A0
File Attributes:  0x00
File State:       0xF8
        EFI_FILE_DATA_VALID
File Type:        0x09  EFI_FV_FILETYPE_APPLICATION
------------------------------------------------------------
  Type:  EFI_SECTION_GUID_DEFINED
  Size:  0x0000016B
  SectionDefinitionGuid:  ee4e5898-3914-4259-9d6e-dc7bd79403cf

  DataOffset:             0x0018
  Attributes:             0x0001
Decoding
/------------ Encapsulation section start -----------------\
------------------------------------------------------------
  Type:  EFI_SECTION_PE32
  Size:  0x000003C4
------------------------------------------------------------
  Type:  EFI_SECTION_VERSION
  Size:  0x0000000E
  Build Number:  0x0000
  Version String:  1.0
\------------ Encapsulation section end -------------------/
------------------------------------------------------------
  Type:  EFI_SECTION_USER_INTERFACE
  Size:  0x0000001C
  String: SimplestApp
============================================================
File Name:        2E55FA38-F148-42D3-AF90-1BE247323E30  HelloWorld
File Offset:      0x000001E8
File Length:      0x00001786
File Attributes:  0x00
File State:       0xF8
        EFI_FILE_DATA_VALID
File Type:        0x09  EFI_FV_FILETYPE_APPLICATION
------------------------------------------------------------
  Type:  EFI_SECTION_PE32
  Size:  0x00001744
------------------------------------------------------------
  Type:  EFI_SECTION_USER_INTERFACE
  Size:  0x0000001A
  String: HelloWorld
------------------------------------------------------------
  Type:  EFI_SECTION_VERSION
  Size:  0x0000000E
  Build Number:  0x0000
  Version String:  1.0
There are a total of 2 files in this FV
```

# APRIORI

若要將 Module 加入 `a priori` 檔案，只要把對應的 INF 放入 `APRIORI` 區塊。
```
APRIORI PEI {
  INF UefiLessonsPkg/MemoryInfo/MemoryInfo.inf
}

APRIORI DXE {
  INF UefiLessonsPkg/SimplestApp/SimplestApp.inf
  INF UefiLessonsPkg/HelloWorld/HelloWorld.inf
}
```
`VolInfo`:
```
$ VolInfo Build/UefiLessonsPkg/RELEASE_GCC5/FV/SIMPLEVOLUME.Fv -x Build/UefiLessonsPkg/RELEASE_GCC5/FV/Guid.xref
VolInfo Version 1.0 Build Developer Build based on Revision: Unknown
%36s %511s
ParseGuidBaseNameFile: Build/UefiLessonsPkg/RELEASE_GCC5/FV/Guid.xref
Signature:        _FVH (4856465F)
Attributes:       40800
       EFI_FVB2_ERASE_POLARITY
       EFI_FVB2_ALIGNMENT_16
Header Length:         0x00000048
File System ID:        8c8ce578-8a3d-4f1c-9935-896185c32dd3
Revision:              0x0002
Number of Blocks:      0x000000B8
Block Length:          0x00000001
Total Volume Size:     0x000000B8
============================================================
File Name:        1B45CC0A-156A-428A-AF62-49864DA0E6E6
File Offset:      0x00000048
File Length:      0x0000002C
File Attributes:  0x00
File State:       0xF8
        EFI_FILE_DATA_VALID
File Type:        0x02  EFI_FV_FILETYPE_FREEFORM
------------------------------------------------------------
  Type:  EFI_SECTION_RAW
  Size:  0x00000014

PEI APRIORI FILE:
D2CE1D65-603E-4B48-B3E1-FE65D5D0BCA8  MemoryInfo
============================================================
File Name:        FC510EE7-FFDC-11D4-BD41-0080C73C8881
File Offset:      0x00000078
File Length:      0x0000003C
File Attributes:  0x00
File State:       0xF8
        EFI_FILE_DATA_VALID
File Type:        0x02  EFI_FV_FILETYPE_FREEFORM
------------------------------------------------------------
  Type:  EFI_SECTION_RAW
  Size:  0x00000024

DXE APRIORI FILE:
4A298956-FBE0-47FB-AE3A-2D5A0A959A26  SimplestApp
2E55FA38-F148-42D3-AF90-1BE247323E30  HelloWorld
There are a total of 2 files in this FV
```

和先前一樣，在 `APRIORI` 區塊內定義檔案並不會將檔案本身加入 FFS。

這種語法甚至不需要先定義規則。等到要納入 Module 本身時，才需要對應的規則。

# 參考連結

- [https://edk2-docs.gitbook.io/edk-ii-fdf-specification/3_edk_ii_fdf_file_format/39_-rule-_sections](https://edk2-docs.gitbook.io/edk-ii-fdf-specification/3_edk_ii_fdf_file_format/39_-rule-_sections)

