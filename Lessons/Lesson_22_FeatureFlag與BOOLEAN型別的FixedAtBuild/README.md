# Lesson 22｜比較 FeatureFlag PCD 與 BOOLEAN 型別的 FixedAtBuild PCD

[回到課程目錄](../../README.md#課程目錄)

接著來看另一種 PCD，稱為 FeatureFlag PCD。它的值就是布林值。

將這個 PCD 加入 DEC 檔 `UefiLessonsPkg/UefiLessonsPkg.dec`。
```
[PcdsFeatureFlag]
  gUefiLessonsPkgTokenSpaceGuid.PcdFeatureFlag|TRUE|BOOLEAN|0x16DD586E
```

再加入 INF 檔 `UefiLessonsPkg/PCDLesson/PCDLesson.inf`。這類 PCD 要放在 INF 的 `[FeaturePcd]` 區段。
```
[FeaturePcd]
  gUefiLessonsPkgTokenSpaceGuid.PcdFeatureFlag
```

在 `*.c` 檔案中可以用 `FeaturePcdGet` 或 `PcdGetBool` 讀取 PCD，兩者的作用幾乎相同，詳見 [https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Library/PcdLib.h](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Library/PcdLib.h)。
```
#define FeaturePcdGet(TokenName)            _PCD_GET_MODE_BOOL_##TokenName
...
#define PcdGetBool(TokenName)               _PCD_GET_MODE_BOOL_##TokenName
```
在 `UefiLessonsPkg/PCDLesson/PCDLesson.c` 裡分別用兩種方式印出旗標值。
```
Print(L"PcdFeatureFlag=%d\n", FeaturePcdGet(PcdFeatureFlag));
Print(L"PcdFeatureFlag=%d\n", PcdGetBool(PcdFeatureFlag));
```
準備好了。建置 Module 後查看 `AutoGen.h`，路徑為 `Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/PCDLesson/PCDLesson/DEBUG/AutoGen.h`。
```
#define _PCD_TOKEN_PcdFeatureFlag  0U
#define _PCD_SIZE_PcdFeatureFlag 1
#define _PCD_GET_MODE_SIZE_PcdFeatureFlag  _PCD_SIZE_PcdFeatureFlag
#define _PCD_VALUE_PcdFeatureFlag  ((BOOLEAN)1U)
extern const  BOOLEAN  _gPcd_FixedAtBuild_PcdFeatureFlag;
#define _PCD_GET_MODE_BOOL_PcdFeatureFlag  _gPcd_FixedAtBuild_PcdFeatureFlag
//#define _PCD_SET_MODE_BOOL_PcdFeatureFlag  ASSERT(FALSE)  // It is not allowed to set value for a FIXED_AT_BUILD PCD
```

針對這個 PCD，兩種呼叫都會展開為下列內容。
```
FeaturePcdGet/PcdGetBool(PcdFeatureFlag) --> _PCD_GET_MODE_BOOL_PcdFeatureFlag --> _gPcd_FixedAtBuild_PcdFeatureFlag
```

其中 `_gPcd_FixedAtBuild_PcdFeatureFlag` 是 `AutoGen.c` 裡定義的常數，路徑為 `Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/PCDLesson/PCDLesson/DEBUG/AutoGen.c`。
```
GLOBAL_REMOVE_IF_UNREFERENCED const BOOLEAN _gPcd_FixedAtBuild_PcdFeatureFlag;  // = ((BOOLEAN)1U);
```

在 OVMF 下執行應用程式，輸出如下。
```
FS0:\> PCDLesson.efi
...
PcdFeatureFlag=1
PcdFeatureFlag=1
```

# 與 `[PcdsFixedAtBuild]` 的 BOOLEAN 型別 PCD 比較

可以看出，FeatureFlag PCD 很像定義在 `PcdsFixedAtBuild` 區段的 BOOLEAN PCD。

比較兩者在 DEC 檔 `UefiLessonsPkg/UefiLessonsPkg.dec` 裡的宣告。
```
[PcdsFixedAtBuild]
  ...
  gUefiLessonsPkgTokenSpaceGuid.PcdBool|TRUE|BOOLEAN|0x69E88A63

[PcdsFeatureFlag]
  gUefiLessonsPkgTokenSpaceGuid.PcdFeatureFlag|TRUE|BOOLEAN|0x16DD586E
```

再比較 INF 檔 `UefiLessonsPkg/PCDLesson/PCDLesson.inf` 裡的寫法。
```
[FixedPcd]
  ...
  gUefiLessonsPkgTokenSpaceGuid.PcdBool

[FeaturePcd]
  gUefiLessonsPkgTokenSpaceGuid.PcdFeatureFlag
```

在 `UefiLessonsPkg/PCDLesson/PCDLesson.c` 中，讀取 FeatureFlag PCD 時要用 `FeaturePcdGet` 取代 `FixedPcdGetBool`。兩種 PCD 也都能用 `PcdGetBool` 讀取。
```
Print(L"PcdFeatureFlag=%d\n", FeaturePcdGet(PcdFeatureFlag));
Print(L"PcdFeatureFlag=%d\n", PcdGetBool(PcdFeatureFlag));
Print(L"PcdBool=%d\n", FixedPcdGetBool(PcdBool));
Print(L"PcdBool=%d\n", PcdGetBool(PcdBool));
```

接著比較 AutoGen 檔案中這兩個 PCD 的程式碼。

`AutoGen.c`:
```
GLOBAL_REMOVE_IF_UNREFERENCED const BOOLEAN _gPcd_FixedAtBuild_PcdBool = _PCD_VALUE_PcdBool;
GLOBAL_REMOVE_IF_UNREFERENCED const BOOLEAN _gPcd_FixedAtBuild_PcdFeatureFlag = _PCD_VALUE_PcdFeatureFlag;
```
`AutoGen.h`:
```
#define _PCD_TOKEN_PcdBool  0U
#define _PCD_SIZE_PcdBool 1
#define _PCD_GET_MODE_SIZE_PcdBool  _PCD_SIZE_PcdBool
#define _PCD_VALUE_PcdBool  1U
extern const  BOOLEAN  _gPcd_FixedAtBuild_PcdBool;
#define _PCD_GET_MODE_BOOL_PcdBool  _gPcd_FixedAtBuild_PcdBool
//#define _PCD_SET_MODE_BOOL_PcdBool  ASSERT(FALSE)  // It is not allowed to set value for a FIXED_AT_BUILD PCD

#define _PCD_TOKEN_PcdFeatureFlag  0U
#define _PCD_SIZE_PcdFeatureFlag 1
#define _PCD_GET_MODE_SIZE_PcdFeatureFlag  _PCD_SIZE_PcdFeatureFlag
#define _PCD_VALUE_PcdFeatureFlag  ((BOOLEAN)1U)
extern const  BOOLEAN  _gPcd_FixedAtBuild_PcdFeatureFlag;
#define _PCD_GET_MODE_BOOL_PcdFeatureFlag  _gPcd_FixedAtBuild_PcdFeatureFlag
//#define _PCD_SET_MODE_BOOL_PcdFeatureFlag  ASSERT(FALSE)  // It is not allowed to set value for a FIXED_AT_BUILD PCD
```

兩者的差異很小。就這個例子來看，`FeaturePcd` 可以視為 BOOLEAN 型別 `FixedAtBuild` PCD 的語法糖。

