> 本版採用台灣繁體中文，保留英文專有名詞與範例程式碼。原作出自 [Kostr/UEFI-Lessons](https://github.com/Kostr/UEFI-Lessons)。

本系列帶你在 Linux 上使用 [EDKII](https://github.com/tianocore/edk2) 開始撰寫 UEFI 程式。

# 課程目錄

- [Lesson 00](Lessons/Lesson_00)　EDKII 入門，編譯 OVMF 並在 QEMU 執行
- [Lesson 01](Lessons/Lesson_01)　建立最簡單的應用程式並在 OVMF 執行
- [Lesson 02](Lessons/Lesson_02)　建立最簡單的 Package
- [Lesson 03](Lessons/Lesson_03)　使用 SystemTable 提供的服務撰寫 `HelloWorld` 應用程式
- [Lesson 04](Lessons/Lesson_04)　使用 edk2 的 Library 簡化 `HelloWorld`
- [Lesson 05](Lessons/Lesson_05)　利用 `Conf` 目錄裡的檔案簡化建置指令
- [Lesson 06](Lessons/Lesson_06)　Handle／Protocol 資料庫內部結構（一）基本概念與直接讀取應用程式的 ImageHandle
- [Lesson 07](Lessons/Lesson_07)　Handle／Protocol 資料庫內部結構（二）直接讀取應用程式的 Protocol
- [Lesson 08](Lessons/Lesson_08)　使用 `HandleProtocol` API 取得 `ImageHandle` 上各個 Protocol 的資訊
- [Lesson 09](Lessons/Lesson_09)　使用 `ProtocolsPerHandle` API 列出 ImageHandle 上的 Protocol
- [Lesson 10](Lessons/Lesson_10)　`EFI_STATUS` 型別與 `EFI_ERROR` 巨集
- [Lesson 11](Lessons/Lesson_11)　取得 EFI 記憶體配置資訊
- [Lesson 12](Lessons/Lesson_12)　認識 `EFI_SHELL_PARAMETERS_PROTOCOL`，將 EFI 記憶體配置轉成 Linux 核心的顯示格式
- [Lesson 13](Lessons/Lesson_13)　認識 `ShellAppMain` Entry Point
- [Lesson 14](Lessons/Lesson_14)　使用 `gRT->GetNextVariableName` API 取得所有變數名稱與 GUID
- [Lesson 15](Lessons/Lesson_15)　使用 `gRT->GetVariable` API 取得並解析開機變數（BootOrder／BootCurrent／BootXXXX）
- [Lesson 16](Lessons/Lesson_16)　仿照 UEFI Shell 應用程式，在 OVMF 映像檔內建立自己的開機選項
- [Lesson 17](Lessons/Lesson_17)　在開機選項的應用程式中加入 `WaitForEvent` 函式，讓我們在開機時看得見輸出
- [Lesson 18](Lessons/Lesson_18)　使用 `ReadKeyStroke` 函式處理使用者輸入
- [Lesson 19](Lessons/Lesson_19)　使用 `bcfg` 指令修改開機選項
- [Lesson 20](Lessons/Lesson_20)　Platform Configuration Database (PCD) 入門，宣告並讀取簡單的 FixedAtBuild PCD
- [Lesson 21](Lessons/Lesson_21)　PCD 的覆寫順序
- [Lesson 22](Lessons/Lesson_22)　比較 FeatureFlag PCD 與 BOOLEAN 型別的 FixedAtBuild PCD
- [Lesson 23](Lessons/Lesson_23)　認識 PatchableInModule PCD，使用 `GenPatchPcdTable` 與 `PatchPcdValue` 工具修改其值
- [Lesson 24](Lessons/Lesson_24)　認識 Dynamic／DynamicEx PCD
- [Lesson 25](Lessons/Lesson_25)　進一步認識 PCD
- [Lesson 26](Lessons/Lesson_26)　查看 `EFI_CONFIGURATION_TABLE` 指向的資料表
- [Lesson 27](Lessons/Lesson_27)　使用 `dmem`、`EFI_SMBIOS_PROTOCOL` 與 `smbiosview` 取得 SMBIOS 資訊
- [Lesson 28](Lessons/Lesson_28)　透過 `EFI_SHELL_PROTOCOL` 取得 ACPI 資料表並存成檔案
- [Lesson 29](Lessons/Lesson_29)　使用 `EFI_ACPI_SDT_PROTOCOL` 和 `ShellLib` 將 ACPI BGRT 裡的圖片存成 BMP 檔
- [Lesson 30](Lessons/Lesson_30)　使用 `LocateHandleBuffer` 和 `OpenProtocol` 找出系統中所有的 PCI Root Bridge，再透過 `EFI_PCI_ROOT_BRIDGE_IO_PROTOCOL` 取得系統中所有的 PCI Function
- [Lesson 31](Lessons/Lesson_31)　使用 `pci.ids` 資料庫查詢 PCI Vendor／Device 資訊，練習 `ShellLib` 與 `PrintLib` 的函式
- [Lesson 32](Lessons/Lesson_32)　使用 `EFI_PCI_IO_PROTOCOL` 顯示 PCI Option ROM 映像檔
- [Lesson 33](Lessons/Lesson_33)　使用 `EfiRom` 工具解析及建立 PCI Option ROM 映像檔
- [Lesson 34](Lessons/Lesson_34)　建立簡單的 UEFI Driver，透過 UEFI Shell 的 `load` 和 `unload` 指令載入及卸載 Driver 映像檔
- [Lesson 35](Lessons/Lesson_35)　建立簡單的 Library 並在應用程式中使用
- [Lesson 36](Lessons/Lesson_36)　Library 的 Constructor、Destructor 與 `NULL` Library
- [Lesson 37](Lessons/Lesson_37)　探討如何在 Shell 中加入 `acpiview` 指令的功能
- [Lesson 38](Lessons/Lesson_38)　建立及使用自訂 Protocol，認識 `InstallMultipleProtocolInterfaces` 與 `UninstallMultipleProtocolInterfaces` 函式
- [Lesson 39](Lessons/Lesson_39)　使用 `RegisterKeyNotify` 與 `UnregisterKeyNotify` 函式撰寫支援快速鍵的 Driver
- [Lesson 40](Lessons/Lesson_40)　認識 `Key####` NVRAM 變數
- [Lesson 41](Lessons/Lesson_41)　剖析 `DEBUG` 的輸出機制、`EFI_D_*` 記錄等級及控制 `DEBUG` 的各項 PCD，取得並解析 OVMF 開機記錄
- [Lesson 42](Lessons/Lesson_42)　使用 GDB 為 Driver、應用程式和 OVMF 本身除錯
- [Lesson 43](Lessons/Lesson_43)　HII 入門，撰寫應用程式顯示 HII 資料庫內容
- [Lesson 44](Lessons/Lesson_44)　剖析 HII 資料庫的內部結構
- [Lesson 45](Lessons/Lesson_45)　直接使用 `NewPackageList`（`EFI_HII_DATABASE_PROTOCOL`）發布含 String Package 的 HII Package List（一）產生 Package List 資料的共通原理
- [Lesson 46](Lessons/Lesson_46)　直接使用 `NewPackageList`（`EFI_HII_DATABASE_PROTOCOL`）發布含 String Package 的 HII Package List（二）產生 String Package 資料
- [Lesson 47](Lessons/Lesson_47)　直接使用 `NewPackageList`（`EFI_HII_DATABASE_PROTOCOL`）發布含 String Package 的 HII Package List（三）整合前兩課，呼叫 `NewPackageList` 和 `GetString`
- [Lesson 48](Lessons/Lesson_48)　使用 `UNI` 檔案與 `HiiLib` 發布及操作 HII String Package
- [Lesson 49](Lessons/Lesson_49)　使用 `MODULE_UNI_FILE`、`PACKAGE_UNI_FILE` 和 `[UserExtensions.TianoCore."ExtraFiles"]` 宣告 UNI 檔案
- [Lesson 50](Lessons/Lesson_50)　使用 `UEFI_HII_RESOURCE_SECTION` 發布含 String Package 的 HII Package List
- [Lesson 51](Lessons/Lesson_51)　替 UEFI 應用程式加入說明，了解 Shell 的 `-?`、`help` 如何運作，以及 `EFI_SHELL_GET_HELP_TEXT` 函式與 `EFI_SHELL_PROTOCOL` 的關係
- [Lesson 52](Lessons/Lesson_52)　加入俄文字型（一）分析 `EFI_NARROW_GLYPH` 和 `EFI_WIDE_GLYPH` 格式，從 *.woff 字型檔建立字形陣列
- [Lesson 53](Lessons/Lesson_53)　加入俄文字型（二）建立 `EFI_HII_SIMPLE_FONT_PACKAGE` 並加入 HII 資料庫
- [Lesson 54](Lessons/Lesson_54)　透過 `NewString`、`SetString`（`EFI_HII_STRING_PROTOCOL`）動態加入其他語言的 String Package
- [Lesson 55](Lessons/Lesson_55)　嘗試修改 `PlatformLangCodes` EFI 變數來動態新增語言，了解 `EDKII_VARIABLE_POLICY_PROTOCOL` 如何保護變數
- [Lesson 56](Lessons/Lesson_56)　在程式碼中取得 Module 的 `FILE_GUID` 和 `BASE_NAME`，認識自動產生的變數 `gEfiCallerIdGuid`、`gEdkiiDscPlatformGuid` 和 `gEfiCallerBaseName`
- [Lesson 57](Lessons/Lesson_57)　使用 VFR 建立簡單的表單，以 `EFI_FORM_BROWSER2_PROTOCOL.SendForm()` 顯示表單並分析 IFR 資料
- [Lesson 58](Lessons/Lesson_58)　認識 VFR 的 `subtitle` 與 `text` 元素
- [Lesson 59](Lessons/Lesson_59)　撰寫應用程式，依 Package List GUID 顯示 HII 表單，再將簡單的表單應用程式改寫成 UEFI Driver
- [Lesson 60](Lessons/Lesson_60)　使用 `gRT->SetVariable()` 函式建立與刪除 UEFI 變數，探討變數屬性及 `dmpstore` 指令的實際用法
- [Lesson 61](Lessons/Lesson_61)　使用 `dmpstore` 指令將變數存檔或從檔案載入，撰寫應用程式重新計算 `dmpstore` 匯出檔的 CRC32 檢查碼
- [Lesson 62](Lessons/Lesson_62)　UEFI `Device path` 的結構、動態與靜態 Device Path，以及如何逐一走訪
- [Lesson 63](Lessons/Lesson_63)　建立含核取方塊的 HII 表單（一）撰寫 `checkbox` 與 `efivarstore` 元素的 VFR 程式碼
- [Lesson 64](Lessons/Lesson_64)　建立含核取方塊的 HII 表單（二）補齊 `efivarstore` 正常運作所需的程式碼
- [Lesson 65](Lessons/Lesson_65)　其他 VFR 輸入元素（一）`numeric`
- [Lesson 66](Lessons/Lesson_66)　其他 VFR 輸入元素（二）`string`
- [Lesson 67](Lessons/Lesson_67)　其他 VFR 輸入元素（三）`date` 與 `time`
- [Lesson 68](Lessons/Lesson_68)　其他 VFR 輸入元素（四）`oneof` 與 `orderedlist`
- [Lesson 69](Lessons/Lesson_69)　VFR 條件關鍵字 `suppressif`、`grayoutif`、`disableif`、`warningif`、`nosubmitif` 與 `inconsistentif`
- [Lesson 70](Lessons/Lesson_70)　VFR 常數與運算子，使用內建的 `ideqval`、`ideqvallist`、`ideqid`、`questionref` 和 `pushthis` 撰寫基本條件式
- [Lesson 71](Lessons/Lesson_71)　VFR 內建的基本字串操作 `stringref`、`toupper`、`tolower` 與 `length`
- [Lesson 72](Lessons/Lesson_72)　使用 `label` 關鍵字在 HII 表單中動態加入元素
- [Lesson 73](Lessons/Lesson_73)　使用 `default`、`defaultstore` 和 `resetbutton` 關鍵字設定 VFR Question 的預設值
_____
- [Lesson XX](Lessons_uncategorized/Lesson_RegisterProtocolNotify)　使用 `EFI_BOOT_SERVICES.RegisterProtocolNotify()` 與 `EfiCreateProtocolNotifyEvent` 函式註冊 Protocol 安裝時的回呼
- [Lesson XX](Lessons_uncategorized/Lesson_Configuration_Language_1)　UEFI Configuration Language　使用 `EFI_HII_CONFIG_ROUTING_PROTOCOL.ExportConfig()` 函式列出目前 HII 資料庫的設定
- [Lesson XX](Lessons_uncategorized/Lesson_Configuration_Language_2)　UEFI Configuration Language　撰寫函式，讓設定字串更容易閱讀
- [Lesson XX](Lessons_uncategorized/Lesson_Configuration_Language_3)　UEFI Configuration Language　透過 `EFI_HII_CONFIG_ROUTING_PROTOCOL.ExtractConfig()` 函式擷取個別表單元素的設定
- [Lesson XX](Lessons_uncategorized/Lesson_Configuration_Language_4)　UEFI Configuration Language　在自訂表單中探討 `ExtractConfig` 的請求語法
- [Lesson XX](Lessons_uncategorized/Lesson_Configuration_Language_5)　UEFI Configuration Language　使用 `EFI_HII_CONFIG_ROUTING_PROTOCOL.RouteConfig()` 函式修改表單資料
- [Lesson XX](Lessons_uncategorized/Lesson_Configuration_Language_6)　UEFI Configuration Language　認識 Keyword Handler Protocol，使用 `EFI_CONFIG_KEYWORD_HANDLER_PROTOCOL.GetData()` 函式取得關鍵字的值
- [Lesson XX](Lessons_uncategorized/Lesson_Configuration_Language_7)　UEFI Configuration Language　為表單元素加入關鍵字，使用 `EFI_CONFIG_KEYWORD_HANDLER_PROTOCOL.SetData()` 函式修改關鍵字對應的資料
- [Lesson XX](Lessons_uncategorized/Lesson_Configuration_Language_8)　使用 `HiiSetToDefaults` 函式，無須使用者操作即可將表單元素還原成預設值
- [Lesson XX](Lessons_uncategorized/Lesson_Varstore_1)　建立使用 `Buffer Storage` 的 Driver（一）`varstore` 元素與 `EFI_HII_CONFIG_ACCESS_PROTOCOL`
- [Lesson XX](Lessons_uncategorized/Lesson_Varstore_2)　建立使用 `Buffer Storage` 的 Driver（二）探討 `ExtractConfig`、`RouteConfig` 與 `Callback` 的呼叫時機與方式
- [Lesson XX](Lessons_uncategorized/Lesson_Varstore_3)　建立使用 `Buffer Storage` 的 Driver（三）透過 `BlockToConfig()` 與 `ConfigToBlock()` 處理設定請求
- [Lesson XX](Lessons_uncategorized/Lesson_Varstore_4)　建立使用 `Buffer Storage` 的 Driver（四）讓 `ExtractConfig()` 函式符合 UEFI 規格
- [Lesson XX](Lessons_uncategorized/Lesson_Varstore_5)　探討 Form Browser 何時及如何呼叫 `EFI_HII_CONFIG_ROUTING_PROTOCOL.Callback()` 函式
- [Lesson XX](Lessons_uncategorized/Lesson_Varstore_6)　edk2 的快顯視窗，使用 `EFI_HII_POPUP_PROTOCOL.CreatePopup()` 與 `CreatePopUp` 函式建立快顯視窗
- [Lesson XX](Lessons_uncategorized/Lesson_Varstore_7)　由 `EFI_HII_CONFIG_ROUTING_PROTOCOL.Callback()` 函式向 Form Browser 提出動作請求
- [Lesson XX](Lessons_uncategorized/Lesson_Password)　VFR 的 `password` 輸入元素（一）實作基本的 `Callback()` 處理密碼元素
- [Lesson XX](Lessons_uncategorized/Lesson_Password_2)　VFR 的 `password` 輸入元素（二）使用 `EFI_HASH2_PROTOCOL` 計算密碼字串的雜湊值
_____
- [Lesson XX](Lessons_uncategorized/Lesson_Hidden_BIOS_settings)　變更隱藏的 BIOS 設定，使用 `IFRExtractor` 工具將 UEFI IFR 資料轉成可閱讀的文字
- [Lesson XX](Lessons_uncategorized/Lesson_Ghidra)　使用 `Ghidra` 與 `efiSeek` 外掛程式反編譯 UEFI Module
_____
- [Lesson XX](Lessons_uncategorized/Lesson_ARCH)　區段名稱中的架構指定方式
- [Lesson XX](Lessons_uncategorized/Lesson_SKU)　區段名稱中的 SKU 指定方式
- [Lesson XX](Lessons_uncategorized/Lesson_Build_tools)　透過 `Conf/tools_def.txt` 設定建置工具，以及在 INF 和 DSC 檔案中使用 `[BuildOptions]` 區段
- [Lesson XX](Lessons_uncategorized/Lesson_FDF)　FDF 檔案格式入門，了解 Flash Device Image `[FD]` 區段如何定義 Flash 晶片與區域，並分析 OVMF 映像檔的 FDF
- [Lesson XX](Lessons_uncategorized/Lesson_FDF_FV/README.md)　認識 Firmware Volume（`FV`）、FFS 與檔案，使用 `RAW` 檔案建立簡單的 FV
- [Lesson XX](Lessons_uncategorized/Lesson_FDF_FV_2/README.md)　檔案的 Section（一）`FREEFORM` 檔案與 `RAW` Section，了解 FV 建置流程及 `GenSec`、`GenFfs`、`GenFv` 工具
- [Lesson XX](Lessons_uncategorized/Lesson_FDF_FV_3/README.md)　檔案的 Section（二）其他 Leaf Section，包括 `USER_INTERFACE`、`VERSION`、`FREEFORM_SUBTYPE_GUID`、`PE32`、`PIC`、`COMPATIBILITY16`、`TE`、`DISPOSABLE`、`PEI_DEPEX` 與 `DXE_DEPEX`
- [Lesson XX](Lessons_uncategorized/Lesson_FDF_FV_4/README.md)　檔案的 Section（三）Encapsulation Section，包括 `COMPRESSION`、`GUID_DEFINED` 與 `FIRMWARE_VOLUME_IMAGE`
- [Lesson XX](Lessons_uncategorized/Lesson_FDF_FV_5/README.md)　檔案類型
- [Lesson XX](Lessons_uncategorized/Lesson_FDF_FV_6/README.md)　`A priori` 檔案及 `APRIORI PEI`、`APRIORI DXE` 語法
- [Lesson XX](Lessons_uncategorized/Lesson_FDF_FV_7/README.md)　透過 INF 檔案將 Module 加入 FDF，認識 `Rule` 區段
- [Lesson XX](Lessons_uncategorized/Lesson_FDF_FV_8/README.md)　Binary Module、`[Binaries]` 區段與 `[Rule.<...>.BINARY]` 規則
- [Lesson XX](Lessons_uncategorized/Lesson_FDF_FV_9/README.md)　`OVMF` Flash 映像檔的結構，透過記憶體映射的 Flash 存取 FD 映像檔的各個區域
- [Lesson XX](Lessons_uncategorized/Lesson_FDF_FV_10/README.md)　透過 `EFI_FIRMWARE_VOLUME2_PROTOCOL` 讀取 FFS 中的檔案
- [Lesson XX](Lessons_uncategorized/Lesson_PCD_HII)　PCD 的儲存方式　 `Hii` PCD（`[PcdsDynamicHii]`／`[PcdsDynamicExHii]`）
- [Lesson XX](Lessons_uncategorized/Lesson_PCD_VPD)　PCD 的儲存方式　 `VPD` PCD（`[PcdsDynamicVpd]`／`[PcdsDynamicExVpd]`）
- [Lesson XX](Lessons_uncategorized/Lesson_NV_storage)　UEFI 變數在 Flash 中的儲存方式
_____

# 學習資源

1) Beyond BIOS: Developing with the Unified Extensible Firmware Interface, Third Edition by Vincent Zimmer and Michael Rothman (https://www.amazon.com/Beyond-BIOS-Developing-Extensible-Interface/dp/1501514784)

2) Harnessing the Uefi Shell: Moving The Platform Beyond Dos, Second Edition by Michael Rothman and Vincent Zimmer (https://www.amazon.com/Harnessing-UEFI-Shell-Moving-Platform/dp/1501514806)

3) https://github.com/tianocore-training

https://github.com/Laurie0131

4) https://blog.fpmurphy.com/

https://github.com/fpmurphy/UEFI-Utilities-2019

5) https://github.com/andreiw/UefiToolsPkg

_______

中文讀者也可以參考以下資源。

6) Principles and Programming of UEFI, Dai Zhenghua
(https://www.amazon.com/Combat-UEFI-Principles-Programming-Chinese/dp/B07W3GFLRM)

https://github.com/zhenghuadai/uefi-programming

7) http://www.lab-z.com/iof/

8) https://blog.csdn.net/luobing4365

https://gitee.com/luobing4365/uefi-explorer

_______

俄文讀者也可以參考以下資源。

9) https://habr.com/ru/users/CodeRush/posts/

# 規格書

[UEFI 規格書](https://uefi.org/specifications)
- [UEFI Specification](https://uefi.org/sites/default/files/resources/UEFI_Spec_2_9_2021_03_18.pdf)
- [UEFI Platform Initialization Specification](https://uefi.org/sites/default/files/resources/PI_Spec_1_7_A_final_May1.pdf)
- [UEFI Shell Specification](http://www.uefi.org/sites/default/files/resources/UEFI_Shell_2_2.pdf)

[EDK2 規格書](https://github.com/tianocore/tianocore.github.io/wiki/EDK-II-Documentation#specifications)
- [Build Specification](https://edk2-docs.gitbook.io/edk-ii-build-specification/)
- [Platform Description (DSC) File Specification](https://edk2-docs.gitbook.io/edk-ii-dsc-specification/)
- [Package Declaration (DEC) File Format Specification](https://edk2-docs.gitbook.io/edk-ii-dec-specification/)
- [Module Information (INF) File Specification](https://edk2-docs.gitbook.io/edk-ii-inf-specification/)
- [Flash Description (FDF) File Specification](https://edk2-docs.gitbook.io/edk-ii-fdf-specification/)
- [Platform Configuration Database Infrastructure Description](https://edk2-docs.gitbook.io/edk-ii-pcd-specification/)
- [Multi-String .UNI File Format Specification](https://edk2-docs.gitbook.io/edk-ii-uni-specification/)
- [VFR Programming Language Specification](https://edk2-docs.gitbook.io/edk-ii-vfr-specification/)
- [Driver Writer's Guide](https://edk2-docs.gitbook.io/edk-ii-uefi-driver-writer-s-guide/)
- [Module Writer's Guide](https://edk2-docs.gitbook.io/edk-ii-module-writer-s-guide/)
- [EDKII User Manual](https://github.com/tianocore-docs/Docs/raw/master/User_Docs/EDK_II_UserManual_0_7.pdf)

# 工具

- [UEFITool](https://github.com/LongSoft/UEFITool) — 跨平台的 C++／Qt 工具，可解析、擷取及修改 UEFI 韌體映像檔
- [CrScreenshotDxe](https://github.com/LongSoft/CrScreenshotDxe) — 在支援 GOP 的圖形主控台擷取畫面的 UEFI DXE Driver
- [RU.EFI](http://ruexe.blogspot.com/) — 「Read Universal」，用於 UEFI 介面除錯的 UEFI 應用程式
- [PCD_TABLE_parser](https://github.com/Kostr/PCD_TABLE_parser) — 解析 EDKII 建置過程產生的 Platform Configuration Database (PCD) 資料表
