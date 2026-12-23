# Lesson 33｜使用 `EfiRom` 工具解析及建立 PCI Option ROM 映像檔

[回到課程目錄](../../README.md#課程目錄)

這一課要用 BaseTools 的 `EfiRom` 工具研究 Option ROM 映像。在 edk2 目錄執行 `. edksetup.sh` 後，搜尋路徑就會包含這個工具。

先查看 `EfiRom` 的使用說明。
```
$ EfiRom -h
Usage: EfiRom -f VendorId -i DeviceId [options] [file name<s>]

Copyright (c) 2007 - 2018, Intel Corporation. All rights reserved.

Options:
  -o FileName, --output FileName
            File will be created to store the output content.
  -e EfiFileName
            EFI PE32 image files.
  -ec EfiFileName
            EFI PE32 image files and will be compressed.
  -b BinFileName
            Legacy binary files.
  -l ClassCode
            Hex ClassCode in the PCI data structure header.
  -r Rev    Hex Revision in the PCI data structure header.
  -n        Not to automatically set the LAST bit in the last file.
  -f VendorId
            Hex PCI Vendor ID for the device OpROM, must be specified
  -i DeviceId
            One or more hex PCI Device IDs for the device OpROM, must be specified
  -p, --pci23
            Default layout meets PCI 3.0 specifications
            specifying this flag will for a PCI 2.3 layout.
  -d, --dump
            Dump the headers of an existing option ROM image.
  -v, --verbose
            Turn on verbose output with informational messages.
  --version Show program's version number and exit.
  -h, --help
            Show this help message and exit.
  -q, --quiet
            Disable all messages except FATAL ERRORS.
  --debug [#,0-9]
            Enable debug messages at level #.
```
`EfiRom` 的完整手冊見 https://github.com/tianocore/edk2/blob/master/BaseTools/UserManuals/EfiRom_Utility_Man_Page.rtf

有興趣也可以查看原始碼 https://github.com/tianocore/edk2/tree/master/BaseTools/Source/C/EfiRom

這個工具提供下列功能。
- 列出 Option ROM 映像的內容。
- 用 EFI Driver、Legacy 二進位映像或兩者的組合建立 Option ROM 映像。

另可參閱 TianoCore 的說明。
- https://edk2-docs.gitbook.io/edk-ii-basetools-user-guides/efirom
- https://edk2-docs.gitbook.io/edk-ii-uefi-driver-writer-s-guide/18_pci_driver_design_guidelines/readme.7/1871_efirom_utility

# iPXE ROM

Preboot eXecution Environment（PXE）是一套從網路取得映像檔並用它開機的標準（<https://en.wikipedia.org/wiki/Preboot_Execution_Environment>）。

要透過特定 PCI 網路卡進行 PXE 開機，BIOS 必須了解該網路卡的部分內部運作。BIOS 很難內建所有 PCI 網路卡的 Driver，因此可由網路卡本身的 Option ROM 韌體提供 PXE 開機所需的程式碼。有些網路卡沒有這種韌體，這時可以利用 iPXE 專案。

iPXE 是開放原始碼的網路開機韌體（<https://ipxe.org/>），提供完整的 PXE 實作與額外功能。支援的 PCI 網路卡見 https://ipxe.org/appnote/hardware_drivers

iPXE 可以編譯成 EFI 應用程式，也能編譯成 EFI 或 Legacy Option ROM。各建置目標的說明見 https://ipxe.org/appnote/buildtargets

先下載 iPXE。
```
git clone git://git.ipxe.org/ipxe.git
cd ipxe/src
```

接著建置幾個映像檔。
```
$ sudo apt-get install liblzma-dev
$ make bin-x86_64-efi/ipxe.efi 			# EFI app with all devices
$ make bin-x86_64-efi/8086100e.efirom		# EFI ROM vendev: 8086:100e
$ make bin/8086100e.rom                         # Legacy ROM vendev: 8086:100e
```

可以直接在 UEFI Shell 執行 `ipxe.efi`。它是個簡單的 UEFI 應用程式，類似這系列課程中寫過的程式。

想研究原始碼，可以查看 https://github.com/ipxe/ipxe/blob/master/src/image/efi_image.c

`8086100e.rom` 是供 `8086:100e` 網路卡使用、內含 Legacy Code Image 的 PCI Option ROM。

`8086100e.efirom` 是供 `8086:100e` 網路卡使用、內含 UEFI Code Image 的 PCI Option ROM。

使用 `hexdump` 查看 Option ROM 映像，就能找到標準的 `AA55` 和 `PCIR` 兩個 Signature。

```
$ hexdump bin/8086100e.rom -C -n 64
00000000  55 aa 86 e9 a2 00 30 00  00 00 00 00 00 00 00 00  |U.....0.........|
00000010  9c 00 00 00 00 00 84 00  1c 00 40 00 50 43 49 52  |..........@.PCIR|
00000020  86 80 0e 10 bf 04 1c 00  03 00 00 02 86 00 01 00  |................|
00000030  00 80 07 00 00 00 00 00  8d b4 00 00 8d b4 00 00  |................|
00000040
$ hexdump bin-x86_64-efi/8086100e.efirom -C -n 64
00000000  55 aa d0 00 f1 0e 00 00  0b 00 64 86 01 00 00 00  |U.........d.....|
00000010  00 00 00 00 00 00 38 00  1c 00 00 00 50 43 49 52  |......8.....PCIR|
00000020  86 80 0e 10 00 00 18 00  00 00 00 02 d0 00 00 00  |................|
00000030  03 80 00 00 87 00 00 00  0d 9e 01 00 00 d2 02 00  |................|
00000040
```

也可以用 `EfiRom` 查看這些映像。
```
$ EfiRom -d bin/8086100e.rom
Image 1 -- Offset 0x0
  ROM header contents
    Signature              0xAA55
    PCIR offset            0x001C
    Signature               PCIR
    Vendor ID               0x8086
    Device ID               0x100E
    Length                  0x001C
    Revision                0x0003
    DeviceListOffset        0x4BF
    Device list contents
      0x100E
    Class Code              0x020000
    Image size              0x10C00
    Code revision:          0x0001
    MaxRuntimeImageLength   0x07
    ConfigUtilityCodeHeaderOffset 0x00
    DMTFCLPEntryPointOffset 0x00
    Indicator               0x80   (last image)
    Code type               0x00
```
如果執行 `EfiRom` 來處理 `bin-x86_64-efi/8086100e.efirom`，會遇到下列錯誤。
```
$ EfiRom -d bin-x86_64-efi/8086100e.efirom
EfiRom: ERROR 1002: No PciRom input file
  No *.rom input file
```
原因是這裡的 `EfiRom` 只接受副檔名為 `.rom` 的 ROM 檔案。改好副檔名後，再執行一次 `EfiRom`。
```
$ cp bin-x86_64-efi/8086100e.efirom bin-x86_64-efi/8086100e.rom
$ EfiRom -d bin-x86_64-efi/8086100e.rom
Image 1 -- Offset 0x0
  ROM header contents
    Signature              0xAA55
    PCIR offset            0x001C
    Signature               PCIR
    Vendor ID               0x8086
    Device ID               0x100E
    Length                  0x0018
    Revision                0x0000
    DeviceListOffset        0x00
    Class Code              0x020000
    Image size              0x1A000
    Code revision:          0x0000
    MaxRuntimeImageLength   0x00
    ConfigUtilityCodeHeaderOffset 0x87
    DMTFCLPEntryPointOffset 0x00
    Indicator               0x80   (last image)
    Code type               0x03   (EFI image)
  EFI ROM header contents
    EFI Signature          0x0EF1
    Compression Type       0x0001 (compressed)
    Machine type           0x8664 (X64)
    Subsystem              0x000B (EFI boot service driver)
    EFI image offset       0x0038 (@0x38)
```

本例使用的 EfiRom 無法直接將現成的 EFI ROM 映像合併到 Option ROM 中。不過它可以用 EFI PE32 映像檔產生最終 Option ROM 內的 EFI ROM 映像。因此還要編譯另一個目標。
```
$ make bin-x86_64-efi/8086100e.efidrv
```
現在就能建立同時包含 Legacy 和 EFI ROM 的 Option ROM 映像。
```
$ EfiRom -f 0x8086 -i 0x100e -b bin/8086100e.rom -ec bin-x86_64-efi/8086100e.efidrv -o bin/8086100e_optionrom.rom
$ EfiRom -d bin/8086100e_optionrom.rom
Image 1 -- Offset 0x0
  ROM header contents
    Signature              0xAA55
    PCIR offset            0x001C
    Signature               PCIR
    Vendor ID               0x8086
    Device ID               0x100E
    Length                  0x001C
    Revision                0x0003
    DeviceListOffset        0x4BF
    Device list contents
      0x100E
    Class Code              0x020000
    Image size              0x10C00
    Code revision:          0x0001
    MaxRuntimeImageLength   0x07
    ConfigUtilityCodeHeaderOffset 0x00
    DMTFCLPEntryPointOffset 0x00
    Indicator               0x00
    Code type               0x00
Image 2 -- Offset 0x10C00
  ROM header contents
    Signature              0xAA55
    PCIR offset            0x001C
    Signature               PCIR
    Vendor ID               0x8086
    Device ID               0x100E
    Length                  0x001C
    Revision                0x0003
    DeviceListOffset        0x00
    Class Code              0x000000
    Image size              0x1A000
    Code revision:          0x0000
    MaxRuntimeImageLength   0x00
    ConfigUtilityCodeHeaderOffset 0x00
    DMTFCLPEntryPointOffset 0x00
    Indicator               0x80   (last image)
    Code type               0x03   (EFI image)
  EFI ROM header contents
    EFI Signature          0x0EF1
    Compression Type       0x0001 (compressed)
    Machine type           0x8664 (X64)
    Subsystem              0x000B (EFI boot service driver)
    EFI image offset       0x0038 (@0x10C38)
```

# VGA ROM

SeaBIOS 是開放原始碼的 Legacy BIOS，實作了一般 x86 專有 BIOS 提供的標準 BIOS 呼叫介面（<https://github.com/coreboot/seabios>）。
SeaVGABIOS 是 SeaBIOS 的子專案，也是開放原始碼的 16 位元 x86 VGA BIOS 實作
（<https://github.com/coreboot/seabios/blob/master/docs/SeaVGABIOS.md>）。換句話說，它能為 PCI 顯示裝置建置 Legacy Option ROM。

SeaBIOS 使用 Kconfig 管理建置設定。VGA BIOS 的主要選項見 <https://github.com/coreboot/seabios/blob/master/vgasrc/Kconfig>。其中一項會產生 Vendor ID 和 Device ID 為 `1234:1111` 的 Option ROM，正好與先前在 QEMU 看到的相同。
```
    config VGA_VID
        depends on VGA_PCI
        hex
        prompt "PCI Vendor ID" if OVERRIDE_PCI_ID
        default 0x1013 if VGA_CIRRUS
        default 0x1002 if VGA_ATI
        default 0x1234 if VGA_BOCHS_STDVGA
        default 0x15ad if VGA_BOCHS_VMWARE
        default 0x1b36 if VGA_BOCHS_QXL
        default 0x1af4 if VGA_BOCHS_VIRTIO
        default 0x100b if VGA_GEODEGX2
        default 0x1022 if VGA_GEODELX
        default 0x1234 if DISPLAY_BOCHS                 <--------------
        default 0x0000
        help
            Vendor ID for the PCI ROM

    config VGA_DID
        depends on VGA_PCI
        hex
        prompt "PCI Vendor ID" if OVERRIDE_PCI_ID
        default 0x00b8 if VGA_CIRRUS
        default 0x5159 if VGA_ATI
        default 0x1111 if VGA_BOCHS_STDVGA
        default 0x0405 if VGA_BOCHS_VMWARE
        default 0x0100 if VGA_BOCHS_QXL
        default 0x1050 if VGA_BOCHS_VIRTIO
        default 0x0030 if VGA_GEODEGX2
        default 0x2081 if VGA_GEODELX
        default 0x1111 if DISPLAY_BOCHS                 <---------------
        default 0x0000
        help
            Device ID for the PCI ROM
```
好奇 `DISPLAY_BOCHS` 是什麼嗎？以下是選項說明。
```
        config DISPLAY_BOCHS
            depends on QEMU
            bool "qemu bochs-display support"
            select VGA_EMULATE_TEXT
            help
                Build support for the qemu bochs-display device, which
                is basically qemu stdvga without the legacy vga
                emulation, supporting only 16+32 bpp VESA video modes
                in a linear framebuffer.  So this uses cbvga text mode
                emulation.

                The bochs-display device is available in qemu
                v3.0+. The vgabios works with the qemu stdvga too (use
                "qemu -device VGA,romfile=/path/to/vgabios.bin")".
```

來建置這個 SeaBIOS VGA 映像。先安裝必要套件、下載 SeaBIOS 原始碼，再進行建置設定。
```
$ sudo apt-get install python
$ git clone https://github.com/coreboot/seabios.git
$ cd seabios
$ make menuconfig
```
在 menuconfig 中選擇下列項目。
```
VGA ROM ---> VGA Hardware Type (qemu bochs-display support)
```
接著執行下列指令。
```
$ make
```

建置完成後，VGA Option ROM 位於 `out/vgabios.bin`。由於 `EfiRom` 預期 ROM 檔案使用 `*.rom` 副檔名，請先建立一份使用該副檔名的副本，再對副本執行 `dump` 指令。
```
$ cp out/vgabios.bin out/vgabios.rom
$ EfiRom -d out/vgabios.rom
Image 1 -- Offset 0x0
  ROM header contents
    Signature              0xAA55
    PCIR offset            0x6E00
    Signature               PCIR
    Vendor ID               0x1234
    Device ID               0x1111
    Length                  0x0018
    Revision                0x0000
    DeviceListOffset        0x00
    Class Code              0x030000
    Image size              0x7000
    Code revision:          0x0001
    MaxRuntimeImageLength   0x00
    ConfigUtilityCodeHeaderOffset 0x9066
    DMTFCLPEntryPointOffset 0x9066
    Indicator               0x80   (last image)
    Code type               0x00
```
這些資訊與先前在 QEMU 系統中執行自製工具看到的類似。可以確認 PCI Vendor ID 和 Device ID 為 `1234:1111`。


# QEMU 如何取得這些 Option ROM

QEMU 用來建立 Option ROM 映像的主要 Makefile 位於 https://github.com/qemu/qemu/blob/master/roms/Makefile

從這份 Makefile 可以看到兩種建置目標的用途。
- `seavgabios-%` 目標用來建立 Legacy SeaVGABIOS Option ROM。
- `efi-rom-%` 目標用來建立同時含有 Legacy 和 UEFI iPXE Code Image 的 Option ROM，甚至還用到 edk2 的 `EfiRom` 工具。

# 在 Option ROM 中放入不同 CPU 架構的 Code Image

上一課提過，PCI 裝置可以針對不同 CPU 架構提供多個 Code Image。

可參考這篇教學 https://www.workofard.com/2020/12/aarch64-option-roms-for-amd-gpus/

這篇教學說明如何把 AMD AARCH64 GOP Driver 作為另一個 Code Image 加到 PCI 顯示卡的 Option ROM，讓顯示卡在 AArch64 系統開機時就能運作。

文中先用 `flashrom` 工具讀出 PCI 卡原本的 Option ROM 韌體，再用 `EfiRom` 將適用於 AArch64 的 AMD EFI 顯示卡 Driver 加入這份 Option ROM 的映像清單。
