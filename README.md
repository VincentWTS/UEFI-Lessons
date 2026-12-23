> 本版採用台灣繁體中文，保留英文專有名詞與範例程式碼。原作出自 [Kostr/UEFI-Lessons](https://github.com/Kostr/UEFI-Lessons)。

本系列帶你在 Linux 上使用 [EDKII](https://github.com/tianocore/edk2) 開始撰寫 UEFI 程式。

# 課程目錄

- [Lesson 00](Lessons/Lesson_00_EDKII入門_編譯OVMF並在QEMU執行)　EDKII 入門，編譯 OVMF 並在 QEMU 執行
- [Lesson 01](Lessons/Lesson_01_建立並執行第一個UEFI應用程式)　建立最簡單的應用程式並在 OVMF 執行
- [Lesson 02](Lessons/Lesson_02_建立最簡單的Package)　建立最簡單的 Package
- [Lesson 03](Lessons/Lesson_03_使用SystemTable撰寫HelloWorld)　使用 SystemTable 提供的服務撰寫 `HelloWorld` 應用程式
- [Lesson 04](Lessons/Lesson_04_使用Library簡化HelloWorld)　使用 edk2 的 Library 簡化 `HelloWorld`
- [Lesson 05](Lessons/Lesson_05_使用Conf簡化建置指令)　利用 `Conf` 目錄裡的檔案簡化建置指令
- [Lesson 06](Lessons/Lesson_06_Handle與Protocol資料庫（一）讀取ImageHandle)　Handle／Protocol 資料庫內部結構（一）基本概念與直接讀取應用程式的 ImageHandle
- [Lesson 07](Lessons/Lesson_07_Handle與Protocol資料庫（二）直接讀取Protocol)　Handle／Protocol 資料庫內部結構（二）直接讀取應用程式的 Protocol
- [Lesson 08](Lessons/Lesson_08_使用HandleProtocol查詢Protocol資訊)　使用 `HandleProtocol` API 取得 `ImageHandle` 上各個 Protocol 的資訊
- [Lesson 09](Lessons/Lesson_09_使用ProtocolsPerHandle列出Protocol)　使用 `ProtocolsPerHandle` API 列出 ImageHandle 上的 Protocol
- [Lesson 10](Lessons/Lesson_10_EFI_STATUS與EFI_ERROR)　`EFI_STATUS` 型別與 `EFI_ERROR` 巨集
- [Lesson 11](Lessons/Lesson_11_取得EFI記憶體配置資訊)　取得 EFI 記憶體配置資訊
- [Lesson 12](Lessons/Lesson_12_EFI_SHELL_PARAMETERS_PROTOCOL與記憶體配置格式)　認識 `EFI_SHELL_PARAMETERS_PROTOCOL`，將 EFI 記憶體配置轉成 Linux 核心的顯示格式
- [Lesson 13](Lessons/Lesson_13_ShellAppMain與Entry_Point)　認識 `ShellAppMain` Entry Point
- [Lesson 14](Lessons/Lesson_14_使用GetNextVariableName列舉變數與GUID)　使用 `gRT->GetNextVariableName` API 取得所有變數名稱與 GUID
- [Lesson 15](Lessons/Lesson_15_使用GetVariable解析開機變數)　使用 `gRT->GetVariable` API 取得並解析開機變數（BootOrder／BootCurrent／BootXXXX）
- [Lesson 16](Lessons/Lesson_16_在OVMF映像檔建立開機選項)　仿照 UEFI Shell 應用程式，在 OVMF 映像檔內建立自己的開機選項
- [Lesson 17](Lessons/Lesson_17_使用WaitForEvent查看開機輸出)　在開機選項的應用程式中加入 `WaitForEvent` 函式，讓我們在開機時看得見輸出
- [Lesson 18](Lessons/Lesson_18_使用ReadKeyStroke處理鍵盤輸入)　使用 `ReadKeyStroke` 函式處理使用者輸入
- [Lesson 19](Lessons/Lesson_19_使用bcfg修改開機選項)　使用 `bcfg` 指令修改開機選項
- [Lesson 20](Lessons/Lesson_20_PCD入門與FixedAtBuild)　Platform Configuration Database (PCD) 入門，宣告並讀取簡單的 FixedAtBuild PCD
- [Lesson 21](Lessons/Lesson_21_PCD覆寫順序)　PCD 的覆寫順序
- [Lesson 22](Lessons/Lesson_22_FeatureFlag與BOOLEAN型別的FixedAtBuild)　比較 FeatureFlag PCD 與 BOOLEAN 型別的 FixedAtBuild PCD
- [Lesson 23](Lessons/Lesson_23_使用工具修改PatchableInModule_PCD)　認識 PatchableInModule PCD，使用 `GenPatchPcdTable` 與 `PatchPcdValue` 工具修改其值
- [Lesson 24](Lessons/Lesson_24_Dynamic與DynamicEx_PCD)　認識 Dynamic／DynamicEx PCD
- [Lesson 25](Lessons/Lesson_25_進一步認識PCD)　進一步認識 PCD
- [Lesson 26](Lessons/Lesson_26_查看EFI_CONFIGURATION_TABLE指向的資料表)　查看 `EFI_CONFIGURATION_TABLE` 指向的資料表
- [Lesson 27](Lessons/Lesson_27_取得SMBIOS資訊)　使用 `dmem`、`EFI_SMBIOS_PROTOCOL` 與 `smbiosview` 取得 SMBIOS 資訊
- [Lesson 28](Lessons/Lesson_28_取得並儲存ACPI資料表)　透過 `EFI_SHELL_PROTOCOL` 取得 ACPI 資料表並存成檔案
- [Lesson 29](Lessons/Lesson_29_擷取ACPI_BGRT圖片並存成BMP)　使用 `EFI_ACPI_SDT_PROTOCOL` 和 `ShellLib` 將 ACPI BGRT 裡的圖片存成 BMP 檔
- [Lesson 30](Lessons/Lesson_30_列舉PCI_Root_Bridge與PCI_Function)　使用 `LocateHandleBuffer` 和 `OpenProtocol` 找出系統中所有的 PCI Root Bridge，再透過 `EFI_PCI_ROOT_BRIDGE_IO_PROTOCOL` 取得系統中所有的 PCI Function
- [Lesson 31](Lessons/Lesson_31_使用pci.ids查詢PCI_Vendor與Device)　使用 `pci.ids` 資料庫查詢 PCI Vendor／Device 資訊，練習 `ShellLib` 與 `PrintLib` 的函式
- [Lesson 32](Lessons/Lesson_32_顯示PCI_Option_ROM映像檔)　使用 `EFI_PCI_IO_PROTOCOL` 顯示 PCI Option ROM 映像檔
- [Lesson 33](Lessons/Lesson_33_使用EfiRom解析與建立PCI_Option_ROM)　使用 `EfiRom` 工具解析及建立 PCI Option ROM 映像檔
- [Lesson 34](Lessons/Lesson_34_建立、載入與卸載UEFI_Driver)　建立簡單的 UEFI Driver，透過 UEFI Shell 的 `load` 和 `unload` 指令載入及卸載 Driver 映像檔
- [Lesson 35](Lessons/Lesson_35_建立與使用Library)　建立簡單的 Library 並在應用程式中使用
- [Lesson 36](Lessons/Lesson_36_Library的Constructor、Destructor與NULL_Library)　Library 的 Constructor、Destructor 與 `NULL` Library
- [Lesson 37](Lessons/Lesson_37_在Shell加入acpiview指令)　探討如何在 Shell 中加入 `acpiview` 指令的功能
- [Lesson 38](Lessons/Lesson_38_建立與使用自訂Protocol)　建立及使用自訂 Protocol，認識 `InstallMultipleProtocolInterfaces` 與 `UninstallMultipleProtocolInterfaces` 函式
- [Lesson 39](Lessons/Lesson_39_撰寫支援快速鍵的Driver)　使用 `RegisterKeyNotify` 與 `UnregisterKeyNotify` 函式撰寫支援快速鍵的 Driver
- [Lesson 40](Lessons/Lesson_40_開機快速鍵與Key變數)　認識 `Key####` NVRAM 變數
- [Lesson 41](Lessons/Lesson_41_DEBUG輸出與OVMF開機記錄)　剖析 `DEBUG` 的輸出機制、`EFI_D_*` 記錄等級及控制 `DEBUG` 的各項 PCD，取得並解析 OVMF 開機記錄
- [Lesson 42](Lessons/Lesson_42_GDB除錯_Driver、應用程式與OVMF)　使用 GDB 為 Driver、應用程式和 OVMF 本身除錯
- [Lesson 43](Lessons/Lesson_43_HII入門與資料庫內容)　HII 入門，撰寫應用程式顯示 HII 資料庫內容
- [Lesson 44](Lessons/Lesson_44_HII資料庫內部結構)　剖析 HII 資料庫的內部結構
- [Lesson 45](Lessons/Lesson_45_NewPackageList（一）產生Package_List資料)　直接使用 `NewPackageList`（`EFI_HII_DATABASE_PROTOCOL`）發布含 String Package 的 HII Package List（一）產生 Package List 資料的共通原理
- [Lesson 46](Lessons/Lesson_46_NewPackageList（二）產生String_Package資料)　直接使用 `NewPackageList`（`EFI_HII_DATABASE_PROTOCOL`）發布含 String Package 的 HII Package List（二）產生 String Package 資料
- [Lesson 47](Lessons/Lesson_47_NewPackageList（三）發布並使用GetString)　直接使用 `NewPackageList`（`EFI_HII_DATABASE_PROTOCOL`）發布含 String Package 的 HII Package List（三）整合前兩課，呼叫 `NewPackageList` 和 `GetString`
- [Lesson 48](Lessons/Lesson_48_使用UNI與HiiLib操作HII_String_Package)　使用 `UNI` 檔案與 `HiiLib` 發布及操作 HII String Package
- [Lesson 49](Lessons/Lesson_49_宣告Module與Package的UNI檔案)　使用 `MODULE_UNI_FILE`、`PACKAGE_UNI_FILE` 和 `[UserExtensions.TianoCore."ExtraFiles"]` 宣告 UNI 檔案
- [Lesson 50](Lessons/Lesson_50_使用UEFI_HII_RESOURCE_SECTION發布HII_Package_List)　使用 `UEFI_HII_RESOURCE_SECTION` 發布含 String Package 的 HII Package List
- [Lesson 51](Lessons/Lesson_51_加入UEFI應用程式說明與Shell_help)　替 UEFI 應用程式加入說明，了解 Shell 的 `-?`、`help` 如何運作，以及 `EFI_SHELL_GET_HELP_TEXT` 函式與 `EFI_SHELL_PROTOCOL` 的關係
- [Lesson 52](Lessons/Lesson_52_俄文字型（一）分析字形格式與建立字形陣列)　加入俄文字型（一）分析 `EFI_NARROW_GLYPH` 和 `EFI_WIDE_GLYPH` 格式，從 *.woff 字型檔建立字形陣列
- [Lesson 53](Lessons/Lesson_53_俄文字型（二）加入HII資料庫)　加入俄文字型（二）建立 `EFI_HII_SIMPLE_FONT_PACKAGE` 並加入 HII 資料庫
- [Lesson 54](Lessons/Lesson_54_使用NewString與SetString動態新增語言)　透過 `NewString`、`SetString`（`EFI_HII_STRING_PROTOCOL`）動態加入其他語言的 String Package
- [Lesson 55](Lessons/Lesson_55_PlatformLangCodes與變數保護)　嘗試修改 `PlatformLangCodes` EFI 變數來動態新增語言，了解 `EDKII_VARIABLE_POLICY_PROTOCOL` 如何保護變數
- [Lesson 56](Lessons/Lesson_56_取得Module的FILE_GUID與BASE_NAME)　在程式碼中取得 Module 的 `FILE_GUID` 和 `BASE_NAME`，認識自動產生的變數 `gEfiCallerIdGuid`、`gEdkiiDscPlatformGuid` 和 `gEfiCallerBaseName`
- [Lesson 57](Lessons/Lesson_57_使用VFR建立表單並分析IFR)　使用 VFR 建立簡單的表單，以 `EFI_FORM_BROWSER2_PROTOCOL.SendForm()` 顯示表單並分析 IFR 資料
- [Lesson 58](Lessons/Lesson_58_VFR的subtitle與text元素)　認識 VFR 的 `subtitle` 與 `text` 元素
- [Lesson 59](Lessons/Lesson_59_依GUID顯示HII表單並改寫為UEFI_Driver)　撰寫應用程式，依 Package List GUID 顯示 HII 表單，再將簡單的表單應用程式改寫成 UEFI Driver
- [Lesson 60](Lessons/Lesson_60_使用SetVariable與dmpstore管理UEFI變數)　使用 `gRT->SetVariable()` 函式建立與刪除 UEFI 變數，探討變數屬性及 `dmpstore` 指令的實際用法
- [Lesson 61](Lessons/Lesson_61_dmpstore存取變數與重算CRC32)　使用 `dmpstore` 指令將變數存檔或從檔案載入，撰寫應用程式重新計算 `dmpstore` 匯出檔的 CRC32 檢查碼
- [Lesson 62](Lessons/Lesson_62_UEFI_Device_Path結構與走訪)　UEFI `Device path` 的結構、動態與靜態 Device Path，以及如何逐一走訪
- [Lesson 63](Lessons/Lesson_63_HII核取方塊（一）撰寫checkbox與efivarstore)　建立含核取方塊的 HII 表單（一）撰寫 `checkbox` 與 `efivarstore` 元素的 VFR 程式碼
- [Lesson 64](Lessons/Lesson_64_HII核取方塊（二）實作efivarstore)　建立含核取方塊的 HII 表單（二）補齊 `efivarstore` 正常運作所需的程式碼
- [Lesson 65](Lessons/Lesson_65_VFR輸入元素（一）numeric)　其他 VFR 輸入元素（一）`numeric`
- [Lesson 66](Lessons/Lesson_66_VFR輸入元素（二）string)　其他 VFR 輸入元素（二）`string`
- [Lesson 67](Lessons/Lesson_67_VFR輸入元素（三）date與time)　其他 VFR 輸入元素（三）`date` 與 `time`
- [Lesson 68](Lessons/Lesson_68_VFR輸入元素（四）oneof與orderedlist)　其他 VFR 輸入元素（四）`oneof` 與 `orderedlist`
- [Lesson 69](Lessons/Lesson_69_VFR條件關鍵字)　VFR 條件關鍵字 `suppressif`、`grayoutif`、`disableif`、`warningif`、`nosubmitif` 與 `inconsistentif`
- [Lesson 70](Lessons/Lesson_70_VFR常數、運算子與條件式)　VFR 常數與運算子，使用內建的 `ideqval`、`ideqvallist`、`ideqid`、`questionref` 和 `pushthis` 撰寫基本條件式
- [Lesson 71](Lessons/Lesson_71_VFR內建字串操作)　VFR 內建的基本字串操作 `stringref`、`toupper`、`tolower` 與 `length`
- [Lesson 72](Lessons/Lesson_72_使用label動態加入HII表單元素)　使用 `label` 關鍵字在 HII 表單中動態加入元素
- [Lesson 73](Lessons/Lesson_73_設定VFR_Question預設值)　使用 `default`、`defaultstore` 和 `resetbutton` 關鍵字設定 VFR Question 的預設值
_____
- [RegisterProtocolNotify](Lessons_uncategorized/Lesson_RegisterProtocolNotify_註冊Protocol安裝回呼)　使用 `EFI_BOOT_SERVICES.RegisterProtocolNotify()` 與 `EfiCreateProtocolNotifyEvent` 函式註冊 Protocol 安裝時的回呼
- [UEFI Configuration Language 1](Lessons_uncategorized/Lesson_Configuration_Language_1_使用ExportConfig列出HII設定)　使用 `EFI_HII_CONFIG_ROUTING_PROTOCOL.ExportConfig()` 函式列出目前 HII 資料庫的設定
- [UEFI Configuration Language 2](Lessons_uncategorized/Lesson_Configuration_Language_2_改善設定字串的可讀性)　撰寫函式，讓設定字串更容易閱讀
- [UEFI Configuration Language 3](Lessons_uncategorized/Lesson_Configuration_Language_3_使用ExtractConfig擷取表單設定)　透過 `EFI_HII_CONFIG_ROUTING_PROTOCOL.ExtractConfig()` 函式擷取個別表單元素的設定
- [UEFI Configuration Language 4](Lessons_uncategorized/Lesson_Configuration_Language_4_ExtractConfig請求語法)　在自訂表單中探討 `ExtractConfig` 的請求語法
- [UEFI Configuration Language 5](Lessons_uncategorized/Lesson_Configuration_Language_5_使用RouteConfig修改表單資料)　使用 `EFI_HII_CONFIG_ROUTING_PROTOCOL.RouteConfig()` 函式修改表單資料
- [UEFI Configuration Language 6](Lessons_uncategorized/Lesson_Configuration_Language_6_使用GetData讀取關鍵字的值)　認識 Keyword Handler Protocol，使用 `EFI_CONFIG_KEYWORD_HANDLER_PROTOCOL.GetData()` 函式取得關鍵字的值
- [UEFI Configuration Language 7](Lessons_uncategorized/Lesson_Configuration_Language_7_使用SetData修改關鍵字的值)　為表單元素加入關鍵字，使用 `EFI_CONFIG_KEYWORD_HANDLER_PROTOCOL.SetData()` 函式修改關鍵字對應的資料
- [UEFI Configuration Language 8](Lessons_uncategorized/Lesson_Configuration_Language_8_使用HiiSetToDefaults還原表單預設值)　使用 `HiiSetToDefaults` 函式，無須使用者操作即可將表單元素還原成預設值
- [Varstore 1](Lessons_uncategorized/Lesson_Varstore_1_Buffer_Storage與varstore元素)　建立使用 `Buffer Storage` 的 Driver（一）`varstore` 元素與 `EFI_HII_CONFIG_ACCESS_PROTOCOL`
- [Varstore 2](Lessons_uncategorized/Lesson_Varstore_2_設定函式與Callback的呼叫時機)　建立使用 `Buffer Storage` 的 Driver（二）探討 `ExtractConfig`、`RouteConfig` 與 `Callback` 的呼叫時機與方式
- [Varstore 3](Lessons_uncategorized/Lesson_Varstore_3_使用BlockToConfig與ConfigToBlock處理設定請求)　建立使用 `Buffer Storage` 的 Driver（三）透過 `BlockToConfig()` 與 `ConfigToBlock()` 處理設定請求
- [Varstore 4](Lessons_uncategorized/Lesson_Varstore_4_依UEFI規格實作ExtractConfig)　建立使用 `Buffer Storage` 的 Driver（四）讓 `ExtractConfig()` 函式符合 UEFI 規格
- [Varstore 5](Lessons_uncategorized/Lesson_Varstore_5_Form_Browser呼叫Callback的時機)　探討 Form Browser 何時及如何呼叫 `EFI_HII_CONFIG_ACCESS_PROTOCOL.Callback()` 函式
- [Varstore 6](Lessons_uncategorized/Lesson_Varstore_6_建立edk2快顯視窗)　edk2 的快顯視窗，使用 `EFI_HII_POPUP_PROTOCOL.CreatePopup()` 與 `CreatePopUp` 函式建立快顯視窗
- [Varstore 7](Lessons_uncategorized/Lesson_Varstore_7_透過Callback提出動作請求)　由 `EFI_HII_CONFIG_ACCESS_PROTOCOL.Callback()` 函式向 Form Browser 提出動作請求
- [Password](Lessons_uncategorized/Lesson_Password_實作VFR密碼欄位的Callback)　VFR 的 `password` 輸入元素（一）實作基本的 `Callback()` 處理密碼元素
- [Password 2](Lessons_uncategorized/Lesson_Password_2_使用EFI_HASH2_PROTOCOL計算密碼雜湊值)　VFR 的 `password` 輸入元素（二）使用 `EFI_HASH2_PROTOCOL` 計算密碼字串的雜湊值
_____
- [Hidden BIOS settings](Lessons_uncategorized/Lesson_Hidden_BIOS_settings_使用IFRExtractor解析IFR並變更隱藏的BIOS設定)　變更隱藏的 BIOS 設定，使用 `IFRExtractor` 工具將 UEFI IFR 資料轉成可閱讀的文字
- [Ghidra](Lessons_uncategorized/Lesson_Ghidra_使用efiSeek反編譯UEFI_Module)　使用 `Ghidra` 與 `efiSeek` 外掛程式反編譯 UEFI Module
_____
- [ARCH](Lessons_uncategorized/Lesson_ARCH_指定區段架構)　區段名稱中的架構指定方式
- [SKU](Lessons_uncategorized/Lesson_SKU_在區段名稱中指定SKU)　區段名稱中的 SKU 指定方式
- [Build tools](Lessons_uncategorized/Lesson_Build_tools_設定建置工具與BuildOptions)　透過 `Conf/tools_def.txt` 設定建置工具，以及在 INF 和 DSC 檔案中使用 `[BuildOptions]` 區段
- [FDF](Lessons_uncategorized/Lesson_FDF_Flash_Device映像檔與FD區段)　FDF 檔案格式入門，了解 Flash Device Image `[FD]` 區段如何定義 Flash 晶片與區域，並分析 OVMF 映像檔的 FDF
- [FDF FV](Lessons_uncategorized/Lesson_FDF_FV_使用RAW檔案建立Firmware_Volume)　認識 Firmware Volume（`FV`）、FFS 與檔案，使用 `RAW` 檔案建立簡單的 FV
- [FDF FV 2](Lessons_uncategorized/Lesson_FDF_FV_2_FREEFORM檔案與RAW_Section及FV建置流程)　檔案的 Section（一）`FREEFORM` 檔案與 `RAW` Section，了解 FV 建置流程及 `GenSec`、`GenFfs`、`GenFv` 工具
- [FDF FV 3](Lessons_uncategorized/Lesson_FDF_FV_3_其他Leaf_Section類型)　檔案的 Section（二）其他 Leaf Section，包括 `USER_INTERFACE`、`VERSION`、`FREEFORM_SUBTYPE_GUID`、`PE32`、`PIC`、`COMPATIBILITY16`、`TE`、`DISPOSABLE`、`PEI_DEPEX` 與 `DXE_DEPEX`
- [FDF FV 4](Lessons_uncategorized/Lesson_FDF_FV_4_Encapsulation_Section類型)　檔案的 Section（三）Encapsulation Section，包括 `COMPRESSION`、`GUID_DEFINED` 與 `FIRMWARE_VOLUME_IMAGE`
- [FDF FV 5](Lessons_uncategorized/Lesson_FDF_FV_5_FFS檔案類型)　檔案類型
- [FDF FV 6](Lessons_uncategorized/Lesson_FDF_FV_6_A_priori檔案與APRIORI語法)　`A priori` 檔案及 `APRIORI PEI`、`APRIORI DXE` 語法
- [FDF FV 7](Lessons_uncategorized/Lesson_FDF_FV_7_透過INF加入Module並認識Rule區段)　透過 INF 檔案將 Module 加入 FDF，認識 `Rule` 區段
- [FDF FV 8](Lessons_uncategorized/Lesson_FDF_FV_8_Binary_Module、Binaries區段與BINARY規則)　Binary Module、`[Binaries]` 區段與 `[Rule.<...>.BINARY]` 規則
- [FDF FV 9](Lessons_uncategorized/Lesson_FDF_FV_9_OVMF映像檔結構與記憶體映射存取)　`OVMF` Flash 映像檔的結構，透過記憶體映射的 Flash 存取 FD 映像檔的各個區域
- [FDF FV 10](Lessons_uncategorized/Lesson_FDF_FV_10_使用EFI_FIRMWARE_VOLUME2_PROTOCOL讀取FFS檔案)　透過 `EFI_FIRMWARE_VOLUME2_PROTOCOL` 讀取 FFS 中的檔案
- [PCD HII](Lessons_uncategorized/Lesson_PCD_HII_Hii_PCD儲存方式)　PCD 的儲存方式　 `Hii` PCD（`[PcdsDynamicHii]`／`[PcdsDynamicExHii]`）
- [PCD VPD](Lessons_uncategorized/Lesson_PCD_VPD_VPD_PCD儲存方式)　PCD 的儲存方式　 `VPD` PCD（`[PcdsDynamicVpd]`／`[PcdsDynamicExVpd]`）
- [NV storage](Lessons_uncategorized/Lesson_NV_storage_UEFI變數在Flash中的儲存方式)　UEFI 變數在 Flash 中的儲存方式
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
