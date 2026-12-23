# PCD VPD｜PCD 的儲存方式　 `VPD` PCD（`[PcdsDynamicVpd]`／`[PcdsDynamicExVpd]`）

[回到課程目錄](../../README.md#課程目錄)

本課介紹 Dynamic PCD 的最後一種儲存方式 `VPD`。

VPD 是 Vital Product Data 的縮寫。這裡指韌體映像檔內用來存放 VPD PCD 的唯讀檔案。

要將 Dynamic PCD 指定為 VPD PCD，必須在 DSC 的 `[PcdsDynamicVpd]` 或 `[PcdsDynamicExVpd]` 區段中列出它們。格式如下。
```
<TokenGuid>.<TokenName>|<VPD offset>[|<Override value>]
```

例如，為 `PCDLesson` 應用程式使用的 PCD 加入以下覆寫設定，位置在 `OvmfPkg/OvmfPkgX64.dsc`。
```
[PcdsDynamicVpd]
  gUefiLessonsPkgTokenSpaceGuid.PcdDynamicInt32|7|0x44444444

[PcdsDynamicExVpd]
  gUefiLessonsPkgTokenSpaceGuid.PcdDynamicExInt32|16|0x55555555
```

現在直接建置 OVMF 會失敗。
```
$ build --platform=OvmfPkg/OvmfPkgX64.dsc --arch=X64 --buildtarget=RELEASE --tagname=GCC5

...

build.py...
 : error 000E: Fail to find third-party BPDG tool to process VPD PCDs. BPDG Guid tool need to be defined in tools_def.txt and VPD_TOOL_GUID need to be provided in DSC file.
```

原因是尚未指定用來建立唯讀 VPD 檔的工具。EDK II 內建 BPDG 工具，已在 `Conf/tools_def.txt` 中定義。
```
##################
# BPDG tool definitions
##################
*_*_*_VPDTOOL_PATH         = BPDG
*_*_*_VPDTOOL_GUID         = 8C3D856A-9BE6-468E-850A-24F7A8D38E08
```
`VPDTOOL` 是位於 [`BaseTools/Source/Python/BPDG/`](https://github.com/tianocore/edk2/blob/master/BaseTools/Source/Python/BPDG/) 的 Python Module，在 Linux 上透過 [`BaseTools/BinWrappers/PosixLike/BPDG`](https://github.com/tianocore/edk2/blob/master/BaseTools/BinWrappers/PosixLike/BPDG) 包裝指令稿執行。由於包裝指令稿的目錄 `BaseTools/BinWrappers/PosixLike` 會加入環境變數 `PATH`（執行 `. edksetup.sh` 後生效），所以 `VPDTOOL` 的路徑只要填 `BPDG`。可以在自己的建置環境中確認。
```
$ BPDG
Please specify the filename.txt file which contain the VPD pcd info!
BPDG options -o Filename.bin -m Filename.map Filename.txt
Copyright (c) 2010 - 2018, Intel Corporation All Rights Reserved.

  Intel(r) Binary Product Data Generation Tool (Intel(r) BPDG)

Required Flags:
  -o BIN_FILENAME, --vpd-filename=BIN_FILENAME
            Specify the file name for the VPD binary file
  -m FILENAME, --map-filename=FILENAME
            Generate file name for consumption during the build that contains
            the mapping of Pcd name, offset, datum size and value derived
            from the input file and any automatic calculations.
```

要建立 VPD 檔，必須將 `VPD_TOOL_GUID` 加入 DSC 的 `[Defines]` 區段，指定產生 VPD 的工具。這裡使用前面提過的 `BPDG`。請將以下設定加入 `OvmfPkg/OvmfPkgX64.dsc`。
```
[Defines]
  ...
  VPD_TOOL_GUID                  = 8C3D856A-9BE6-468E-850A-24F7A8D38E08
```

這個 GUID 對應到 `VPDTOOL` 的 GUID，定義在 `Conf/tools_def.txt`。

現在應該就能成功建置 OVMF。

用 `parse_pcd_db` 檢查 PCD Database 檔案。
```
$ parse_pcd_db \
  --peidb "Build/OvmfX64/RELEASE_GCC5/X64/MdeModulePkg/Universal/PCD/Pei/Pcd/OUTPUT/PEIPcdDataBase.raw" \
  --dxedb "Build/OvmfX64/RELEASE_GCC5/X64/MdeModulePkg/Universal/PCD/Dxe/Pcd/OUTPUT/DXEPcdDataBase.raw" 

...

38:
Token type = VPD
Datum type = UINT32
VPD offset = 0x00000007 (=7)
Size = 4
Provide VPD file to print actual data

...

42:
Token type = VPD
Datum type = UINT32
DynamicEx Token = 0xaf35f3b2
DynamicEx GUID  = 150cab53-ad47-4385-b5ddbcfc76bacaf0 [gUefiLessonsPkgTokenSpaceGuid]
VPD offset = 0x00000010 (=16)
Size = 4
Provide VPD file to print actual data
```

PCD Database 沒有直接儲存 PCD 的實際值，紀錄中只有各個值在 VPD 檔內的偏移量。

VPD 會在建置目錄中另外產生一個二進位檔。用 `hexdump` 查看就能找到 PCD 的值。
```
$ hexdump -C Build/OvmfX64/RELEASE_GCC5/FV/8C3D856A-9BE6-468E-850A-24F7A8D38E08.bin
00000000  00 00 00 00 00 00 00 44  44 44 44 00 00 00 00 00  |.......DDDD.....|
00000010  55 55 55 55                                       |UUUU|
00000014
```

`parse_pcd_db` 也支援在命令列指定 VPD 檔，以便顯示 PCD 實際值。
```
$ parse_pcd_db \
  --peidb "Build/OvmfX64/RELEASE_GCC5/X64/MdeModulePkg/Universal/PCD/Pei/Pcd/OUTPUT/PEIPcdDataBase.raw" \
  --dxedb "Build/OvmfX64/RELEASE_GCC5/X64/MdeModulePkg/Universal/PCD/Dxe/Pcd/OUTPUT/DXEPcdDataBase.raw" \
  --vpd Build/OvmfX64/RELEASE_GCC5/FV/8C3D856A-9BE6-468E-850A-24F7A8D38E08.bin

...

38:
Token type = VPD
Datum type = UINT32
VPD offset = 0x00000007 (=7)
Value:
0x44444444 (=1145324612)

...

42:
Token type = VPD
Datum type = UINT32
DynamicEx Token = 0xaf35f3b2
DynamicEx GUID  = 150cab53-ad47-4385-b5ddbcfc76bacaf0 [gUefiLessonsPkgTokenSpaceGuid]
VPD offset = 0x00000010 (=16)
Value:
0x55555555 (=1431655765)
```

# PCD Database 如何存取 VPD 資料

來看 PCD Database Driver 如何取得 VPD PCD 資料。以下程式碼摘自 [https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/PCD/Dxe/Service.c](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/PCD/Dxe/Service.c)。
```cpp
VOID *
GetWorker (
  IN UINTN  TokenNumber,
  IN UINTN  GetSize
  )
{
  ...
  switch (LocalTokenNumber & PCD_TYPE_ALL_SET) {
    case PCD_TYPE_VPD:
      ...
      RetPtr = (VOID *)(mVpdBaseAddress + VpdHead->Offset);
      break;

  ...
}
```

`VpdHead->Offset` 是從 PCD Token 取得的偏移量，來源是 PCD Database。另一個變數 `mVpdBaseAddress` 是 VPD 檔在記憶體中的起始位址，設定方式請看 Module 的初始化程式碼 [https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/PCD/Dxe/Pcd.c](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/PCD/Dxe/Pcd.c)。
```cpp
EFI_STATUS
EFIAPI
PcdDxeInit (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  ...

  //
  // Cache VpdBaseAddress in entry point for the following usage.
  //

  //
  // PcdVpdBaseAddress64 is DynamicEx PCD only. So, DxePcdGet64Ex() is used to get its value.
  //
  mVpdBaseAddress = (UINTN)DxePcdGet64Ex (&gEfiMdeModulePkgTokenSpaceGuid, PcdToken (PcdVpdBaseAddress64));
  if (mVpdBaseAddress == 0) {
    //
    // PcdVpdBaseAddress64 is not set, get value from PcdVpdBaseAddress.
    //
    mVpdBaseAddress = (UINTN)PcdGet32 (PcdVpdBaseAddress);
  }

  ...
}
```

VPD 檔在記憶體中的起始位址由 `PcdVpdBaseAddress` 或 `PcdVpdBaseAddress64` 指定。這些 PCD 宣告在 `MdeModulePkg/MdeModulePkg.dec`。
```
[PcdsFixedAtBuild, PcdsPatchableInModule]
  ## VPD type PCD  allows a developer to point to an absolute physical address PcdVpdBaseAddress
  #  to store PCD value.
  # @Prompt VPD base address.
  gEfiMdeModulePkgTokenSpaceGuid.PcdVpdBaseAddress|0x0|UINT32|0x00010010

  ...

[PcdsDynamicEx]
    ## VPD type PCD allows a developer to point to an absolute physical address PcdVpdBaseAddress64
  #  to store PCD value. It will be DynamicExDefault only.
  #  It is used to set VPD region base address. So, it can't be DynamicExVpd PCD. Its value is
  #  required to be accessed in PcdDxe driver entry point. So, its value must be set in PEI phase.
  #  It can't depend on EFI variable service, and can't be DynamicExHii PCD.
  # @Prompt 64bit VPD base address.
  gEfiMdeModulePkgTokenSpaceGuid.PcdVpdBaseAddress64|0x0|UINT64|0x00030006
```

因此，要讓 VPD PCD 正常運作，必須將 VPD 檔嵌入 Flash 映像檔，並將其中一個 PCD 設為該檔案的位址。

# 將 VPD 檔嵌入 Flash 映像檔

來看 `OvmfPkg/OvmfPkgX64.fdf` 如何描述 `OVMF.fd` 映像檔。
```
[FD.OVMF]
BaseAddress   = $(FW_BASE_ADDRESS)
Size          = $(FW_SIZE)
ErasePolarity = 1
BlockSize     = $(BLOCK_SIZE)
NumBlocks     = $(FW_BLOCKS)

!include VarStore.fdf.inc

$(VARS_SIZE)|$(FVMAIN_SIZE)
FV = FVMAIN_COMPACT

$(SECFV_OFFSET)|$(SECFV_SIZE)
FV = SECFV
```

大小和偏移量的巨集定義可在 `OvmfPkg/OvmfPkgDefines.fdf.inc` 中找到。以下列出 `OVMF.fd` 映像檔中的三個 Region 及其大小。
```
VARS           region     (0x000000..0x084000)
FVMAIN_COMPACT region     (0x084000..0x3CC000)
SECFV          region     (0x3CC000..0x400000)
```

從 `FVMAIN_COMPACT` 挪出 4 KB（4096 = 0x1000）的空間，專門用來存放 VPD 檔。
```
VARS           region     (0x000000..0x084000)
VPD            region     (0x084000..0x085000)
FVMAIN_COMPACT region     (0x085000..0x3CC000)
SECFV          region     (0x3CC000..0x400000)
```

對 `OvmfPkg/OvmfPkgDefines.fdf.inc` 做以下修改。
```
!if $(FD_SIZE_IN_KB) == 4096
...
-DEFINE FVMAIN_SIZE       = 0x00348000
+DEFINE FVMAIN_SIZE       = 0x00347000
+DEFINE VPD_SIZE          = 0x1000
...
!endif
```

再將 `OvmfPkg/OvmfPkgX64.fdf` 改成以下內容。
```

[FD.OVMF]
BaseAddress   = $(FW_BASE_ADDRESS)
Size          = $(FW_SIZE)
ErasePolarity = 1
BlockSize     = $(BLOCK_SIZE)
NumBlocks     = $(FW_BLOCKS)

!include VarStore.fdf.inc

$(VARS_SIZE)|$(VPD_SIZE)
gEfiMdeModulePkgTokenSpaceGuid.PcdVpdBaseAddress
FILE = $(OUTPUT_DIRECTORY)/$(TARGET)_$(TOOL_CHAIN_TAG)/FV/8C3D856A-9BE6-468E-850A-24F7A8D38E08.bin

($(VARS_SIZE)+$(VPD_SIZE))|$(FVMAIN_SIZE)
FV = FVMAIN_COMPACT

$(SECFV_OFFSET)|$(SECFV_SIZE)
FV = SECFV
```

先前提過，建置系統會自動為 PCD Database 設定 `gEfiMdeModulePkgTokenSpaceGuid.PcdVpdBaseAddress`。有了這個位址，VPD PCD 應該就能正常運作。

# `PCDLesson`

再次使用 `PCDLesson` 應用程式測試。

其中測試 Dynamic／DynamicEx PCD 的程式碼如下。
```cpp
if (PcdToken(PcdDynamicInt32)) {
  Print(L"PcdDynamicInt32=0x%x\n", PcdGet32(PcdDynamicInt32));
  Status = PcdSet32S(PcdDynamicInt32, 0xBEEFBEEF);
  Print(L"Status=%r\n", Status);
  Print(L"PcdDynamicInt32=0x%x\n", PcdGet32(PcdDynamicInt32));
} else {
  Print(L"PcdDynamicInt32 token is unassigned\n");
}

Print(L"PcdDynamicExInt32=0x%x\n", PcdGetEx32(&gUefiLessonsPkgTokenSpaceGuid, PcdDynamicExInt32));

PcdSetEx32S(&gUefiLessonsPkgTokenSpaceGuid, PcdDynamicExInt32, 0x77777777);
Print(L"Status=%r\n", Status);
Print(L"PcdDynamicExInt32=0x%x\n", PcdGetEx32(&gUefiLessonsPkgTokenSpaceGuid, PcdDynamicExInt32));
```

由於修改了 `OVMF.fd` 的 FDF 定義，請重新建置 OVMF，再用更新後的 `OVMF.fd` 映像檔啟動 QEMU。
```
$ qemu-system-x86_64 \
    -drive if=pflash,format=raw,file=Build/OvmfX64/RELEASE_GCC5/FV/OVMF.fd \
    -drive format=raw,file=fat:rw:~/UEFI_disk \
    -net none \
    -nographic
```

查看 `PCDLesson` 的輸出。
```
FS0:\> PCDLesson.efi
...
PcdDynamicInt32=0x44444444
Status=Invalid Parameter
PcdDynamicInt32=0x44444444
PcdDynamicExInt32=0x55555555
Status=Invalid Parameter
PcdDynamicExInt32=0x55555555
```

程式正確讀出了 VPD 檔中的值。唯讀限制也如預期生效，無法改寫 VPD PCD。

# PCD 宣告的其他寫法

可以用 `*` 取代 `VPD offset`，讓系統自動安排偏移量。本例中的 PCD 會緊接在前一個 PCD 之後。
```
[PcdsDynamicVpd]
  gUefiLessonsPkgTokenSpaceGuid.PcdDynamicInt32|7|0x44444444

[PcdsDynamicExVpd]
  gUefiLessonsPkgTokenSpaceGuid.PcdDynamicExInt32|*|0x55555555
```
重新建置 OVMF，用 `hexdump` 查看 VPD 檔。
```
$ hexdump -C Build/OvmfX64/RELEASE_GCC5/FV/8C3D856A-9BE6-468E-850A-24F7A8D38E08.bin
00000000  00 00 00 00 00 00 00 44  44 44 44 55 55 55 55     |.......DDDDUUUU|
0000000f
```

另一種做法是省略 DSC 中的 PCD 覆寫值。這樣就會沿用 DEC／INF 中的值。例如以下設定。
```
[PcdsDynamicVpd]
  gUefiLessonsPkgTokenSpaceGuid.PcdDynamicInt32|7

[PcdsDynamicExVpd]
  gUefiLessonsPkgTokenSpaceGuid.PcdDynamicExInt32|*|0x55555555
```

再次建置 OVMF，用 `hexdump` 查看 VPD 檔，確認結果。
```
$ hexdump -C Build/OvmfX64/RELEASE_GCC5/FV/8C3D856A-9BE6-468E-850A-24F7A8D38E08.bin
00000000  00 00 00 00 00 00 00 fe  ca fe ca 55 55 55 55     |...........UUUU|
0000000f
```

# `*.txt` 和 `*.map` 檔案

除了 VPD 的 `*.bin` 檔，建置系統還會產生 `*.txt` 和 `*.map` 檔。
```
$ find Build/OvmfX64/RELEASE_GCC5/FV/8C3D856A-9BE6-468E-850A-24F7A8D38E08*
Build/OvmfX64/RELEASE_GCC5/FV/8C3D856A-9BE6-468E-850A-24F7A8D38E08.bin
Build/OvmfX64/RELEASE_GCC5/FV/8C3D856A-9BE6-468E-850A-24F7A8D38E08.map
Build/OvmfX64/RELEASE_GCC5/FV/8C3D856A-9BE6-468E-850A-24F7A8D38E08.txt
```

以下是最後一個範例產生的檔案內容。

`*.txt` 列出各 PCD 的最終值（注意 `0xCAFECAFE` 是 `PcdDynamicInt32` 的值）。
```
$ cat Build/OvmfX64/RELEASE_GCC5/FV/8C3D856A-9BE6-468E-850A-24F7A8D38E08.txt
...
#  This file lists all VPD informations for a platform collected by build.exe.
...
gUefiLessonsPkgTokenSpaceGuid.PcdDynamicExInt32|DEFAULT|*|4|0x55555555
gUefiLessonsPkgTokenSpaceGuid.PcdDynamicInt32|DEFAULT|7|4|0xCAFECAFE
```

`*.map` 還會列出每個 PCD 計算後的偏移量。
```
$ cat Build/OvmfX64/RELEASE_GCC5/FV/8C3D856A-9BE6-468E-850A-24F7A8D38E08.map
...
#  This file lists all VPD informations for a platform fixed/adjusted by BPDG tool.
...
gUefiLessonsPkgTokenSpaceGuid.PcdDynamicInt32 | DEFAULT | 7 | 4 | 0xCAFECAFE
gUefiLessonsPkgTokenSpaceGuid.PcdDynamicExInt32 | DEFAULT | 0xb | 4 | 0x55555555
```

# 參考連結

[EDK II Build System Output File Format](https://edk2-docs.gitbook.io/edk-ii-dsc-specification/appendix_d_vpd_data_files/d1_edk_ii_build_system_output_file_format)

[GUIDed Tools and PCD VPD Data](https://edk2-docs.gitbook.io/edk-ii-build-specification/7_build_environment/73_guided_tools)

