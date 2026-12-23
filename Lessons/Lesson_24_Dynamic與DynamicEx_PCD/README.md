# Lesson 24｜認識 Dynamic／DynamicEx PCD

[回到課程目錄](../../README.md#課程目錄)

到目前為止看過的 PCD 都只在個別 Module 內生效。`PcdsFixedAtBuild` 和 `PcdsFeatureFlag` 是簡單的巨集定義，`PcdsPatchableInModule` 則是 Module 內的變數。
這些 PCD 無法在 Module 之間傳遞資訊。例如某個 Module 更新 PCD 後，另一個 Module 無法讀到更新後的值。在完整的 UEFI 韌體映像檔中，這種能力很有用。
好在另一類 PCD 可以解決這個問題，稱為 `PcdsDynamic`。
想一想，這些 PCD 值該放在哪裡？既然整個 Platform 的 Module 都要共用，就需要一個共用資料庫，並提供所有 Module 都能存取的已知介面。還得讀取 DEC、INF、DSC 裡所有的 Dynamic PCD 設定，建立資料庫的初始值。

共用的 PCD 資料庫 Module 位於 [https://github.com/tianocore/edk2/tree/master/MdeModulePkg/Universal/PCD](https://github.com/tianocore/edk2/tree/master/MdeModulePkg/Universal/PCD)。
PEI 和 DXE 階段都要存取 PCD 資料庫，因此各有一個 Module，分別是 PEI 版 [https://github.com/tianocore/edk2/tree/master/MdeModulePkg/Universal/PCD/Pei](https://github.com/tianocore/edk2/tree/master/MdeModulePkg/Universal/PCD/Pei) 和 DXE 版 [https://github.com/tianocore/edk2/tree/master/MdeModulePkg/Universal/PCD/Dxe](https://github.com/tianocore/edk2/tree/master/MdeModulePkg/Universal/PCD/Dxe)。

為了使用 Dynamic PCD，Platform 整合人員必須將這些 Module 放入最終映像檔，並在各階段一開始就載入。我們照例使用 OVMF 做實驗，它已經包含這些 Module。

接下來看看建置系統解析整個 Platform 的 DEC、INF、DSC 後，產生了什麼樣的 PCD 資料庫檔案。

檔案位於下列路徑。
- `Build/OvmfX64/RELEASE_GCC5/X64/MdeModulePkg/Universal/PCD/Pei/Pcd/OUTPUT/PEIPcdDataBase.raw`
- `Build/OvmfX64/RELEASE_GCC5/X64/MdeModulePkg/Universal/PCD/Dxe/Pcd/OUTPUT/DXEPcdDataBase.raw`

建置系統會產生這些檔案，是因為對應 Module 的 INF 檔有下列定義。
[https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/PCD/Pei/Pcd.inf](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/PCD/Pei/Pcd.inf)
```
[Defines]
  ...
  PCD_IS_DRIVER                  = PEI_PCD_DRIVER
```
[https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/PCD/Dxe/Pcd.inf](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/PCD/Dxe/Pcd.inf)
```
[Defines]
  ...
  PCD_IS_DRIVER                  = DXE_PCD_DRIVER
```

PEI 資料庫收錄只在 PEI 使用的 PCD，以及 PEI 和 DXE 共用的 PCD。DXE 資料庫則只收錄 DXE 專用的 PCD。PEI 的資料庫 Module 只能存取自己的資料庫，DXE 的 Module 則能存取兩者。這樣既能避免重複儲存，又能在 DXE 階段取得全部 PCD。PEI 階段只保留必要的 PCD，是為了盡量減少記憶體用量。

# [PEI|DXE]PcdDataBase.raw 格式

可以用 `hexdump` 工具查看檔案內容。
```
$ hexdump Build/OvmfX64/RELEASE_GCC5/X64/MdeModulePkg/Universal/PCD/Pei/Pcd/OUTPUT/PEIPcdDataBase.raw -C
00000000  3c 19 7d 3c 2c 68 14 4c  a6 8f 55 2d ea 4f 43 7e  |<.}<,h.L..U-.OC~|
00000010  07 00 00 00 f8 00 00 00  00 00 00 00 00 00 00 00  |................|
00000020  f8 00 00 00 60 00 00 00  84 00 00 00 6c 00 00 00  |....`.......l...|
00000030  dc 00 00 00 f0 00 00 00  f2 00 00 00 50 00 00 00  |............P...|
00000040  00 00 00 00 16 00 03 00  01 00 da da da da da da  |................|
00000050  01 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000060  00 00 00 00 08 00 00 00  40 00 00 00 05 00 03 00  |........@.......|
00000070  14 00 00 00 04 00 03 00  15 00 00 00 06 00 03 00  |................|
00000080  16 00 00 00 54 01 10 01  f8 00 00 08 00 01 00 08  |....T...........|
00000090  08 01 00 08 10 01 00 08  55 01 10 01 48 01 00 04  |........U...H...|
000000a0  4c 01 00 04 68 00 00 04  56 01 10 01 50 01 00 02  |L...h...V...P...|
000000b0  18 01 00 08 20 01 00 08  28 01 00 08 30 01 00 08  |.... ...(...0...|
000000c0  38 01 00 08 60 00 00 08  57 01 10 01 f6 00 00 02  |8...`...W.......|
000000d0  ec 00 00 10 52 01 00 02  40 01 00 08 49 f0 af a1  |....R...@...I...|
000000e0  eb fd 2a 44 b3 20 13 ab  4c b7 2b bc 00 00 00 00  |..*D. ..L.+.....|
000000f0  00 00 01 00 01 00 08 00                           |........|
000000f8

$ hexdump Build/OvmfX64/RELEASE_GCC5/X64/MdeModulePkg/Universal/PCD/Dxe/Pcd/OUTPUT/DXEPcdDataBase.raw -C
00000000  3c 19 7d 3c 2c 68 14 4c  a6 8f 55 2d ea 4f 43 7e  |<.}<,h.L..U-.OC~|
00000010  07 00 00 00 e0 00 00 00  00 00 00 00 00 00 00 00  |................|
00000020  e0 00 00 00 2e 00 00 00  78 00 00 00 70 00 00 00  |........x...p...|
00000030  c0 00 00 00 d0 00 00 00  d1 00 00 00 50 00 00 00  |............P...|
00000040  00 00 00 00 12 00 00 00  01 00 da da da da da da  |................|
00000050  01 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000060  80 02 00 00 e0 01 00 00  20 03 00 00 58 02 00 00  |........ ...X...|
00000070  00 00 00 00 00 00 00 00  00 01 00 04 04 01 00 04  |................|
00000080  e0 00 00 08 e8 00 00 08  f0 00 00 08 60 00 00 04  |............`...|
00000090  64 00 00 04 0a 01 00 01  d5 00 00 02 0b 01 10 01  |d...............|
000000a0  68 00 00 04 6c 00 00 04  08 01 00 02 d7 00 00 01  |h...l...........|
000000b0  d8 00 00 01 f8 00 00 08  0c 01 10 01 0d 01 10 01  |................|
000000c0  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
000000d0  00 00 00 00 00 08 02 01  01 da da da da da da da  |................|
000000e0
```

這些資料庫開頭都有一個標頭結構，定義見 [https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Include/Guid/PcdDataBaseSignatureGuid.h](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Include/Guid/PcdDataBaseSignatureGuid.h)。
```cpp
typedef struct {
  GUID            Signature;                    // PcdDataBaseGuid.
  UINT32          BuildVersion;
  UINT32          Length;                       // Length of DEFAULT SKU PCD DB
  SKU_ID          SystemSkuId;                  // Current SkuId value.
  UINT32          LengthForAllSkus;             // Length of all SKU PCD DB
  UINT32          UninitDataBaseSize;           // Total size for PCD those default value with 0.
  TABLE_OFFSET    LocalTokenNumberTableOffset;
  TABLE_OFFSET    ExMapTableOffset;
  TABLE_OFFSET    GuidTableOffset;
  TABLE_OFFSET    StringTableOffset;
  TABLE_OFFSET    SizeTableOffset;
  TABLE_OFFSET    SkuIdTableOffset;
  TABLE_OFFSET    PcdNameTableOffset;
  UINT16          LocalTokenCount;              // LOCAL_TOKEN_NUMBER for all.
  UINT16          ExTokenCount;                 // EX_TOKEN_NUMBER for DynamicEx.
  UINT16          GuidTableCount;               // The Number of Guid in GuidTable.
  UINT8           Pad[6];                       // Pad bytes to satisfy the alignment.
} PCD_DATABASE_INIT;
```

接下來逐一查看這個結構的欄位。

## Signature
```
GUID            Signature;
```
第一個欄位是 GUID，值如下。
```cpp
#define PCD_DATA_BASE_SIGNATURE_GUID \
{ 0x3c7d193c, 0x682c, 0x4c14, { 0xa6, 0x8f, 0x55, 0x2d, 0xea, 0x4f, 0x43, 0x7e } }
```
觀察 `hexdump` 的輸出，會發現兩個檔案都以這個值開頭。PCD 資料庫程式會檢查這個值，確認讀到的確實是 PCD 資料庫檔案。

## BuildVersion 版本欄位
```
UINT32          BuildVersion;
```
PCD 資料庫格式可能隨著 edk2 演進而改變。格式變更時必須遞增 `BuildVersion`，本例的版本是 7。PEI 與 DXE 的 PCD 資料庫 Module 以及建置工具都必須使用相同版本。
資料庫 Module 會以程式碼檢查版本是否一致。

[https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/PCD/Pei/Service.h](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/PCD/Pei/Service.h)
```cpp
/
// Please make sure the PCD Serivce PEIM Version is consistent with
// the version of the generated PEIM PCD Database by build tool.
//
#define PCD_SERVICE_PEIM_VERSION  7

//
// PCD_PEI_SERVICE_DRIVER_VERSION is defined in Autogen.h.
//
#if (PCD_SERVICE_PEIM_VERSION != PCD_PEI_SERVICE_DRIVER_VERSION)
  #error "Please make sure the version of PCD PEIM Service and the generated PCD PEI Database match."
#endif
```
[https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/PCD/Dxe/Service.h](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/PCD/Dxe/Service.h)
```cpp
//
// Please make sure the PCD Serivce DXE Version is consistent with
// the version of the generated DXE PCD Database by build tool.
//
#define PCD_SERVICE_DXE_VERSION  7

//
// PCD_DXE_SERVICE_DRIVER_VERSION is defined in Autogen.h.
//
#if (PCD_SERVICE_DXE_VERSION != PCD_DXE_SERVICE_DRIVER_VERSION)
  #error "Please make sure the version of PCD DXE Service and the generated PCD DXE Database match."
#endif
```

例如這次提交 [https://github.com/tianocore/edk2/commit/7c73626513238176bdd16dca14fcf3f9e10bcc81](https://github.com/tianocore/edk2/commit/7c73626513238176bdd16dca14fcf3f9e10bcc81) 就把版本從 6 更新到 7。

# Length
```
UINT32          Length;
UINT32          UninitDataBaseSize;
```
edk2 完成建置計算後，部分 PCD 的值會是 0。這類 PCD 可能很多，全部放進 Flash 映像檔會浪費空間。因此 `*.raw` 映像檔會省略可在載入時歸零的資料，`Length` 代表實際儲存的映像檔大小。
```
|.........| 0
|.........|
|.........|
___________ Length
```
PEI 和 DXE 的資料庫 Module 在操作 PCD 時，需要讓所有 PCD 都有記憶體空間可供寫入。從 `UninitDataBaseSize` 欄位就能得知還要預留多少空間。
```
|.........| 0
|.........|
|.........|
___________ Length
|000000000|
|000000000|
|000000000|
___________ Length + UninitDataBaseSize
```

## LocalTokenNumberTable
```
TABLE_OFFSET    LocalTokenNumberTableOffset;
...
UINT16          LocalTokenCount;
```
這是最重要的部分。`TABLE_OFFSET` 的型別是 `UINT32`，表示 LocalToken 表的位移量。表內共有 `LocalTokenCount` 筆記錄，每筆（即一個 LocalToken）都是 `UINT32`，可表示如下。
```
union {
  UINT32 LocalToken;
  struct {
    UINT32 pcd_type : 4;
    UINT32 pcd_datum_type : 8;
    UINT32 offset : 20;
  }
}
```
- `pcd_type` 為 PCD 類型，可以是 `DATA`、`HII` 或 `VPD`。後面還會介紹這些分類。
- `pcd_datum_type` 為 PCD 的資料型別（UINT8、UINT16、UINT32、UINT64、VOID\*）。
- `offset` 為這個 PCD 的初始資料在資料庫映像檔中的位移量。

Local Token 依序從 1 開始編號，編號本身不另行儲存。韌體 Module 要操作 PCD 時，會向資料庫要求讀寫第幾號 Local Token 對應的 PCD。資料庫讀取該筆記錄，找出 `offset` 所指的資料，再依 `pcd_type` 和 `pcd_datum_type` 解讀。這就是 `[PcdsDynamic]` 的運作方式。

注意，PEI 和 DXE 資料庫的編號是連續的。PEI 的 Local Token 編號範圍是 `1 .. (PEI_DB.LocalTokenCount)`，DXE 則從 `PEI_DB.LocalTokenCount + 1` 起，接續編排 `DXE_DB.LocalTokenCount` 筆。

## `ExMapTable` 與 `GuidTable`，以及為何需要 `[PcdsDynamic]` 和 `[PcdsDynamicEx]`
```
TABLE_OFFSET    ExMapTableOffset;
TABLE_OFFSET    GuidTableOffset;
UINT16          ExTokenCount;
UINT16          GuidTableCount;
```

用 Local Token 編號指定 PCD 很方便，前提是知道 `PCD<-->LocalToken` 的對應關係。若 Module 和 PCD 資料庫在建置 Flash 映像檔（本例為 OVMF）時一起產生，就能取得這份對照。
有時 Flash 映像檔已經建好，我們另外撰寫的 Module 仍需使用其中的 PCD。EDK II 為此提供 `[PcdsDynamicEx]` 機制，透過 `GUID+ExTokenNumber` 的組合指定 Dynamic PCD。`ExTokenNumber` 的型別為 `UINT32`，每個 PCD 的這組識別值都必須唯一。
PCD 資料庫收到指定 `GUID+ExTokenNumber` 的要求後，會先檢查 GUID 是否存在。資料庫共有 `GuidTableCount` 個 GUID，從檔案中的 `GuidTableOffset` 開始排列。找到相符的 GUID 後，先記下它的索引。
接著查詢 `ExMapTable`，這張表位於 `ExMapTableOffset`，共有 `ExTokenCount` 筆記錄，每筆格式如下。
```cpp
typedef struct  {
  UINT32    ExTokenNumber;
  UINT16    TokenNumber;        // local token index in the LocalTokenNumberTable
  UINT16    ExGuidIndex;        // GUID index in the GuidTable
} DYNAMICEX_MAPPING;
```
若某筆記錄的 `ExTokenNumber` 相符，且 `ExGuidIndex` 對應到指定的 `GUID`，就找到了 LocalToken 編號。後續步驟與 `[PcdsDynamic]` 相同。由此也能推知，`ExTokenCount` 一定小於或等於 `LocalTokenCount`。

## `StringTable` 與 `SizeTable`
```
TABLE_OFFSET    StringTableOffset;
TABLE_OFFSET    SizeTableOffset;
```
資料庫回傳 PCD 值時，除了位移量，還要知道資料大小。基本型別的大小固定，例如 `pcd_datum_type` 為 `UINT64` 時，資料占 8 位元組。若資料是結構或字串，則要透過 Local Token 的 `offset` 查詢位於 `StringTableOffset` 的 StringTable。表內的 `UINT32` 值用來定位實際資料。資料大小記錄在 `SizeTable`，這張表位於 `SizeTableOffset`，元素格式如下。
```
struct {
  UINT16 MaxSize;
  UINT16 CurrentSize;
}
```
這裡也沒有明列編號。從頭走訪 `LocalTokenNumberTable`，計算目標 Local Token 之前有多少個字串或指標型別的 PCD，所得數字就是對應記錄在 `SizeTable` 中的索引。

# AutoGen 檔案

從上一節可以看出，解析資料庫並不容易。好在 EDK II 會在 AutoGen 檔案裡提供一些線索。
例如 PEI PCD 資料庫的 AutoGen 檔案會包含下列內容。

`Build/OvmfX64/RELEASE_GCC5/X64/MdeModulePkg/Universal/PCD/Pei/Pcd/DEBUG/AutoGen.h`:
```
//
// External PCD database debug information
//
#if 0
#define PEI_GUID_TABLE_SIZE                1U
#define PEI_STRING_TABLE_SIZE              2U
#define PEI_SKUID_TABLE_SIZE               1U
#define PEI_LOCAL_TOKEN_NUMBER_TABLE_SIZE  22
#define PEI_LOCAL_TOKEN_NUMBER             22
#define PEI_EXMAPPING_TABLE_SIZE           3U
#define PEI_EX_TOKEN_NUMBER                3U
#define PEI_SIZE_TABLE_SIZE                2U
#define PEI_GUID_TABLE_EMPTY               FALSE
#define PEI_STRING_TABLE_EMPTY             FALSE
#define PEI_SKUID_TABLE_EMPTY              TRUE
#define PEI_DATABASE_EMPTY                 FALSE
#define PEI_EXMAP_TABLE_EMPTY              FALSE

typedef struct {
  ...
} PEI_PCD_DATABASE_INIT;

typedef struct {
  ...
} PEI_PCD_DATABASE_UNINIT;

typedef struct {
  PEI_PCD_DATABASE_INIT    Init;
  PEI_PCD_DATABASE_UNINIT  Uninit;
} PEI_PCD_DATABASE;
#endif
```
`Build/OvmfX64/RELEASE_GCC5/X64/MdeModulePkg/Universal/PCD/Pei/Pcd/DEBUG/AutoGen.c`:
```
//
// External PCD database debug information
//
#if 0
PEI_PCD_DATABASE_INIT gPEIPcdDbInit = {
  ...
};
#endif
```
在 `PEI_PCD_DATABASE_INIT` 和 `PEI_PCD_DATABASE_UNINIT` 結構裡可以找到 PCD 的內容與註解。整段程式碼都放在 `#if 0 .. #endif` 之間，不會編入程式，純粹供開發人員參考。

DXE PCD 資料庫的 AutoGen 檔案也有類似的註解。
- `Build/OvmfX64/RELEASE_GCC5/X64/MdeModulePkg/Universal/PCD/Dxe/Pcd/DEBUG/AutoGen.h`
- `Build/OvmfX64/RELEASE_GCC5/X64/MdeModulePkg/Universal/PCD/Dxe/Pcd/DEBUG/AutoGen.c`

# PCD_TABLE_parser

`AutoGen` 檔案裡的資訊很有用，但有時查找不方便，因此我寫了 `PCD_TABLE_parser` 工具。

先複製儲存庫並建置。
```
$ git clone https://github.com/Kostr/PCD_TABLE_parser.git ~/PCD_TABLE_parser
$ cd ~/PCD_TABLE_parser
$ make
cc    -c -o main.o main.c
cc    -c -o guids.o guids.c
cc    -c -o utils.o utils.c
gcc main.o guids.o utils.o -o parse_pcd_db
```

查看使用說明。
```
$ ./parse_pcd_db --help
Usage: parse_pcd_db [--peidb <PEI_PCD_DB.raw>] [--dxedb <DXE_PCD_DB.raw>] [--vpd <VPD.bin>]
Program to parse PCD Database raw files

--peidb <PEI_PCD_DB.raw>     - provide PEI PCD database
--dxedb <DXE_PCD_DB.raw>     - provide DXE PCD database
--vpd   <VPD.bin>            - provide VPD binary

Example:
parse_pcd_db \
 --peidb "Build/OvmfX64/RELEASE_GCC5/X64/MdeModulePkg/Universal/PCD/Pei/Pcd/OUTPUT/PEIPcdDataBase.raw" \
 --dxedb "Build/OvmfX64/RELEASE_GCC5/X64/MdeModulePkg/Universal/PCD/Dxe/Pcd/OUTPUT/DXEPcdDataBase.raw" \
 --vpd   "Build/OvmfX64/RELEASE_GCC5/FV/8C3D856A-9BE6-468E-850A-24F7A8D38E08.bin"
```

先略過 `--vpd` 選項。執行程式時只傳入 `--peidb` 和 `--dxedb` 引數，建議把輸出透過管線送給 `less` 分頁查看。
```
$ parse_pcd_db \
 --peidb "Build/OvmfX64/RELEASE_GCC5/X64/MdeModulePkg/Universal/PCD/Pei/Pcd/OUTPUT/PEIPcdDataBase.raw" \
 --dxedb "Build/OvmfX64/RELEASE_GCC5/X64/MdeModulePkg/Universal/PCD/Dxe/Pcd/OUTPUT/DXEPcdDataBase.raw" | less
```

以下是輸出範例，對照剛介紹的 PCD 資料表會更容易理解。
閱讀輸出時，請留意以下幾點。
- PEI 和 DXE 資料庫的編號是連續的。
- `0 - unitialized` 表示 PCD 位於 `Length .. (Length + UninitDataBaseSize)` 的範圍內。
- 只有部分 PCD 有 DynamicEx Token/GUID 資訊，這些 PCD 是用 `PcdsDynamicEx` 宣告的。
- 指標型別的 PCD 會列出大小資訊。
```
PEI PCD DB
LocalTokenNumberTable:

1:
Token type = Data
Datum type = UINT8 (Bool)
0 - unitialized

2:
Token type = Data
Datum type = UINT64
0 - unitialized

3:
Token type = Data
Datum type = UINT64
0 - unitialized

4:
Token type = Data
Datum type = UINT64
0 - unitialized

5:
Token type = Data
Datum type = UINT64
0 - unitialized

6:
Token type = Data
Datum type = UINT8 (Bool)
0 - unitialized

7:
Token type = Data
Datum type = UINT32
0 - unitialized

8:
Token type = Data
Datum type = UINT32
0 - unitialized

9:
Token type = Data
Datum type = UINT32
Value:
0x00000040 (=64)

10:
Token type = Data
Datum type = UINT8 (Bool)
0 - unitialized

11:
Token type = Data
Datum type = UINT16
0 - unitialized

12:
Token type = Data
Datum type = UINT64
0 - unitialized

13:
Token type = Data
Datum type = UINT64
0 - unitialized

14:
Token type = Data
Datum type = UINT64
0 - unitialized

15:
Token type = Data
Datum type = UINT64
0 - unitialized

16:
Token type = Data
Datum type = UINT64
0 - unitialized

17:
Token type = Data
Datum type = UINT64
Value:
0x0000000800000000 (=34359738368)

18:
Token type = Data
Datum type = UINT8 (Bool)
0 - unitialized

19:
Token type = Data
Datum type = UINT16
Value:
0x0008 (=8)

20:
Token type = String
Datum type = Pointer
DynamicEx Token = 0x00030005
DynamicEx GUID  = a1aff049-fdeb-442a-b32013ab4cb72bbc [gEfiMdeModulePkgTokenSpaceGuid]
CurrentSize = 1
MaxSize     = 1
Value:
00                                               | .

21:
Token type = Data
Datum type = UINT16
DynamicEx Token = 0x00030004
DynamicEx GUID  = a1aff049-fdeb-442a-b32013ab4cb72bbc [gEfiMdeModulePkgTokenSpaceGuid]
0 - unitialized

22:
Token type = Data
Datum type = UINT64
DynamicEx Token = 0x00030006
DynamicEx GUID  = a1aff049-fdeb-442a-b32013ab4cb72bbc [gEfiMdeModulePkgTokenSpaceGuid]
0 - unitialized
_____

DXE PCD DB
LocalTokenNumberTable:

23:
Token type = Data
Datum type = UINT32
0 - unitialized

24:
Token type = Data
Datum type = UINT32
0 - unitialized

25:
Token type = Data
Datum type = UINT64
0 - unitialized

26:
Token type = Data
Datum type = UINT64
0 - unitialized

27:
Token type = Data
Datum type = UINT64
0 - unitialized

28:
Token type = Data
Datum type = UINT32
Value:
0x00000280 (=640)

29:
Token type = Data
Datum type = UINT32
Value:
0x000001e0 (=480)

30:
Token type = Data
Datum type = UINT8
0 - unitialized

31:
Token type = Data
Datum type = UINT16
Value:
0x0208 (=520)

32:
Token type = Data
Datum type = UINT8 (Bool)
0 - unitialized

33:
Token type = Data
Datum type = UINT32
Value:
0x00000320 (=800)

34:
Token type = Data
Datum type = UINT32
Value:
0x00000258 (=600)

35:
Token type = Data
Datum type = UINT16
0 - unitialized

36:
Token type = Data
Datum type = UINT8
Value:
0x01 (=1)

37:
Token type = Data
Datum type = UINT8
Value:
0x01 (=1)

38:
Token type = Data
Datum type = UINT64
0 - unitialized

39:
Token type = Data
Datum type = UINT8 (Bool)
0 - unitialized

40:
Token type = Data
Datum type = UINT8 (Bool)
0 - unitialized
_____
```

# UEFITool

假設我們想直接查看 UEFI 二進位映像檔裡的 PCD 資料庫內容。

可以使用 [https://github.com/LongSoft/UEFITool](https://github.com/LongSoft/UEFITool)。可以下載原始碼自行編譯，也可以直接到 [https://github.com/LongSoft/UEFITool/releases](https://github.com/LongSoft/UEFITool/releases) 下載已編譯的版本。

啟動後的畫面如下。
![UEFITool](UEFITool.png?raw=true "UEFITool")

從選單選擇 `File->Open image file...`，開啟 UEFI 韌體檔案 `Build/OvmfX64/RELEASE_GCC5/FV/OVMF.fd`。
![UEFITool_1](UEFITool_1.png?raw=true "UEFITool_1")

按一下「>」符號，就能展開或收合各個區段，查看 `OVMF.fd` 的內容。

現在要找出映像檔中的 PEI 和 DXE PCD 資料庫。還記得嗎？每個資料庫都以相同的 Signature GUID 開頭。
```cpp
#define PCD_DATA_BASE_SIGNATURE_GUID \
{ 0x3c7d193c, 0x682c, 0x4c14, { 0xa6, 0x8f, 0x55, 0x2d, 0xea, 0x4f, 0x43, 0x7e } }
```
選擇 `Action->Search...`，在 `GUID` 頁籤輸入這個值。
![UEFITool_2](UEFITool_2.png?raw=true "UEFITool_2")

應該會找到兩個 `Raw` 區段。按一下第一筆結果，就能看到這個區段在映像檔中的位置。它位於 `PcdPeim` Module 下，名稱可在 [https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/PCD/Pei/Pcd.inf](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/PCD/Pei/Pcd.inf) 找到。右側的 `Information` 面板顯示 `Body size: F8h (248)`，這是區段內容的實際大小，與 `hexdump` 看到的一致。

![UEFITool_3](UEFITool_3.png?raw=true "UEFITool_3")

在區段名稱上按滑鼠右鍵，選擇 `Extract body...` 即可儲存區段內容。預設檔名為 `Section_Raw_PcdPeim_PcdPeim_body.raw`。
![UEFITool_4](UEFITool_4.png?raw=true "UEFITool_4")

再看第二筆搜尋結果。這個區段位於 `PcdDxe` Module 內，詳見 [https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/PCD/Dxe/Pcd.inf](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/PCD/Dxe/Pcd.inf)。這裡的 `Body size: E0h (224)` 也和 `hexdump` 的輸出相符。程式建議的檔名為 `Section_Raw_PcdDxe_PcdDxe_body.raw`。
![UEFITool_5](UEFITool_5.png?raw=true "UEFITool_5")

兩個資料庫都取得了，可以用 `parse_pcd_db` 工具解析。將擷取的檔案儲存到家目錄，再執行下列指令。
```
$ ./parse_pcd_db \
 --peidb ~/Section_Raw_PcdPeim_PcdPeim_body.raw \
 --dxedb ~/Section_Raw_PcdDxe_PcdDxe_body.raw
```

輸出應與先前相同。

# 參考連結

- PEI PCD 資料庫說明 [https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/PCD/Pei/Pcd.inf](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/PCD/Pei/Pcd.inf)
- DXE PCD 資料庫說明 [https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/PCD/Dxe/Pcd.inf](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/PCD/Dxe/Pcd.inf)
- 負責產生 PCD 資料庫的 AutoGen Module [GenPcdDb.py](https://github.com/tianocore/edk2/blob/master/BaseTools/Source/Python/AutoGen/GenPcdDb.py)
