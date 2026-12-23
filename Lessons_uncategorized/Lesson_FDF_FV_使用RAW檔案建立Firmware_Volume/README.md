# FDF FV｜認識 Firmware Volume（`FV`）、FFS 與檔案，使用 `RAW` 檔案建立簡單的 FV

[回到課程目錄](../../README.md#課程目錄)

現在來認識 Firmware Volume（`FV`），以及如何在 FDF 檔中描述它。

`Firmware Volume` 是 `Flash Device Image (FD)` 的一種 Region 類型。將 Region 宣告為 FV 時，必須指定名稱 `<FVname>`，並另外定義 `[FV.<FVname>]` 區段。
```
[FD.<FDname>]
...

0xXXXX|0xYYYY
FV = <FVname>


[FV.<FVname>]
...
```

Firmware Volume 是具有特定格式的 Region，格式由 `UEFI Platform Initialization (PI) specification (Volume 3: Shared Architectural Elements)` 定義。

每個 FV 開頭都有專用的標頭 `EFI_FIRMWARE_VOLUME_HEADER`（[https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Pi/PiFirmwareVolume.h](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Pi/PiFirmwareVolume.h)）。
```
EFI_FIRMWARE_VOLUME_HEADER

Summary:
Describes the features and layout of the firmware volume.

Prototype:
typedef struct {
 UINT8 ZeroVector[16];
 EFI_GUID FileSystemGuid;
 UINT64 FvLength;
 UINT32 Signature;
 EFI_FVB_ATTRIBUTES_2 Attributes;
 UINT16 HeaderLength;
 UINT16 Checksum;
 UINT16 ExtHeaderOffset;
 UINT8 Reserved[1];
 UINT8 Revision;
 EFI_FV_BLOCK_MAP BlockMap[];
} EFI_FIRMWARE_VOLUME_HEADER

Parameters:
ZeroVector		The first 16 bytes are reserved to allow for the reset vector of processors whose reset vector is at address 0
FileSystemGuid		Declares the file system with which the firmware volume is formatted
FvLength		Length in bytes of the complete firmware volume, including the header
Signature		Set to {'_','F','V','H'}
Attributes		Declares capabilities and power-on defaults for the firmware volume
HeaderLength		Length in bytes of the complete firmware volume header
Checksum		A 16-bit checksum of the firmware volume header. A valid header sums to zero
ExtHeaderOffset		Offset, relative to the start of the header, of the extended header (EFI_FIRMWARE_VOLUME_EXT_HEADER) or zero if there is no extended header
Reserved		In this version of the specification, this field must always be set to zero
Revision		Set to 2. Future versions of this specification may define new header fields and will increment the Revision field accordingly
FvBlockMap[]		An array of run-length encoded FvBlockMapEntry structures. The array is terminated with an entry of {0,0}

FvBlockMapEntry.NumBlocks 	The number of blocks in the run.
FvBlockMapEntry.BlockLength 	The length of each block in the run

Description:
A firmware volume based on a block device begins with a header that describes the features and layout of the firmware volume. This header includes a description of the capabilities, state, and block map of the device.
```

FV 其餘的資料以檔案形式存放在檔案系統中。這套檔案系統稱為 `firmware file system (FFS)`。FFS 規範如何在 Flash 中存放檔案，採用哪種 FFS 則由標頭中的 GUID 欄位 `EFI_FIRMWARE_VOLUME_HEADER.FileSystemGuid` 指定。

本課採用的 UEFI Platform Initialization（PI）規格定義了兩種檔案系統。
```
#define EFI_FIRMWARE_FILE_SYSTEM2_GUID \
 { 0x8c8ce578, 0x8a3d, 0x4f1c, { 0x99, 0x35, 0x89, 0x61, 0x85, 0xc3, 0x2d, 0xd3 } }

#define EFI_FIRMWARE_FILE_SYSTEM3_GUID \
 { 0x5473c07a, 0x3dcb, 0x4dca, { 0xbd, 0x6f, 0x1e, 0x96, 0x89, 0xe7, 0x34, 0x9a } }
```

主要差異是 `EFI_FIRMWARE_FILE_SYSTEM3` 支援大小為 `>16MB` 的檔案。以下將介紹 `EFI_FIRMWARE_FILE_SYSTEM2`。

檔案系統中的每個檔案都有 `EFI_FFS_FILE_HEADER` 標頭（[https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Pi/PiFirmwareFile.h](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Pi/PiFirmwareFile.h)）。
```
EFI_FFS_FILE_HEADER

Summary:
Each file begins with a header that describes the state and contents of the file. The header is 8-byte aligned with respect to the beginning of the firmware volume

Prototype:
typedef struct {
 EFI_GUID Name;
 EFI_FFS_INTEGRITY_CHECK IntegrityCheck;
 EFI_FV_FILETYPE Type;
 EFI_FFS_FILE_ATTRIBUTES Attributes;
 UINT8 Size[3];
 EFI_FFS_FILE_STATE State;
} EFI_FFS_FILE_HEADER;

Parameters:
Name		This GUID is the file name. It is used to uniquely identify the file. There may be only one instance of a file with the file name GUID of Name
		in any given firmware volume, except if the file type is EFI_FV_FILETYPE_FFS_PAD
IntegrityCheck	Used to verify the integrity of the file
Type		Identifies the type of file
Attributes	Declares various file attribute bits
Size		The length of the file in bytes, including the FFS header
State		Used to track the state of the file throughout the life of the file from creation to deletion
```

檔案內容的格式取決於 `EFI_FFS_FILE_HEADER.Type` 欄位。規格定義了以下檔案類型。

| 名稱 | 值 | 說明 |
| ---- | ----- | ----------- |
| EFI_FV_FILETYPE_RAW | 0x01 | 二進位資料 |
| EFI_FV_FILETYPE_FREEFORM | 0x02 | 由 Section 組成的資料 |
| EFI_FV_FILETYPE_SECURITY_CORE | 0x03 | SEC 階段使用的 Platform 核心程式碼 |
| EFI_FV_FILETYPE_PEI_CORE | 0x04 | PEI Foundation |
| EFI_FV_FILETYPE_DXE_CORE | 0x05 | DXE Foundation |
| EFI_FV_FILETYPE_PEIM | 0x06 | PEI Module（PEIM） |
| EFI_FV_FILETYPE_DRIVER | 0x07 | DXE Driver |
| EFI_FV_FILETYPE_COMBINED_PEIM_DRIVER | 0x08 | 結合 PEIM 與 DXE Driver 的檔案 |
| EFI_FV_FILETYPE_APPLICATION | 0x09 | 應用程式 |
| EFI_FV_FILETYPE_MM | 0x0A | 包含在 MM Traditional Mode 下會載入 MMRAM 的 PE32+ 映像檔 |
| EFI_FV_FILETYPE_FIRMWARE_VOLUME_IMAGE | 0x0B | Firmware Volume 映像檔 |
| EFI_FV_FILETYPE_COMBINED_MM_DXE | 0x0C | 包含由 DXE Dispatcher 派送，且在 MM Traditional Mode 下也會載入 MMRAM 的 PE32+ 映像檔 |
| EFI_FV_FILETYPE_MM_CORE | 0x0D | 支援 MM Traditional Mode 的 MM Foundation |
| EFI_FV_FILETYPE_MM_STANDALONE | 0x0E | 包含在 MM Standalone Mode 下會載入 MMRAM 的 PE32+ 映像檔 |
| EFI_FV_FILETYPE_MM_CORE_STANDALONE | 0x0F | 支援 MM Traditional Mode 與 MM Standalone Mode 的 MM Foundation |
| EFI_FV_FILETYPE_OEM_MIN…EFI_FV_FILETYPE_OEM_MAX | 0xC0-0xDF | OEM 檔案類型 |
| EFI_FV_FILETYPE_DEBUG_MIN…EFI_FV_FILETYPE_DEBUG_MAX | 0xE0-0xEF | 除錯與測試用檔案類型 |
| EFI_FV_FILETYPE_FFS_MIN…EFI_FV_FILETYPE_FFS_MAX | 0xF0-0xFF | Firmware File System 專用的檔案類型 |
| EFI_FV_FILETYPE_FFS_PAD | 0xF0 | FFS 用來填補空間的檔案 |


# 建立簡單的 Firmware Volume

先建立一個只包含單一二進位檔的 Firmware Volume。以下是對應的定義（`UefiLessonsPkg/UefiLessonsPkg.fdf`）。
```
[FD.SimpleImage]
BaseAddress   = 0x0
Size          = 0x1000
ErasePolarity = 1

0x100|0x500
FV = SimpleVolume

[FV.SimpleVolume]
FvAlignment   = 16

FILE RAW = 15c658f6-eb5c-4b8f-b232-d6bd7368a73e {
  $(WORKDIR)/hello.txt
}
```

與 FD 一樣，可以透過預先定義的 Token 設定 FV 的特性。
本例只設定了 `FvAlignment = 16`，緊接在 `[FV.SimpleVolume]` 之後。這是 `Firmware Volume` 唯一必填的 Token。稍後再介紹其他 FV Token。

接著指定 FV 的 FFS 內容。這裡有一個類型為 `RAW` 的 FILE，表示檔案類型欄位 `EFI_FFS_FILE_HEADER.Type` 的值為 `EFI_FV_FILETYPE_RAW`。
規格對此類型的定義如下。
```
EFI_FV_FILETYPE_RAW
The file type EFI_FV_FILETYPE_RAW denotes a file that does not contain sections and is treated as a raw data file
```
GUID `15c658f6-eb5c-4b8f-b232-d6bd7368a73e` 是用 `uuidgen` 產生的。它是檔案在 FFS 中的唯一名稱，會寫入 `EFI_FFS_FILE_HEADER.Name` 欄位。
大括號內指定檔案內容。本例使用 `hello.txt`，由 `echo "hello!" > hello.txt` 產生。

建置並檢查 FD 映像檔。
```
$ hexdump Build/UefiLessonsPkg/RELEASE_GCC5/FV/SIMPLEIMAGE.fd -C
00000000  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
*
00000100  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000110  78 e5 8c 8c 3d 8a 1c 4f  99 35 89 61 85 c3 2d d3  |x...=..O.5.a..-.|
00000120  00 05 00 00 00 00 00 00  5f 46 56 48 00 08 04 00  |........_FVH....|
00000130  48 00 cd e3 00 00 00 02  00 05 00 00 01 00 00 00  |H...............|
00000140  00 00 00 00 00 00 00 00  f6 58 c6 15 5c eb 8f 4b  |.........X..\..K|
00000150  b2 32 d6 bd 73 68 a7 3e  5f aa 01 00 1f 00 00 f8  |.2..sh.>_.......|
00000160  68 65 6c 6c 6f 21 0a ff  ff ff ff ff ff ff ff ff  |hello!..........|
00000170  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
*
00000600
```
除了 FD，EDK II 也會產生各 Firmware Volume 的映像檔。我們用 `Offset|Size = 0x100|0x500` 設定 FV，因此 `SIMPLEIMAGE.fd` 開頭有 0x100 個 0xff 位元組，`SIMPLEVOLUME.Fv` 則直接從 FV 資料開始。
```
$ hexdump Build/UefiLessonsPkg/RELEASE_GCC5/FV/SIMPLEVOLUME.Fv -C
00000000  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000010  78 e5 8c 8c 3d 8a 1c 4f  99 35 89 61 85 c3 2d d3  |x...=..O.5.a..-.|
00000020  00 05 00 00 00 00 00 00  5f 46 56 48 00 08 04 00  |........_FVH....|
00000030  48 00 cd e3 00 00 00 02  00 05 00 00 01 00 00 00  |H...............|
00000040  00 00 00 00 00 00 00 00  f6 58 c6 15 5c eb 8f 4b  |.........X..\..K|
00000050  b2 32 d6 bd 73 68 a7 3e  5f aa 01 00 1f 00 00 f8  |.2..sh.>_.......|
00000060  68 65 6c 6c 6f 21 0a ff  ff ff ff ff ff ff ff ff  |hello!..........|
00000070  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
*
00000500
```

Firmware Volume 以標頭開頭。本例的內容如下。
```cpp
typedef struct {
  UINT8                     ZeroVector[16];			= { 00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00 }
  EFI_GUID                  FileSystemGuid;			= { 0x8c8ce578, 0x8a3d, 0x4f1c, { 0x99, 0x35, 0x89, 0x61, 0x85, 0xc3, 0x2d, 0xd3 } } = EFI_FIRMWARE_FILE_SYSTEM2_GUID
  UINT64                    FvLength;				= 0x0000000000000500
  UINT32                    Signature;				= "_FVH"
  EFI_FVB_ATTRIBUTES_2      Attributes;				= 0x00040800 = (EFI_FVB2_ERASE_POLARITY | EFI_FVB2_ALIGNMENT_16)
  UINT16                    HeaderLength;			= 0x0048
  UINT16                    Checksum;				= 0xe3cd
  UINT16                    ExtHeaderOffset;			= 0x0000
  UINT8                     Reserved[1];			= 0x00
  UINT8                     Revision;				= 0x02
  EFI_FV_BLOCK_MAP_ENTRY    BlockMap[1];			= [{0x00000500, 0x00000001}, {0x00000000, 0x00000000}]
} EFI_FIRMWARE_VOLUME_HEADER;
```

`EFI_FIRMWARE_VOLUME_HEADER` 後面緊接著唯一一個檔案的標頭。
```cpp
typedef struct {
 EFI_GUID Name;							= 15c658f6-eb5c-4b8f-b232-d6bd7368a73e
 EFI_FFS_INTEGRITY_CHECK IntegrityCheck;			= 0x5faa
 EFI_FV_FILETYPE Type;						= 0x01 (=EFI_FV_FILETYPE_RAW)
 EFI_FFS_FILE_ATTRIBUTES Attributes;				= 0x00
 UINT8 Size[3];							= 0x00001f
 EFI_FFS_FILE_STATE State;					= 0xf8
} EFI_FFS_FILE_HEADER;
```

再來就是 `hello.txt` 的檔案內容。
```
$ hexdump hello.txt -C
00000000  68 65 6c 6c 6f 21 0a                              |hello!.|
0000000
```

FV 的剩餘空間都填入 `0xff`。

# VolInfo

可以用 `BaseTools/BinWrappers/PosixLike/VolInfo` 列出 Firmware Volume 的資訊。以下示範如何查看剛建立的 Firmware Volume。
```
$ VolInfo Build/UefiLessonsPkg/RELEASE_GCC5/FV/SIMPLEVOLUME.Fv -x Build/UefiLessonsPkg/RELEASE_GCC5/FV/Guid.xref
VolInfo Version 1.0 Build Developer Build based on Revision: Unknown
ParseGuidBaseNameFile: Build/UefiLessonsPkg/RELEASE_GCC5/FV/Guid.xref
Signature:        _FVH (4856465F)
Attributes:       40800
       EFI_FVB2_ERASE_POLARITY
       EFI_FVB2_ALIGNMENT_16
Header Length:         0x00000048
File System ID:        8c8ce578-8a3d-4f1c-9935-896185c32dd3
Revision:              0x0002
Number of Blocks:      0x00000500
Block Length:          0x00000001
Total Volume Size:     0x00000500
============================================================
File Name:        15C658F6-EB5C-4B8F-B232-D6BD7368A73E  /<...>/edk2/$(WORKDIR)/hello.txt
File Offset:      0x00000048
File Length:      0x0000001F
File Attributes:  0x00
File State:       0xF8
        EFI_FILE_DATA_VALID
File Type:        0x01  EFI_FV_FILETYPE_RAW
There are a total of 1 files in this FV
```

工具列出的資訊與我們自行解析的結果一致。

# 加入另一個檔案

再加入一個檔案。這次改用二進位資料初始化。
```
$ echo -n -e \\xDE\\xAD\\xBE\\xEF > DEADBEEF.txt
$ hexdump DEADBEEF.txt -C
00000000  de ad be ef                                       |....|
00000004
```
將它加入 FFS。
```
[FD.SimpleImage]
BaseAddress   = 0x0
Size          = 0x1000
ErasePolarity = 1

0x100|0x500
FV = SimpleVolume

[FV.SimpleVolume]
FvAlignment   = 16

FILE RAW = 15c658f6-eb5c-4b8f-b232-d6bd7368a73e {
  $(WORKDIR)/hello.txt
}

FILE RAW = dd77425e-d338-43e7-8e94-1a755e0c217d {
  $(WORKDIR)/DEADBEEF.txt
}
```

建置映像檔並查看 Firmware Volume 的內容。
```
$ hexdump /home/aladyshev/tiano/2021/edk2/Build/UefiLessonsPkg/RELEASE_GCC5/FV/SIMPLEVOLUME.Fv -C
00000000  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000010  78 e5 8c 8c 3d 8a 1c 4f  99 35 89 61 85 c3 2d d3  |x...=..O.5.a..-.|
00000020  00 05 00 00 00 00 00 00  5f 46 56 48 00 08 04 00  |........_FVH....|
00000030  48 00 cd e3 00 00 00 02  00 05 00 00 01 00 00 00  |H...............|
00000040  00 00 00 00 00 00 00 00  f6 58 c6 15 5c eb 8f 4b  |.........X..\..K|
00000050  b2 32 d6 bd 73 68 a7 3e  5f aa 01 00 1f 00 00 f8  |.2..sh.>_.......|
00000060  68 65 6c 6c 6f 21 0a ff  5e 42 77 dd 38 d3 e7 43  |hello!..^Bw.8..C|
00000070  8e 94 1a 75 5e 0c 21 7d  01 aa 01 00 1c 00 00 f8  |...u^.!}........|
00000080  de ad be ef ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
00000090  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
*
00000500
```

下圖標示了各段資料的意義。
![FV](FV.png?raw=true)

檔案依序排列在 FFS 中。每個檔案都有自己的 `EFI_FFS_FILE_HEADER`，其中的 Name（GUID）各不相同。這是扁平式檔案系統，檔案逐一排列，因此要依 GUID 找出檔案，就得從頭走訪 FFS。
兩個檔案之間還插入了一個 0xff 位元組，因為規格要求每個檔案的起始位址都要對齊 8 位元組邊界。

用 `VolInfo` 看看它如何解析這個 Firmware Volume。
```
$ VolInfo Build/UefiLessonsPkg/RELEASE_GCC5/FV/SIMPLEVOLUME.Fv -x Build/UefiLessonsPkg/RELEASE_GCC5/FV/Guid.xref
VolInfo Version 1.0 Build Developer Build based on Revision: Unknown
ParseGuidBaseNameFile: Build/UefiLessonsPkg/RELEASE_GCC5/FV/Guid.xref
Signature:        _FVH (4856465F)
Attributes:       40800
       EFI_FVB2_ERASE_POLARITY
       EFI_FVB2_ALIGNMENT_16
Header Length:         0x00000048
File System ID:        8c8ce578-8a3d-4f1c-9935-896185c32dd3
Revision:              0x0002
Number of Blocks:      0x00000500
Block Length:          0x00000001
Total Volume Size:     0x00000500
============================================================
File Name:        15C658F6-EB5C-4B8F-B232-D6BD7368A73E  /home/aladyshev/tiano/2021/edk2/$(WORKDIR)/hello.txt
File Offset:      0x00000048
File Length:      0x0000001F
File Attributes:  0x00
File State:       0xF8
        EFI_FILE_DATA_VALID
File Type:        0x01  EFI_FV_FILETYPE_RAW
============================================================
File Name:        DD77425E-D338-43E7-8E94-1A755E0C217D  /home/aladyshev/tiano/2021/edk2/$(WORKDIR)/DEADBEEF.txt
File Offset:      0x00000068
File Length:      0x0000001C
File Attributes:  0x00
File State:       0xF8
        EFI_FILE_DATA_VALID
File Type:        0x01  EFI_FV_FILETYPE_RAW
There are a total of 2 files in this FV
```
FV 確實包含兩個 `EFI_FV_FILETYPE_RAW` 類型的檔案。


# Firmware Volume 屬性

目前我們只為 `Firmware Volume` 定義了 `FvAlignment`。它和下列屬性共同決定 `EFI_FIRMWARE_VOLUME_HEADER.Attributes` 欄位的旗標。
```
FvAlignment        = <...>
ERASE_POLARITY     = 1|0
MEMORY_MAPPED      = TRUE|FALSE
STICKY_WRITE       = TRUE|FALSE
LOCK_CAP           = TRUE|FALSE
LOCK_STATUS        = TRUE|FALSE
WRITE_DISABLED_CAP = TRUE|FALSE
WRITE_ENABLED_CAP  = TRUE|FALSE
WRITE_STATUS       = TRUE|FALSE
WRITE_LOCK_CAP     = TRUE|FALSE
WRITE_LOCK_STATUS  = TRUE|FALSE
READ_DISABLED_CAP  = TRUE|FALSE
READ_ENABLED_CAP   = TRUE|FALSE
READ_STATUS        = TRUE|FALSE
READ_LOCK_CAP      = TRUE|FALSE
READ_LOCK_STATUS   = TRUE|FALSE
```
這些屬性會決定對應的 `EFI_FVB2_*` 旗標。定義請見 [https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Pi/PiFirmwareVolume.h](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Pi/PiFirmwareVolume.h)。
各旗標的意義請參閱 `UEFI Platform Initialization (PI) specification (Volume 3: Shared Architectural Elements)`。
查看 `VolInfo` 的輸出，可以看到 FV 已設定兩項屬性。
- `EFI_FVB2_ERASE_POLARITY` 預設啟用，表示未初始化的位元都設為 1。
- `EFI_FVB2_ALIGNMENT_16` 由我們設定的 `FvAlignment=16` 決定。

和 FD 一樣，FV 也有屬性可指定 Flash Volume 要對應到 CPU 記憶體空間中的哪個位址。
```
FvBaseAddress = <...>
```
還有定義 Flash 區塊結構的 Token。
```
BlockSize = <...>
NumBlocks = <...>
```

另一個可能會看到的 FV 屬性是 `FvNameGuid`。
```
FvNameGuid           = <GUID>
# Example:
# FvNameGuid         = 763BED0D-DE9F-48F5-81F1-3E90E1B1A015
```
設定這項屬性會在 FV 最前面建立一個類型為 `EFI_FV_FILETYPE_FFS_PAD` 的填補檔，資料中包含 GUID。介紹檔案類型時，我們會再研究這個檔案。

# 參考連結

- [\[FV\] 區段](https://edk2-docs.gitbook.io/edk-ii-fdf-specification/2_fdf_design_discussion/25_-fv-_sections)

- [建立 FV 映像檔](https://edk2-docs.gitbook.io/edk-ii-build-specification/10_post-build_imagegen_stage_-_flash/104_create_the_fv_image_files)

