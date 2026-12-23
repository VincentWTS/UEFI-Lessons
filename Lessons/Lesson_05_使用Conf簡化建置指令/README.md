# Lesson 05｜利用 `Conf` 目錄裡的檔案簡化建置指令

[回到課程目錄](../../README.md#課程目錄)

之前建置 Package 裡的 Module 時，用的指令大致如下。
```
$ build --platform=UefiLessonsPkg/UefiLessonsPkg.dsc \
        --module=UefiLessonsPkg/HelloWorld/HelloWorld.inf \
        --arch=X64 \
        --buildtarget=RELEASE \
        --tagname=GCC5
```

這串指令有點長，來簡化一下。

先省略 `module` 選項，每次都編譯整個 Package，包含其中所有的 Module。

```
$ build --platform=UefiLessonsPkg/UefiLessonsPkg.dsc \
        --arch=X64 \
        --buildtarget=RELEASE \
        --tagname=GCC5
```

執行下列指令初始化環境時，
```
. edk2setup.sh
```
edk2 目錄下會建立 `Conf` 目錄，並在裡面放入幾個檔案。
同時也會建立 `CONF_PATH` 環境變數，指向剛建立的 `Conf` 目錄。

這次要看的是 `Conf/target.txt`。
這個檔案預設有許多註解（以 `#` 開頭的行），並已填入下列設定值。
```
ACTIVE_PLATFORM       = EmulatorPkg/EmulatorPkg.dsc
TARGET                = DEBUG
TARGET_ARCH           = IA32
TOOL_CHAIN_CONF       = Conf/tools_def.txt
TOOL_CHAIN_TAG        = VS2015x86
BUILD_RULE_CONF = Conf/build_rule.txt
```

把平常建置時使用的指令選項都寫進這個檔案，就能簡化日常操作。
```
ACTIVE_PLATFORM       = UefiLessonsPkg/UefiLessonsPkg.dsc
TARGET                = RELEASE
TARGET_ARCH           = X64
TOOL_CHAIN_CONF       = Conf/tools_def.txt
TOOL_CHAIN_TAG        = GCC5
BUILD_RULE_CONF = Conf/build_rule.txt
```

之後只要一行指令，就能建置整個 Package 和其中所有的 Module。
```
build
```

