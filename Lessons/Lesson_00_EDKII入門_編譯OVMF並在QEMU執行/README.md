# Lesson 00｜EDKII 入門，編譯 OVMF 並在 QEMU 執行

[回到課程目錄](../../README.md#課程目錄)

先在你的 Linux 發行版安裝必要的套件。
編譯 EDKII 需要下列套件。
- build-essential — 包含 `gcc`、`g++` 和 `make` 等基本編譯工具。
- nasm — The Netwide Assembler (NASM) 是 Intel x86 架構的組譯器與反組譯器，可用來撰寫 16 位元、32 位元（IA-32）和 64 位元（x86-64）程式，也是 Linux 上常用的組譯器之一。
- acpica-tools — 提供 `iasl`，也就是 Intel 的 ACPI 編譯器與反編譯器。Advanced Configuration and Power Interface (ACPI) 是一套開放標準，讓作業系統能偵測及設定硬體元件、管理電源並監控狀態。UEFI 韌體會提供 ACPI 設定表給作業系統。詳見 [ACPI 規格書](https://uefi.org/specifications)。
- uuid-dev — Universally Unique ID 函式庫。Universally Unique Identifier (UUID) 是用來識別 UEFI 各種元件的 128 位元識別碼，也稱為 Globally Unique Identifier (GUID)。
- python3 — 建置流程會用到 Python 指令稿，因此需要 Python 3 直譯器。

在 Ubuntu 上執行以下指令安裝這些套件。
```
$ sudo apt-get install -y build-essential nasm acpica-tools uuid-dev python3
```

接著複製 edk2 儲存庫，並更新所有 submodule。
```
$ git clone https://github.com/tianocore/edk2
$ cd edk2
$ git submodule update --init
```

想知道 EDKII 以 submodule 方式載入哪些專案，可以查看 [https://github.com/tianocore/edk2/blob/master/.gitmodules](https://github.com/tianocore/edk2/blob/master/.gitmodules)。
原文撰寫時包含以下 submodule。
```
[submodule "CryptoPkg/Library/OpensslLib/openssl"]
	path = CryptoPkg/Library/OpensslLib/openssl
	url = https://github.com/openssl/openssl                            # TLS/SSL and crypto library
[submodule "SoftFloat"]
	path = ArmPkg/Library/ArmSoftFloatLib/berkeley-softfloat-3
	url = https://github.com/ucb-bar/berkeley-softfloat-3.git           # software implementation of binary floating-point
[submodule "UnitTestFrameworkPkg/Library/CmockaLib/cmocka"]
	path = UnitTestFrameworkPkg/Library/CmockaLib/cmocka
	url = https://github.com/tianocore/edk2-cmocka.git                  # unit testing framework for C with support for mock objects
[submodule "MdeModulePkg/Universal/RegularExpressionDxe/oniguruma"]
	path = MdeModulePkg/Universal/RegularExpressionDxe/oniguruma
	url = https://github.com/kkos/oniguruma                             # regular expression library
[submodule "MdeModulePkg/Library/BrotliCustomDecompressLib/brotli"]
	path = MdeModulePkg/Library/BrotliCustomDecompressLib/brotli
	url = https://github.com/google/brotli                              # Brotli compression format
[submodule "BaseTools/Source/C/BrotliCompress/brotli"]
	path = BaseTools/Source/C/BrotliCompress/brotli
	url = https://github.com/google/brotli                              # Brotli compression format
	ignore = untracked
[submodule "RedfishPkg/Library/JsonLib/jansson"]
	path = RedfishPkg/Library/JsonLib/jansson
	url = https://github.com/akheron/jansson                            # C library for encoding, decoding and manipulating JSON data
```

供你估算磁碟空間，載入所有 submodule 後，edk2 目錄約占 867 MB（原文日期為 12-06-2021）。

接下來要編譯 EDK2 的建置工具。這些工具位於 [BaseTools](https://github.com/tianocore/edk2/tree/master/BaseTools) 目錄，主要分為 Python 指令稿和 C 程式兩類。
- [https://github.com/tianocore/edk2/tree/master/BaseTools/Source/Python](https://github.com/tianocore/edk2/tree/master/BaseTools/Source/Python)
- [https://github.com/tianocore/edk2/tree/master/BaseTools/Source/C](https://github.com/tianocore/edk2/tree/master/BaseTools/Source/C)

其中需要編譯的是 C 程式。請執行以下指令。
```
make -C BaseTools
```
產生的工具和函式庫分別位於以下目錄。
- `BaseTools/Source/C/bin`
- `BaseTools/Source/C/libs`

EDKII 可以在 Windows 和 Linux 上編譯，因此會透過各平台的 Wrapper 呼叫工具。
Linux 使用下列目錄。
- [https://github.com/tianocore/edk2/tree/master/BaseTools/BinPipWrappers/PosixLike](https://github.com/tianocore/edk2/tree/master/BaseTools/BinPipWrappers/PosixLike)
- [https://github.com/tianocore/edk2/tree/master/BaseTools/BinWrappers/PosixLike](https://github.com/tianocore/edk2/tree/master/BaseTools/BinWrappers/PosixLike)

Windows 使用下列目錄。
- [https://github.com/tianocore/edk2/tree/master/BaseTools/BinPipWrappers/WindowsLike](https://github.com/tianocore/edk2/tree/master/BaseTools/BinPipWrappers/WindowsLike)
- [https://github.com/tianocore/edk2/tree/master/BaseTools/BinWrappers/WindowsLike](https://github.com/tianocore/edk2/tree/master/BaseTools/BinWrappers/WindowsLike)

部分建置工具的使用手冊可在 [https://github.com/tianocore/edk2/tree/master/BaseTools/UserManuals](https://github.com/tianocore/edk2/tree/master/BaseTools/UserManuals) 找到。

到這裡，必要的工具都已編譯完成，可以開始建置 EDKII 了。

建置前，先用 source 執行 `edksetup.sh`，將必要變數載入目前的 Shell 環境。
```
$ . edksetup.sh
Using EDK2 in-source Basetools
WORKSPACE: /<...>/edk2
EDK_TOOLS_PATH: /<...>/edk2/BaseTools
CONF_PATH: /<...>/edk2/Conf
Copying $EDK_TOOLS_PATH/Conf/build_rule.template
     to /<...>/edk2/Conf/build_rule.txt
Copying $EDK_TOOLS_PATH/Conf/tools_def.template
     to /<...>/edk2/Conf/tools_def.txt
Copying $EDK_TOOLS_PATH/Conf/target.template
     to /<...>/edk2/Conf/target.txt
```
除了新增 `WORKSPACE`、`EDK_TOOLS_PATH` 和 `CONF_PATH`，這個指令稿還會更新原有的 `PATH` 變數，把 Wrapper 目錄 `BaseTools/BinWrappers/PosixLike` 放在搜尋路徑最前面。這樣一來，直接輸入工具名稱就能執行 EDKII 建置工具。

從輸出可以看出，第一次執行時，指令稿還會初始化建置 edk2 所需的 `Conf` 目錄，從 [https://github.com/tianocore/edk2/tree/master/BaseTools/Conf](https://github.com/tianocore/edk2/tree/master/BaseTools/Conf) 複製幾個檔案過來。

初始化只會執行一次。之後再載入 `edksetup.sh` 時，指令稿只會設定環境變數。
```
$ . edksetup.sh
Loading previous configuration from /<...>/edk2/Conf/BuildEnv.sh
Using EDK2 in-source Basetools
WORKSPACE: /<...>/edk2
EDK_TOOLS_PATH: /<...>/edk2/BaseTools
CONF_PATH: /<...>/edk2/Conf
```
`Conf` 目錄裡有幾個建置設定檔，供 EDKII 使用者依需求修改。因此這些檔案會在初始化時依 `BaseTools/Conf` 的範本產生，Git 會忽略 `Conf` 裡的建置設定，詳見 [https://github.com/tianocore/edk2/blob/master/Conf/.gitignore](https://github.com/tianocore/edk2/blob/master/Conf/.gitignore)。


現在可以使用 `build` 指令建置 EDK2 Package。
我們能直接在 Shell 執行 `build`，是因為搜尋路徑已包含 `BaseTools/BinWrappers/PosixLike`。其中的 `build` 其實是個 [Wrapper](https://github.com/tianocore/edk2/blob/master/BaseTools/BinWrappers/PosixLike/build)，負責呼叫實際執行建置的 [build.py](https://github.com/tianocore/edk2/blob/master/BaseTools/Source/Python/build/build.py)。
試著用說明選項列出所有可用的建置選項。
```
build --help
```

接下來要建置 Open Virtual Machine Firmware (OVMF)。這套以 EDKII 為基礎的韌體能在 QEMU 的 x86-64 虛擬機器上執行，方便我們實驗及除錯，例如測試作業系統開機，或操作內建的 EFI Shell。後面會撰寫各種 EFI 程式，使用 OVMF 就能輕鬆測試。雖然也能透過套件管理工具執行 `sudo apt-get install ovmf` 之類的指令安裝，但自己動手建置更有意思。

請執行以下指令建置 OVMF。
```
build --platform=OvmfPkg/OvmfPkgX64.dsc --arch=X64 --buildtarget=RELEASE --tagname=GCC
```
`GCC` 工具鏈需要第 5 版以上的 `gcc`。舊教學常見的 `GCC5` 標籤已從 EDKII 移除（`edk2-stable202605` 起），請改用 `GCC`。

建置成功後，輸出會放在 `Build/{Platform Name}/{TARGET}_{TOOL_CHAIN_TAG}/FV` 目錄。本例的路徑如下。
```
$ ls -lh Build/OvmfX64/RELEASE_GCC/FV/OVMF*
-rw-r--r-- 1 kostr kostr 4.0M Jun 12 21:03 Build/OvmfX64/RELEASE_GCC/FV/OVMF.fd
-rw-r--r-- 1 kostr kostr 3.5M Jun 12 21:03 Build/OvmfX64/RELEASE_GCC/FV/OVMF_CODE.fd
-rw-r--r-- 1 kostr kostr 528K Jun 12 21:03 Build/OvmfX64/RELEASE_GCC/FV/OVMF_VARS.fd
```

OVMF 是供 QEMU 使用的 UEFI 實作，這裡將韌體分成兩個檔案。
- OVMF_CODE.fd 包含實際的 UEFI 韌體。
- OVMF_VARS.fd 是模擬非揮發性 NVRAM 儲存空間的範本。

所有虛擬機器都能共用 ovmf 套件提供的唯讀 OVMF_CODE.fd，但每台虛擬機器都需要自己專用、可寫入的 OVMF_VARS.fd 副本。

先安裝 QEMU，準備測試剛才建置的檔案。
```
sudo apt-get install qemu-system-x86
```

接著啟動 QEMU，執行剛建置的韌體。
```
$ qemu-system-x86_64 -drive if=pflash,format=raw,readonly=on,file=Build/OvmfX64/RELEASE_GCC/FV/OVMF_CODE.fd \
                     -drive if=pflash,format=raw,file=Build/OvmfX64/RELEASE_GCC/FV/OVMF_VARS.fd \
                     -nographic \
                     -net none
```

從 `edk2-stable202505` 起，OVMF 找不到可開機的裝置時，不會再自動進入 EFI Shell。看到 `Press any key to enter the Boot Manager Menu` 時，請按任意鍵開啟選單，用方向鍵選擇 `EFI Internal Shell`，再按 `Enter`。

順利的話，畫面會出現 UEFI Interactive Shell。
```
ïI Interactive Shell v2.2
EDK II
UEFI v2.70 (EDK II, 0x00010000)
Mapping table
     BLK0: Alias(s):
          PciRoot(0x0)/Pci(0x1,0x1)/Ata(0x0)
Press ESC in 1 seconds to skip startup.nsh or any other key to continue.
Shell>
```

要離開 QEMU，請按 `CTRL+A - X`。

啟動 QEMU 的指令稿可以簡化如下。
```
$ qemu-system-x86_64 -drive if=pflash,format=raw,file=Build/OvmfX64/RELEASE_GCC/FV/OVMF.fd \
                     -nographic \
                     -net none
```

更多 OVMF 資訊請參閱 [OvmfPkg README](https://github.com/tianocore/edk2/blob/master/OvmfPkg/README)。
