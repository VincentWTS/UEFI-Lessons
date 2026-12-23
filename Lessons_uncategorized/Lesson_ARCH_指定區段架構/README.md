# ARCH｜區段名稱中的架構指定方式

[回到課程目錄](../../README.md#課程目錄)

用 C 寫好應用程式後，還要針對目標 CPU 架構編譯。

EDK II 支援多種 CPU 架構。執行 `build --help` 即可查看完整清單。
```
$ build --help
...

Options:

...

  -a TARGETARCH, --arch=TARGETARCH
                        ARCHS is one of list: IA32, X64, ARM, AARCH64, RISCV64
                        or EBC, which overrides target.txt's TARGET_ARCH
                        definition. To specify more archs, please repeat this
                        option.

...
```

各縮寫的意義如下。
```
IA32    - x86 32bit
X64     - x86 64bit
ARM     - ARM 32bit
AARCH64 - ARM 64bit
RISCV64 - RISCV 64bit
EBC     - EFI Byte Code
```

我們使用 `qemu-system-x86_64` 進行虛擬化，因此先前都以 `X64` 為目標架構。

最初幾個範例透過 `build` 的命令列參數指定架構。
```
build ... --arch=X64 ...
```
後來我們建立了 `Conf/target.txt`，執行 `build` 時就能省略所有參數。檔案中的 `TARGET_ARCH` 指定了目標架構。
```
`TARGET_ARCH = X64`
```

現在試著為 32 位元 x86（`IA32`）建置程式。

命令列參數可以覆寫 `Conf/target.txt` 中的預設值。
```
build --arch=IA32
```

現在執行會出現以下錯誤。
```
build.py...
 : error 2000: Invalid parameter
        Invalid ARCH specified. [Valid ARCH: X64]

- Failed -
```

原因是 `IA32` 不在 DSC 檔 `UefiLessonsPkg/UefiLessonsPkg.dsc` 允許的架構清單中。
```
[Defines]
 ...
 SUPPORTED_ARCHITECTURES        = X64
```

將 `SUPPORTED_ARCHITECTURES` 改成以下內容。
```
[Defines]
 ...
 SUPPORTED_ARCHITECTURES        = IA32|X64
```

現在執行 `build --arch=IA32` 應該就能成功。建置結果仍在 `Build/UefiLessonsPkg/RELEASE_GCC5/`，除了原本的 `X64`，還會多出 `IA32` 子目錄。

用 Linux 的 `file` 指令確認兩個版本的差異。
```
$ file Build/UefiLessonsPkg/RELEASE_GCC5/X64/PCDLesson.efi
Build/UefiLessonsPkg/RELEASE_GCC5/X64/PCDLesson.efi: MS-DOS executable PE32+ executable (EFI application) x86-64, for MS Windows
$ file Build/UefiLessonsPkg/RELEASE_GCC5/IA32/PCDLesson.efi
Build/UefiLessonsPkg/RELEASE_GCC5/IA32/PCDLesson.efi: MS-DOS executable PE32 executable (EFI application) Intel 80386, for MS Windows
```

# 在區段名稱中指定架構

在 `UefiLessonsPkg/UefiLessonsPkg.dsc` 中，我們覆寫了 PCD `PcdInt32Override` 的值。
```
[PcdsFixedAtBuild]
  gUefiLessonsPkgTokenSpaceGuid.PcdInt32Override|44
```

這項設定對 `X64` 和 `IA32` 都有效。
```
$ grep _PCD_VALUE_PcdInt32Override Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/PCDLesson/PCDLesson/DEBUG/AutoGen.h
#define _PCD_VALUE_PcdInt32Override  44U
$ grep _PCD_VALUE_PcdInt32Override Build/UefiLessonsPkg/RELEASE_GCC5/IA32/UefiLessonsPkg/PCDLesson/PCDLesson/DEBUG/AutoGen.h
#define _PCD_VALUE_PcdInt32Override  44U
```

也可以只針對特定架構覆寫。例如，將區段名稱改成以下形式。
```
[PcdsFixedAtBuild.IA32]
  gUefiLessonsPkgTokenSpaceGuid.PcdInt32Override|44
```

重新建置兩個版本，確認 PCD 的值。
```
$ build && build --arch=IA32
...
$ grep _PCD_VALUE_PcdInt32Override Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/PCDLesson/PCDLesson/DEBUG/AutoGen.h
#define _PCD_VALUE_PcdInt32Override  43U
$ grep _PCD_VALUE_PcdInt32Override Build/UefiLessonsPkg/RELEASE_GCC5/IA32/UefiLessonsPkg/PCDLesson/PCDLesson/DEBUG/AutoGen.h
#define _PCD_VALUE_PcdInt32Override  44U
```

通用區段和指定架構的區段可以並存。
```
[PcdsFixedAtBuild.IA32]
  gUefiLessonsPkgTokenSpaceGuid.PcdInt32Override|45

[PcdsFixedAtBuild]
  gUefiLessonsPkgTokenSpaceGuid.PcdInt32Override|44
```

此時 `X64` 的 PCD 採用通用區段的值，`IA32` 則採用專屬區段的值。兩個區段的順序不影響結果。
```
$ build && build --arch=IA32
...
$ grep _PCD_VALUE_PcdInt32Override Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/PCDLesson/PCDLesson/DEBUG/AutoGen.h
#define _PCD_VALUE_PcdInt32Override  44U
$ grep _PCD_VALUE_PcdInt32Override Build/UefiLessonsPkg/RELEASE_GCC5/IA32/UefiLessonsPkg/PCDLesson/PCDLesson/DEBUG/AutoGen.h
#define _PCD_VALUE_PcdInt32Override  45U
```

同一個區段也可以列出多個名稱，例如以下寫法。
```
[PcdsFixedAtBuild.IA32, PcdsFixedAtBuild.X64]
  gUefiLessonsPkgTokenSpaceGuid.PcdInt32Override|45
```
這項設定會套用至 `X64` 和 `IA32`。假設日後開放建置 `ARM`，該架構也不受這項設定影響。

# `common`

請注意，這個版本的 EDK II 不會檢查區段名稱中的架構限定詞，填入任意名稱都可以。
```
[PcdsFixedAtBuild.IA32]
  gUefiLessonsPkgTokenSpaceGuid.PcdInt32Override|45

[PcdsFixedAtBuild.blablabla]
  gUefiLessonsPkgTokenSpaceGuid.PcdInt32Override|44
```

這樣一來，`X64` 的 PCD 就不會被覆寫為 44。
```
$ build && build --arch=IA32
...
$ grep _PCD_VALUE_PcdInt32Override Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/PCDLesson/PCDLesson/DEBUG/AutoGen.h
#define _PCD_VALUE_PcdInt32Override  43U
$ grep _PCD_VALUE_PcdInt32Override Build/UefiLessonsPkg/RELEASE_GCC5/IA32/UefiLessonsPkg/PCDLesson/PCDLesson/DEBUG/AutoGen.h
#define _PCD_VALUE_PcdInt32Override  45U
```
因此別把 `IA32` 誤寫成 `X32` 等名稱。即使沒有錯誤訊息，得到的值仍會有誤。

後面會看到，區段名稱可以有多層限定詞（例如 `[PcdsFixedAtBuild.XXX.YYY.ZZZ]`）。若只想指定第二層，第一層仍適用於所有架構，可以填入 `common`。例如以下設定。
```
[PcdsFixedAtBuild.IA32]
  gUefiLessonsPkgTokenSpaceGuid.PcdInt32Override|45

[PcdsFixedAtBuild.common]
  gUefiLessonsPkgTokenSpaceGuid.PcdInt32Override|44
```

結果與使用 `[PcdsFixedAtBuild.IA32]/[PcdsFixedAtBuild]` 相同。
```
$ build && build --arch=IA32
...
$ grep _PCD_VALUE_PcdInt32Override Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/PCDLesson/PCDLesson/DEBUG/AutoGen.h
#define _PCD_VALUE_PcdInt32Override  44U
$ grep _PCD_VALUE_PcdInt32Override Build/UefiLessonsPkg/RELEASE_GCC5/IA32/UefiLessonsPkg/PCDLesson/PCDLesson/DEBUG/AutoGen.h
#define _PCD_VALUE_PcdInt32Override  45U
```

利用 `common` 還能針對其他建置條件覆寫設定，例如 `[PcdsFixedAtBuild.common.XXX]`。

# 其他區段

上例在 DSC 的 `[PcdsFixedAtBuild]` 區段指定架構。其他 EDK II 中繼資料檔（DEC、INF、FDF）的區段也可以這樣做。
```
[PcdsPatchableInModule.X64]
[PcdsDynamic.X64]
[Protocols.X64]
[LibraryClasses.X64]
[Components.X64]
[BuildOptions.X64]
[Guids.X64]
[Sources.X64]
[Includes.X64]
[Defines.X64]
[Depex.X64]
[Pcd.X64]
```

實際語法請查閱對應的 EDK II 規格（DEC、INF、DSC、FDF）。大多數區段都能使用 ARCH 限定詞，而且 ARCH 一律放在第一層。

