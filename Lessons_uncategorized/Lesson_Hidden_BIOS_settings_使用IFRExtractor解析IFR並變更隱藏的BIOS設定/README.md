# Hidden BIOS settings｜變更隱藏的 BIOS 設定，使用 `IFRExtractor` 工具將 UEFI IFR 資料轉成可閱讀的文字

[回到課程目錄](../../README.md#課程目錄)

這一課來研究如何修改隱藏的 BIOS 設定。這裡的「隱藏」包括選單中看得到卻無法選取修改的設定，以及完全不顯示的設定。這兩種情況分別對應 VFR 中的 `grayoutif` 和 `suppressif`。

本課建立了 `HiddenSettings` 這個 Driver，加入以這兩種方式隱藏的 VFR 元素。為了展示不同底層儲存方式的設定都能修改，Driver 同時提供 `varstore` 和 `efivarstore` 元素。

Driver 的原始碼附在本課最後。現在先假設我們完全不知道它的實作。

載入 Driver 後，
```
FS0:\> load HiddenSettings.efi
Image 'FS0:\HiddenSettings.efi' loaded at 61F9000 - Success
```

它會加入以下 FormSet。

![FormsetInTheMenu](FormsetInTheMenu.png?raw=true "FormsetInTheMenu")

進入這張表單會看到以下畫面。

![Form1](Form1.png?raw=true "Form1")

畫面上沒有任何可以修改的設定。這時該怎麼辦？

# 操作流程

- 匯出包含 Form Package 的 Package List。
- 將這些 Package List 中的 IFR 還原成可讀文字，找出目標設定。原文稱這一步為「Disifr」，比照反組譯的概念，因為可讀的 VFR 會編譯成 IFR 指令。
- 使用 `HIIConfig.efi` 應用程式修改設定。

# 匯出包含 Form Package 的 Package List

先前寫過的 `ShowHII` 應用程式可以列出 HII Database 中的所有 Package List。稍加修改就能把它們存成檔案。為了保留先前課程的版本，我另外建立了 `ShowHIIext`（擴充版）應用程式。所需技巧先前都學過了，這裡就不再詳述。

以下是 `ShowHIIext` 應用程式最後的說明訊息。
```
FS0:\> ShowHIIext.efi -?
Shows packages installed into the HII database.

SHOWHIIEXT [-b] [save [<index>]]

  -b            - Display one screen at a time
  save          - Save all package lists as files
  save <index>  - Save package list with index <index> as a file
```

可以先不帶引數執行，找出含有 `FORMS` 類型 Package 的 Package List，再帶入 `save <index>` 選項執行一次，只儲存需要的項目。

為了方便起見，這裡先把所有可用的 Package List 存起來，稍後再處理。記得先載入範例的 `HiddenSettings.efi` 這個 Driver！
```
FS0:\> load HiddenSettings.efi
Image 'FS0:\HiddenSettings.efi' loaded at 640A000 - Success
FS0:\> ShowHIIext.efi save
Save file as 0000_A487A478-51EF-48AA-8794-7BEE2A0562F1
Save file as 0001_19618BCE-55AE-09C6-37E9-4CE04084C7A1
Save file as 0002_2F30DA26-F51B-4B6F-85C4-31873C281BCA
Save file as 0003_F74D20EE-37E7-48FC-97F7-9B1047749C69
Save file as 0004_EBF8ED7C-0DD1-4787-84F1-F48D537DCACF
Save file as 0005_FE561596-E6BF-41A6-8376-C72B719874D0
Save file as 0006_2A46715F-3581-4A55-8E73-2B769AAA30C5
Save file as 0007_99FDC8FD-849B-4EBA-AD13-FB9699C90A4D
Save file as 0008_E38C1029-E38F-45B9-8F0D-E2E60BC9B262
Save file as 0009_D9DCC5DF-4007-435E-9098-8970935504B2
Save file as 0010_F5F219D3-7006-4648-AC8D-D61DFB7BC6AD
Save file as 0011_4B47D616-A8D6-4552-9D44-CCAD2E0F4CF9
Save file as 0012_F95A7CCC-4C55-4426-A7B4-DC8961950BAE
Save file as 0013_DEC5DAA4-6781-4820-9C63-A7B0E4F1DB31
Save file as 0014_4344558D-4EF9-4725-B1E4-3376E8D6974F
Save file as 0015_0AF0B742-63EC-45BD-8DB6-71AD7F2FE8E8
Save file as 0016_25F200AA-D3CB-470A-BF51-E7D162D22E6F
Save file as 0017_5F5F605D-1583-4A2D-A6B2-EB12DAB4A2B6
Save file as 0018_F3D301BB-F4A5-45A8-B0B7-FA999C6237AE
Save file as 0019_7C04A583-9E3E-4F1C-AD65-E05268D0B4D1
Save file as 0020_269D7962-BADC-44DA-815A-4AF4F293F3E0
```

# 解讀含有 Form Package 的 Package List，找出隱藏設定

取得所有 Package List 後，試著從二進位檔擷取 UEFI IFR 資料，轉成容易閱讀的文字。

好在已經有現成的工具了。

這項工具最初由 @donovan6000 開發，名為 [Universal-IFR-Extractor](https://github.com/donovan6000/Universal-IFR-Extractor)。原專案停止開發後，@NikolajSchlej 在 [fork](https://github.com/LongSoft/Universal-IFR-Extractor) 接手維護，後來又決定以 Rust 重寫。原文撰寫時，最新的版本是 [IFRExtractor-RS](https://github.com/LongSoft/IFRExtractor-RS)。這就是我們要用來尋找隱藏設定的工具。

因為程式以 Rust 撰寫，記得安裝 Rust 的套件管理工具 Cargo。
```
$ sudo apt install cargo
```

複製儲存庫並建置 `IFRExtractor-RS`。
```
$ git clone https://github.com/LongSoft/IFRExtractor-RS
$ cd IFRExtractor-RS
$ cargo build
    Updating crates.io index
  Downloaded version_check v0.1.5
  Downloaded memchr v2.5.0
  Downloaded nom v4.2.3
  Downloaded 3 crates (189.3 KB) in 0.81s
   Compiling version_check v0.1.5
   Compiling memchr v2.5.0
   Compiling nom v4.2.3
   Compiling ifrextractor v1.1.0 (/home/<...>/IFRExtractor-RS)
    Finished dev [unoptimized + debuginfo] target(s) in 1m 02s
```

產生的執行檔位於 `target/debug` 資料夾。以下是 `ifrextractor` 工具的說明訊息。
```
$ ./target/debug/ifrextractor
IFRExtractor RS v1.1.0 - extracts HII database from binary files into human-readable text
Usage: ifrextractor file.bin
```

你可以先用 `ifrextractor` 測試之前建立、含有表單的 Driver，熟悉輸出格式。這裡直接用它分析本課範例，邊做邊看輸出。

對每個產生的 Package List 檔案執行 `ifrextractor`。
```
$ find ~/disk/ -name "00*_*" -type f -exec ./target/debug/ifrextractor {} \;
Extracting all UEFI HII form packages using en-US UEFI HII string packages
No IFR data found
No IFR data found
No IFR data found
No IFR data found
No IFR data found
No IFR data found
Extracting all UEFI HII form packages using en-US UEFI HII string packages
No IFR data found
Extracting all UEFI HII form packages using en-US UEFI HII string packages
No IFR data found
No IFR data found
No IFR data found
No IFR data found
No IFR data found
No IFR data found
No IFR data found
Extracting all UEFI HII form packages using en-US UEFI HII string packages
Extracting all UEFI HII form packages using en-US UEFI HII string packages
No IFR data found
Extracting all UEFI HII form packages using en-US UEFI HII string packages
```

每個含有 IFR 資料的檔案，`ifrextractor` 都會為它建立一個 `*.txt` 檔，裡面是解碼後的表單資料。
```
$ ls ~disk/*.txt
disk/0004_EBF8ED7C-0DD1-4787-84F1-F48D537DCACF.0.0.en-US.ifr.txt
disk/0004_EBF8ED7C-0DD1-4787-84F1-F48D537DCACF.1.0.en-US.ifr.txt
disk/0005_FE561596-E6BF-41A6-8376-C72B719874D0.0.0.en-US.ifr.txt
disk/0006_2A46715F-3581-4A55-8E73-2B769AAA30C5.0.0.en-US.ifr.txt
disk/0009_D9DCC5DF-4007-435E-9098-8970935504B2.0.0.en-US.ifr.txt
disk/0011_4B47D616-A8D6-4552-9D44-CCAD2E0F4CF9.0.0.en-US.ifr.txt
disk/0020_269D7962-BADC-44DA-815A-4AF4F293F3E0.0.0.en-US.ifr.txt
```

用 grep 在這些檔案中搜尋剛才在選單看到的目標 FormSet 名稱。
```
$ grep "Form with hidden settings" ~/disk/*.txt
../20_269D7962-BADC-44DA-815A-4AF4F293F3E0.0.0.en-US.ifr.txt:   Form FormId: 0x1, Title: "Form with hidden settings"
```

接著查看找到的檔案。
```
$ cat disk/0020_269D7962-BADC-44DA-815A-4AF4F293F3E0.0.0.en-US.ifr.txt
Program version: 1.5.1, Extraction mode: UEFI
FormSet Guid: 98259761-6B0B-4531-A74B-67AF5D8A8153, Title: "Formset with hidden settings", Help: "Formset with hidden settings"
        DefaultStore DefaultId: 0x0, Name: "Standard default"
        DefaultStore DefaultId: 0x1, Name: ""
        VarStore Guid: 3F5996A7-8B56-472C-9538-475F77157C84, VarStoreId: 0x1, Size: 0x4, Name: "FormData"
        VarStoreEfi Guid: 01539E15-2A73-4AAF-9D3E-437BFABB4666, VarStoreId: 0x2, Attributes: 0x3, Size: 0x4, Name: "FormEfiData"
        Form FormId: 0x1, Title: "Form with hidden settings"
                SuppressIf
                        True
                        CheckBox Prompt: "Show varstore settings", Help: "Show varstore settings", QuestionFlags: 0x0, QuestionId: 0x1, VarStoreId: 0x1, VarOffset: 0x0, Flags: 0x0, Default: Disabled, MfgDefault: Disabled
                                Default DefaultId: 0x0 Value: 0
                        End
                End
                SuppressIf
                        EqIdVal QuestionId: 0x1, Value: 0x0
                        Numeric Prompt: "Numeric prompt", Help: "Numeric help", QuestionFlags: 0x0, QuestionId: 0x2, VarStoreId: 0x1, VarOffset: 0x1, Flags: 0x21, Size: 16, Min: 0x0, Max: 0xA, Step: 0x1
                                Default DefaultId: 0x0 Value: 5
                        End
                        OneOf Prompt: "OneOf list prompt", Help: "OneOf list help", QuestionFlags: 0x0, QuestionId: 0x3, VarStoreId: 0x1, VarOffset: 0x3, Flags: 0x10, Size: 8, Min: 0x0, Max: 0x55, Step: 0x0
                                OneOfOption Option: "OneOf list option 1" Value: 0
                                OneOfOption Option: "OneOf list option 2" Value: 51, Default
                                OneOfOption Option: "OneOf list option 3" Value: 85
                        End
                End
                GrayOutIf
                        True
                        CheckBox Prompt: "Enable efivarstorage settings", Help: "Enable efivarstorage settings", QuestionFlags: 0x0, QuestionId: 0x4, VarStoreId: 0x2, VarOffset: 0x0, Flags: 0x0, Default: Disabled, MfgDefault: Disabled
                                Default DefaultId: 0x0 Value: 0
                        End
                End
                GrayOutIf
                        EqIdVal QuestionId: 0x4, Value: 0x0
                        Numeric Prompt: "Numeric EFI prompt", Help: "Numeric EFI help", QuestionFlags: 0x0, QuestionId: 0x5, VarStoreId: 0x2, VarOffset: 0x1, Flags: 0x21, Size: 16, Min: 0x0, Max: 0xA, Step: 0x1
                                Default DefaultId: 0x0 Value: 6
                        End
                        OneOf Prompt: "OneOf list EFI prompt", Help: "OneOf list EFI help", QuestionFlags: 0x0, QuestionId: 0x6, VarStoreId: 0x2, VarOffset: 0x3, Flags: 0x10, Size: 8, Min: 0x0, Max: 0x55, Step: 0x0
                                OneOfOption Option: "OneOf list option 1" Value: 0
                                OneOfOption Option: "OneOf list option 2" Value: 51
                                OneOfOption Option: "OneOf list option 3" Value: 85, Default
                        End
                End
        End
End
```

這裡有兩組設定。
- 由 suppressif TRUE 隱藏的 Checkbox [varstore]，勾選後會顯示以下兩個設定。
  - Numeric 選項 [varstore]
  - OneOf 選項 [varstore]

- 由 grayoutif TRUE 停用的 Checkbox [efivarstore]，勾選後會啟用以下兩個設定。
  - Numeric 選項 [efivarstore]
  - OneOf 選項 [efivarstore]

了解目標表單後，試著修改這個範例的隱藏設定。

# 使用 `HIIConfig.efi` 應用程式修改設定

從 `20_269D7962-BADC-44DA-815A-4AF4F293F3E0.0.0.en-US.ifr.txt` 的輸出可知，隱藏設定儲存在以下 `varstore` 和 `efivarstore` 元素中。
- `VarStore Guid: 3F5996A7-8B56-472C-9538-475F77157C84, VarStoreId: 0x1, Size: 0x4, Name: "FormData"`
- `VarStoreEfi Guid: 01539E15-2A73-4AAF-9D3E-437BFABB4666, VarStoreId: 0x2, Attributes: 0x3, Size: 0x4, Name: "FormEfiData"`

查看表單元素說明中的 `VarStoreId` 和 `VarOffset` 欄位，就能還原儲存區的內部結構。

| 元素 | 選單文字 | VarStoreId | VarOffset（位元組） | 大小（位元組） |
| -------- | ------------------------------- | ---------- | -------------------- | -------------------------------------------- |
| Checkbox | "Show varstore settings" | 1 | 0 | 1（由 Checkbox 型別決定） |
| Numeric | "Numeric prompt" | 1 | 1 | 2（元素標示為 `Size: 16`） |
| OneOf | "OneOf list prompt" | 1 | 3 | 1（元素標示為 `Size: 8`） |
| Checkbox | "Enable efivarstorage settings" | 2 | 0 | 1（由 Checkbox 型別決定） |
| Numeric | "Numeric EFI prompt" | 2 | 1 | 2（元素標示為 `Size: 16`） |
| OneOf | "OneOf list EFI prompt" | 2 | 3 | 1（元素標示為 `Size: 8`） |


可以用 `HIIConfig.efi dump` 列出 HII Database 的設定。搜尋 `varstore` 的 GUID，會找到以下設定。
```
GUID=a796593f568b2c479538475f77157c84 (3F5996A7-8B56-472C-9538-475F77157C84)
NAME=0046006f0072006d0044006100740061 (FormData)
PATH=01041400975b3d3fe8484a4f851e82e650930aeb7fff0400 (VenHw(3F3D5B97-48E8-4F4A-851E-82E650930AEB))
OFFSET=0  WIDTH=0000000000000004  VALUE=33000500
00 05 00 33                                      | ...3

GUID=a796593f568b2c479538475f77157c84 (3F5996A7-8B56-472C-9538-475F77157C84)
NAME=0046006f0072006d0044006100740061 (FormData)
PATH=01041400975b3d3fe8484a4f851e82e650930aeb7fff0400 (VenHw(3F3D5B97-48E8-4F4A-851E-82E650930AEB))
ALTCFG=0000
OFFSET=0000  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0001  WIDTH=0002  VALUE=0005
05 00                                            | ..
OFFSET=0003  WIDTH=0001  VALUE=33
33                                               | 3

GUID=a796593f568b2c479538475f77157c84 (3F5996A7-8B56-472C-9538-475F77157C84)
NAME=0046006f0072006d0044006100740061 (FormData)
PATH=01041400975b3d3fe8484a4f851e82e650930aeb7fff0400 (VenHw(3F3D5B97-48E8-4F4A-851E-82E650930AEB))
ALTCFG=0001
OFFSET=0000  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0001  WIDTH=0002  VALUE=0005
05 00                                            | ..
OFFSET=0003  WIDTH=0001  VALUE=33
33                                               | 3
```

目前 `FormData` 儲存區的各欄位都等於預設值。
- `FormData.CheckboxValue`（「Show varstore settings」）= 0
- `FormData.NumericValue`（「Numeric prompt」）= 0005
- `FormData.OneOfValue`（「OneOf list prompt」）= 33

也可以從輸出取得 `PATH` 的值（`VenHw(3F3D5B97-48E8-4F4A-851E-82E650930AEB)`），供 `HIIConfig.efi route` 和 `HIIConfig.efi extract` 指令使用。

可惜輸出中沒有 `efivarstore` 的設定。依原作者的說明，這是當時 EDK II 中 `EFI_HII_CONFIG_ROUTING_PROTOCOL.ExportConfig()` 的實作問題（[https://bugzilla.tianocore.org/show_bug.cgi?id=4639](https://bugzilla.tianocore.org/show_bug.cgi?id=4639)）。稍後再處理，先看 `varstore` 元素。

先顯示「Show varstore settings」這個 Checkbox 目前的設定。
```
FS0:\> HIIConfig.efi extract 3F5996A7-8B56-472C-9538-475F77157C84 FormData VenHw(3F3D5B97-48E8-4F4A-851E-82E650930AEB)

Request: GUID=a796593f568b2c479538475f77157c84&NAME=0046006f0072006d0044006100740061&PATH=01041400975b3d3fe8484a4f851e82e650930aeb7fff0400
Response: GUID=a796593f568b2c479538475f77157c84&NAME=0046006f0072006d0044006100740061&PATH=01041400975b3d3fe8484a4f851e82e650930aeb7fff0400&OFFSET=0000&WIDTH=0001&VALUE=00&OFFSET=0001&WIDTH=0002&VALUE=0005&OFFSET=0003&WIDTH=0001&VALUE=33&GUID=a796593f568b2c479538475f77157c84&NAME=0046006f0072006d0044006100740061&PATH=01041<...>


GUID=a796593f568b2c479538475f77157c84 (3F5996A7-8B56-472C-9538-475F77157C84)
NAME=0046006f0072006d0044006100740061 (FormData)
PATH=01041400975b3d3fe8484a4f851e82e650930aeb7fff0400 (VenHw(3F3D5B97-48E8-4F4A-851E-82E650930AEB))
OFFSET=0000  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0001  WIDTH=0002  VALUE=0005
05 00                                            | ..
OFFSET=0003  WIDTH=0001  VALUE=33
33                                               | 3

GUID=a796593f568b2c479538475f77157c84 (3F5996A7-8B56-472C-9538-475F77157C84)
NAME=0046006f0072006d0044006100740061 (FormData)
PATH=01041400975b3d3fe8484a4f851e82e650930aeb7fff0400 (VenHw(3F3D5B97-48E8-4F4A-851E-82E650930AEB))
ALTCFG=0000
OFFSET=0000  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0001  WIDTH=0002  VALUE=0005
05 00                                            | ..
OFFSET=0003  WIDTH=0001  VALUE=33
33                                               | 3

GUID=a796593f568b2c479538475f77157c84 (3F5996A7-8B56-472C-9538-475F77157C84)
NAME=0046006f0072006d0044006100740061 (FormData)
FS0:\> 041400975b3d3fe8484a4f851e82e650930aeb7fff0400 (VenHw(3F3D5B97-48E8-4F4A-851E-82E650930AEB))
ALTCFG=0001
OFFSET=0000  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0001  WIDTH=0002  VALUE=0005
05 00                                            | ..
OFFSET=0003  WIDTH=0001  VALUE=33
33                                               | 3
```
輸出與 `HIIConfig.efi dump` 中的對應內容大致相同，這次則確認能單獨取得一個設定。

接著勾選這個 Checkbox。
```
FS0:\> HIIConfig.efi route 3F5996A7-8B56-472C-9538-475F77157C84 FormData VenHw(3F3D5B97-48E8-4F4A-851E-82E650930AEB) 0000 0001 01

Request: GUID=a796593f568b2c479538475f77157c84&NAME=0046006f0072006d0044006100740061&PATH=01041400975b3d3fe8484a4f851e82e650930aeb7fff0400&OFFSET=0000&WIDTH=0001&VALUE=01
```

回到 Driver 的表單，就能確認原先隱藏的設定已經顯示出來。

![Form2](Form2.png?raw=true "Form2")

接著來看如何處理 `efivarstore` 的設定。

因為上述問題，我們無法匯出 `efivarstore` 的設定（使用 `HIIConfig.efi dump` 時），不過仍可以試試 extract 和 route。使用 `HIIConfig extract/route` 需要知道儲存區的 `DevicePath`。既然 `varstore` 和 `efivarstore` 由同一個 Driver 建立，就試著使用同一個 `VenHw(3F3D5B97-48E8-4F4A-851E-82E650930AEB)`，取得「Enable efivarstorage settings」這個 Checkbox 的值。
```
FS0:\> HIIConfig.efi extract 01539E15-2A73-4AAF-9D3E-437BFABB4666 FormEfiData VenHw(3F3D5B97-48E8-4F4A-851E-82E650930AEB)

Request: GUID=159e5301732aaf4a9d3e437bfabb4666&NAME=0046006f0072006d0045006600690044006100740061&PATH=01041400975b3d3fe8484a4f851e82e650930aeb7fff0400
Response: GUID=159e5301732aaf4a9d3e437bfabb4666&NAME=0046006f0072006d0045006600690044006100740061&PATH=01041400975b3d3fe8484a4f851e82e650930aeb7fff0400&OFFSET=0000&WIDTH=0001&VALUE=01&OFFSET=0001&WIDTH=0002&VALUE=0002&OFFSET=0003&WIDTH=0001&VALUE=00&GUID=159e5301732aaf4a9d3e437bfabb4666&NAME=0046006f0072006d004500660069004<...>


GUID=159e5301732aaf4a9d3e437bfabb4666 (01539E15-2A73-4AAF-9D3E-437BFABB4666)
NAME=0046006f0072006d0045006600690044006100740061 (FormEfiData)
PATH=01041400975b3d3fe8484a4f851e82e650930aeb7fff0400 (VenHw(3F3D5B97-48E8-4F4A-851E-82E650930AEB))
OFFSET=0000  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0001  WIDTH=0002  VALUE=0006
06 00                                            | ..
OFFSET=0003  WIDTH=0001  VALUE=55
55                                               | U

GUID=159e5301732aaf4a9d3e437bfabb4666 (01539E15-2A73-4AAF-9D3E-437BFABB4666)
NAME=0046006f0072006d0045006600690044006100740061 (FormEfiData)
PATH=01041400975b3d3fe8484a4f851e82e650930aeb7fff0400 (VenHw(3F3D5B97-48E8-4F4A-851E-82E650930AEB))
ALTCFG=0000
OFFSET=0000  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0001  WIDTH=0002  VALUE=0006
06 00                                            | ..
OFFSET=0003  WIDTH=0001  VALUE=55
55                                               | U

GUID=159e5301732aaf4a9d3e437bfabb4666 (01539E15-2A73-4AAF-9D3E-437BFABB4666)
NAME=0046006f0072006d0045006600690044006100740061 (FormEfiData)
FS0:\> 041400975b3d3fe8484a4f851e82e650930aeb7fff0400 (VenHw(3F3D5B97-48E8-4F4A-851E-82E650930AEB))
ALTCFG=0001
OFFSET=0000  WIDTH=0001  VALUE=00
00                                               | .
OFFSET=0001  WIDTH=0002  VALUE=0006
06 00                                            | ..
OFFSET=0003  WIDTH=0001  VALUE=55
55                                               | U
```
這個例子順利取得了 `efivarstore` 的設定。如果找不到，稍後「變更 efivarstore 設定的另一種方式」一節還會介紹其他做法。

試著修改「Enable efivarstorage settings」這個 Checkbox 的值。
```
FS0:\> HIIConfig.efi route 01539E15-2A73-4AAF-9D3E-437BFABB4666 FormEfiData VenHw(3F3D5B97-48E8-4F4A-851E-82E650930AEB) 0000 0001 01

Request: GUID=159e5301732aaf4a9d3e437bfabb4666&NAME=0046006f0072006d0045006600690044006100740061&PATH=01041400975b3d3fe8484a4f851e82e650930aeb7fff0400&OFFSET=0000&WIDTH=0001&VALUE=01
```

回到選單查看變更。

![Form3](Form3.png?raw=true "Form3")

現在可以看到原先受 `grayoutif` 和 `suppressif` 限制的設定，也能直接從選單修改了！

# 如果設定無法顯示在選單中呢？

在範例中，勾選 Checkbox 後，就能從選單直接修改原先隱藏的設定。但有些表單沒有這類 Checkbox，設定始終受到 `suppressif TRUE` 或 `grayoutif TRUE` 限制。

這時可以用 `HIIConfig.efi route` 直接修改範例中的設定，再用 `HIIConfig.efi extract` 確認變更。

例如，將 `FormData.OneOfValue`（「OneOf list prompt」）從 option2 改成 option3，再將 `FormEfiData.NumericValue`（「Numeric EFI prompt」）從 6 改成 3。
```
FS0:\> HIIConfig.efi route 3F5996A7-8B56-472C-9538-475F77157C84 FormData VenHw(3F3D5B97-48E8-4F4A-851E-82E650930AEB) 0003 0001 55
Request: GUID=a796593f568b2c479538475f77157c84&NAME=0046006f0072006d0044006100740061&PATH=01041400975b3d3fe8484a4f851e82e650930aeb7fff0400&OFFSET=0003&WIDTH=0001&VALUE=55
FS0:\> HIIConfig.efi route 01539E15-2A73-4AAF-9D3E-437BFABB4666 FormEfiData VenHw(3F3D5B97-48E8-4F4A-851E-82E650930AEB) 0001 0002 0003
Request: GUID=159e5301732aaf4a9d3e437bfabb4666&NAME=0046006f0072006d0045006600690044006100740061&PATH=01041400975b3d3fe8484a4f851e82e650930aeb7fff0400&OFFSET=0001&WIDTH=0002&VALUE=0003
```

現在進入表單，就會看到值已成功更新。

![Form4](Form4.png?raw=true "Form4")

# 變更 `efivarstore` 設定的另一種方式

由於本例使用的 EDK II 版本中 `EFI_HII_CONFIG_ROUTING_PROTOCOL.ExportConfig()` 的實作有問題，我們無法列出 `efivarstore` 儲存區並取得其 Device Path。前面的例子剛好能沿用另一個 `varstore` 儲存區的 Device Path。如果不知道 `efivarstore` 的 Device Path，該怎麼辦？

可以用 Shell 的 `dmpstore` 指令直接匯出並修改 `efivarstore` 底層的 EFI 變數。先前課程已經學過這種修改方式，這裡再完整走一次流程。

用以下指令顯示儲存區目前的值。
```
FS0:\> dmpstore -guid 01539E15-2A73-4AAF-9D3E-437BFABB4666
Variable NV+BS '01539E15-2A73-4AAF-9D3E-437BFABB4666:FormEfiData' DataSize = 0x04
  00000000: 01 03 00 55                                      *...U*
```

接著儲存匯出的資料。
```
FS0:\> dmpstore -guid 01539E15-2A73-4AAF-9D3E-437BFABB4666 -s FormEfiData
Save variable to file: FormEfiData.
Variable NV+BS '01539E15-2A73-4AAF-9D3E-437BFABB4666:FormEfiData' DataSize = 0x04
```

使用 Shell 的 `hexedit` 指令編輯檔案。
```
FS0:\> hexedit FormEfiData
```

儲存區的設定在接近檔案末尾的位置。
![dmpstore1](dmpstore1.png?raw=true "dmpstore1")

將 `0300` 改為 `0700`，變更 Numeric 選項的值。

![dmpstore2](dmpstore2.png?raw=true "dmpstore2")

按 `Ctrl-S` 儲存更新後的緩衝區，再按 `Ctrl-Q` 離開編輯器。

還記得先前課程提過，要正確載入更新後的變數，必須重新計算檔案中的檢查碼。這裡可以用先前寫的 `UpdateDmpstoreDump.efi` 應用程式。
```
FS0:\> UpdateDmpstoreDump.efi FormEfiData
```

現在檢查檔案，就能看到末尾的 4 位元組檢查碼已經更新。

![dmpstorer3](dmpstore3.png?raw=true "dmpstore3")

載入更新後的檔案，修改 EFI 變數的內容。
```
FS0:\> dmpstore -guid 01539E15-2A73-4AAF-9D3E-437BFABB4666 -l FormEfiData
Load and set variables from file: FormEfiData.
Variable NV+BS '01539E15-2A73-4AAF-9D3E-437BFABB4666:FormEfiData' DataSize = 0x04
```

回到表單，確認選單確實反映了這次變更。

![Form5](Form5.png?raw=true "Form5")

# 實機上的隱藏設定

這一課研究了如何在 HII Database 找出並修改隱藏設定。不過在實際系統中，即使找到了設定，也無法保證 UEFI 程式碼真的會使用它。

例如，找到「PCIe speed」選項並改為「Gen1」。重新開機後設定仍然保留，看來一切正常，你可能預期 PCIe 已經以 Gen1 速率運作，實際觀察卻發現 PCIe 的行為完全沒變。這是可能發生的。你改動了儲存區的選項，Driver 的程式碼卻未必會讀取或使用它。

因此值得實際驗證設定是否生效。

# 修改 BIOS 設定的其他工具

本課使用 `ShowHIIext.efi/HIIConfig.efi` 和 `UpdateDmpstoreDump.efi` 應用程式修改 BIOS 設定。這些都是我們先前從頭撰寫的工具。

過去也有人研究過如何調整隱藏的 BIOS 設定。

較知名的做法是使用修改過的 GRUB Bootloader。這個版本新增了 `setup_var` 指令和幾種變體，可用來修改 BIOS 設定。

可以參考 @datasone 的原始方案 [grub-mod-setup_var](https://github.com/datasone/grub-mod-setup_var)。

原作者後來建議使用 [setup_var.efi](https://github.com/datasone/setup_var.efi)，這是以 Rust 重寫的進階版本。

# `HiddenSettings` 的 Driver 程式碼

如本課開頭所說，以下是 `HiddenSettings` 這個 Driver 的表單程式碼。

`UefiLessonsPkg/HiddenSettings/Form.vfr`:
```
#include <Uefi/UefiMultiPhase.h>
#include "Data.h"

formset
  guid     = FORMSET_GUID,
  title    = STRING_TOKEN(FORMSET_TITLE),
  help     = STRING_TOKEN(FORMSET_HELP),

  varstore VARIABLE_STRUCTURE,
    name  = FormData,
    guid  = STORAGE_GUID;

  efivarstore VARIABLE_STRUCTURE,
    attribute = EFI_VARIABLE_BOOTSERVICE_ACCESS | EFI_VARIABLE_NON_VOLATILE,
    name  = FormEfiData,
    guid  = STORAGE_EFI_GUID;

  defaultstore StandardDefault,
    prompt      = STRING_TOKEN(STANDARD_DEFAULT_PROMPT),
    attribute   = 0x0000;

  form
    formid = 1,
    title = STRING_TOKEN(FORMID1_TITLE);

suppressif TRUE;
    checkbox
      varid = FormData.CheckboxValue,
      prompt = STRING_TOKEN(CHECKBOX_PROMPT),
      help = STRING_TOKEN(CHECKBOX_HELP),
      default = FALSE, defaultstore = StandardDefault,
    endcheckbox;
endif;

suppressif ideqval FormData.CheckboxValue == 0;
    numeric
      name = NumericQuestion,
      varid = FormData.NumericValue,
      prompt = STRING_TOKEN(NUMERIC_PROMPT),
      help = STRING_TOKEN(NUMERIC_HELP),
      flags = NUMERIC_SIZE_2 | DISPLAY_UINT_HEX,
      minimum = 0,
      maximum = 10,
      step = 1,
      default = 5, defaultstore = StandardDefault,
    endnumeric;

    oneof
      name = OneOfQuestion,
      varid = FormData.OneOfValue,
      prompt = STRING_TOKEN(ONEOF_PROMPT),
      help = STRING_TOKEN(ONEOF_HELP),
      option text = STRING_TOKEN(ONEOF_OPTION1), value = 0x00, flags = 0;
      option text = STRING_TOKEN(ONEOF_OPTION2), value = 0x33, flags = DEFAULT;
      option text = STRING_TOKEN(ONEOF_OPTION3), value = 0x55, flags = 0;
    endoneof;
endif;

grayoutif TRUE;
    checkbox
      varid = FormEfiData.CheckboxValue,
      prompt = STRING_TOKEN(CHECKBOX_EFI_PROMPT),
      help = STRING_TOKEN(CHECKBOX_EFI_HELP),
      default = FALSE, defaultstore = StandardDefault,
    endcheckbox;
endif;

grayoutif ideqval FormEfiData.CheckboxValue == 0;
    numeric
      name = NumericEfiQuestion,
      varid = FormEfiData.NumericValue,
      prompt = STRING_TOKEN(NUMERIC_EFI_PROMPT),
      help = STRING_TOKEN(NUMERIC_EFI_HELP),
      flags = NUMERIC_SIZE_2 | DISPLAY_UINT_HEX,
      minimum = 0,
      maximum = 10,
      step = 1,
      default = 6, defaultstore = StandardDefault,
    endnumeric;

    oneof
      name = OneOfEfiQuestion,
      varid = FormEfiData.OneOfValue,
      prompt = STRING_TOKEN(ONEOF_EFI_PROMPT),
      help = STRING_TOKEN(ONEOF_EFI_HELP),
      option text = STRING_TOKEN(ONEOF_OPTION1), value = 0x00, flags = 0;
      option text = STRING_TOKEN(ONEOF_OPTION2), value = 0x33, flags = 0;
      option text = STRING_TOKEN(ONEOF_OPTION3), value = 0x55, flags = DEFAULT;
    endoneof;
endif;

  endform;
endformset;
```

`UefiLessonsPkg/HiddenSettings/Data.h`:
```
#ifndef _DATA_H_
#define _DATA_H_

#define FORMSET_GUID  {0x98259761, 0x6b0b, 0x4531, {0xa7, 0x4b, 0x67, 0xaf, 0x5d, 0x8a, 0x81, 0x53}}
#define DATAPATH_GUID {0x3f3d5b97, 0x48e8, 0x4f4a, {0x85, 0x1e, 0x82, 0xe6, 0x50, 0x93, 0x0a, 0xeb}}
#define STORAGE_GUID  {0x3f5996a7, 0x8b56, 0x472c, {0x95, 0x38, 0x47, 0x5f, 0x77, 0x15, 0x7c, 0x84}}
#define STORAGE_EFI_GUID  {0x01539e15, 0x2a73, 0x4aaf, {0x9d, 0x3e, 0x43, 0x7b, 0xfa, 0xbb, 0x46, 0x66}}

#pragma pack(1)
typedef struct {
  UINT8 CheckboxValue;
  UINT16 NumericValue;
  UINT8 OneOfValue;
} VARIABLE_STRUCTURE;
#pragma pack()

#endif
```

可以將原始 VFR 和 `ifrextractor` 解碼後的檔案互相比較。C 原始碼沒有特別之處，有興趣可以查看[範例原始碼](../../UefiLessonsPkg/HiddenSettings)。

