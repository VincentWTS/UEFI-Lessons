# Lesson 21｜PCD 的覆寫順序

[回到課程目錄](../../README.md#課程目錄)

這一課要看看如何覆寫 PCD 的值。

# 在 INF 中覆寫

建立 `UINT32` 型別的 PCD，命名為 `PcdInt32Override`，預設值設為 42（`UefiLessonsPkg/UefiLessonsPkg.dec`）。
```
[PcdsFixedAtBuild]
  gUefiLessonsPkgTokenSpaceGuid.PcdInt32Override|42|UINT32|0x3CB8ABB8
```

透過 INF 檔（`UefiLessonsPkg/PCDLesson/PCDLesson.inf`）將這個 PCD 加入應用程式時，使用下列語法覆寫預設值。
```
[FixedPcd]
  gUefiLessonsPkgTokenSpaceGuid.PcdInt32Override|43
```

建置應用程式後查看 `Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/PCDLesson/PCDLesson/DEBUG/AutoGen.h`，就會發現 `PcdInt32Override` 的預設值已被覆寫。
```
...
#define _PCD_VALUE_PcdInt32Override  43U
...
```

也可以在 `UefiLessonsPkg/PCDLesson/PCDLesson.c` 加入一行程式碼，印出結果來驗證。
```
Print(L"PcdInt32Override=%d\n", FixedPcdGet32(PcdInt32Override));
```

重新建置後在 OVMF 下執行，結果如下。
```
FS0:\> PCDLesson.efi
...
PcdInt32Override=43
```

也就是說，各個 App 或 Driver 可以分別覆寫 `*.dec` 宣告的 PCD，使用不同的值。

# 在 DSC 中覆寫

除了在各 Module 內個別覆寫，也能透過 DSC 檔統一覆寫整個 Package 的 PCD。

保留 INF 中的設定，再到 DSC 檔（`UefiLessonsPkg/UefiLessonsPkg.dsc`）加入另一項覆寫設定。這次把預設值改為 44。
```
[PcdsFixedAtBuild]
  gUefiLessonsPkgTokenSpaceGuid.PcdInt32Override|44
```

建置後在 OVMF 下執行，結果如下。
```
FS0:\> PCDLesson.efi
...
PcdInt32Override=44
```

由此可以看出，覆寫設定有優先順序。
```
DEC < INF < DSC
```
- DEC 檔宣告 PCD 並提供預設值。
- 每個 App 或 Driver 的 INF 檔都能各自覆寫這個值。
- 包含這些 App 和 Driver 的 DSC 檔可以統一覆寫它們的設定。

特別留意，這裡說的 DSC 檔是本次建置使用的 DSC 檔，可能與 Module 原屬 Package 的 DSC 檔不同。

為了驗證這一點，改用 `OvmfPkg/OvmfPkgX64.dsc` 建置這個 Module。將應用程式加入 `[Components]` 區段，檔案位於 `OvmfPkg/OvmfPkgX64.dsc`。
```
[Components]
  ...
  UefiLessonsPkg/PCDLesson/PCDLesson.inf
```

現在建置 OVMF 映像檔。
```
build --platform=OvmfPkg/OvmfPkgX64.dsc --arch=X64 --buildtarget=RELEASE --tagname=GCC5
```

這次應用程式映像檔的位置會從原本的 `Build/UefiLessonsPkg/RELEASE_GCC5/X64/PCDLesson.efi` 改到下列路徑。
```
Build/OvmfX64/RELEASE_GCC5/X64/PCDLesson.efi
```

將這個 `.efi` 檔案複製到共用磁碟，在 OVMF 下執行，結果如下。
```
FS0:\> PCDLesson.efi
...
PcdInt32Override=43
```

可以看到，`UefiLessonsPkg/UefiLessonsPkg.dsc` 裡的覆寫設定這次沒有生效。

要讓 DSC 的設定生效，必須修改本次建置使用的 DSC 檔，也就是 `OvmfPkg/OvmfPkgX64.dsc`。
```
[PcdsFixedAtBuild]
  ...
  gUefiLessonsPkgTokenSpaceGuid.PcdInt32Override|45
```

重新建置 OVMF 映像檔，將更新的應用程式複製到共用目錄，確認 DSC 的覆寫設定已生效。
```
FS0:\> PCDLesson.efi
...
PcdInt32Override=45
```

# 在 FDF 中覆寫

把應用程式加入 `[Components]` 區段（位於 `OvmfPkg/OvmfPkgX64.dsc`），表示要一併編譯這個程式。若要把程式放入最終的 OVMF Flash 映像檔，還要修改 `FDF`。這裡先略過細節，直接把 `INF UefiLessonsPkg/PCDLesson/PCDLesson.inf` 加到 `[FV.DXEFV]` 區段的最後。
```
[FV.DXEFV]
...
INF  UefiLessonsPkg/PCDLesson/PCDLesson.inf
#################################################
```

這次的重點是，同一份 FDF 檔也能用 `SET` 語法覆寫 PCD。先將設定放在 `[Defines]` 區段。
```
[Defines]
...
SET gUefiLessonsPkgTokenSpaceGuid.PcdInt32Override = 46
...
```

重新建置並確認覆寫結果。
```
FS0:\> PCDLesson.efi
...
PcdInt32Override=46
```

再加一條 `SET` 敘述，放在 Module 所在的區段（本例為 `[FV.DXEFV]`）。
```
[FV.DXEFV]
...
INF  UefiLessonsPkg/PCDLesson/PCDLesson.inf
SET  gUefiLessonsPkgTokenSpaceGuid.PcdInt32Override = 47
#################################################
```

這項設定的優先順序應高於 `[Defines]` 區段的通用設定。
```
FS0:\> PCDLesson.efi
...
PcdInt32Override=47
```

# 在 DSC 中針對個別 Module 覆寫

優先順序再高一層的做法，是在 DSC 中為個別 Module 指定覆寫值。語法如下。
```
[Components]
  ...
  UefiLessonsPkg/PCDLesson/PCDLesson.inf {
    <PcdsFixedAtBuild>
      gUefiLessonsPkgTokenSpaceGuid.PcdInt32Override|48
  }
```

這項設定的優先順序高於 FDF 的設定。
```
FS0:\> PCDLesson.efi
...
PcdInt32Override=48
```

# 使用命令列引數覆寫

最後也可以在 `build` 指令加上命令列引數來覆寫 PCD，例如下列寫法。
```
build --platform=OvmfPkg/OvmfPkgX64.dsc \
      --arch=X64 \
      --buildtarget=RELEASE \
      --tagname=GCC5 \
      --pcd="gUefiLessonsPkgTokenSpaceGuid.PcdInt32Override=49"
```

從程式印出的結果確認設定是否生效。
```
FS0:\> PCDLesson.efi
...
PcdInt32Override=49
```

# 小結

本課探討了幾項 PCD 覆寫的優先順序規則。

完整說明請參閱 [https://edk2-docs.gitbook.io/edk-ii-dsc-specification/2_dsc_overview/27_pcd_section_processing#2.7.3.8-precedence](https://edk2-docs.gitbook.io/edk-ii-dsc-specification/2_dsc_overview/27_pcd_section_processing#2.7.3.8-precedence)

