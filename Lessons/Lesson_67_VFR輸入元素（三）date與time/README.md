# Lesson 67｜其他 VFR 輸入元素（三）`date` 與 `time`

[回到課程目錄](../../README.md#課程目錄)

# `date` 元素

`date` 輸入元素用來儲存日期（<https://edk2-docs.gitbook.io/edk-ii-vfr-specification/2_vfr_description_in_bnf/211_vfr_form_definition#2.11.6.9-vfr-date-statement-definition>）。

將以下程式碼加入 `UefiLessonsPkg/HIIFormDataElements/Form.vfr`。
```
date
  varid = FormData.DateValue,
  prompt = STRING_TOKEN(DATE_PROMPT),
  help = STRING_TOKEN(DATE_HELP),
enddate;
```

在 `UefiLessonsPkg/HIIFormDataElements/Strings.uni` 加入字串。
```
#string DATE_PROMPT            #language en-US  "Date prompt"
#string DATE_HELP              #language en-US  "Date help"
```

日期使用專用的 `EFI_HII_DATE` 型別編碼（<https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Uefi/UefiInternalFormRepresentation.h>）。
```
typedef struct {
  UINT16    Year;
  UINT8     Month;
  UINT8     Day;
} EFI_HII_DATE;
```

因此要在 `UefiLessonsPkg/HIIFormDataElements/Data.h` 的結構中加入這個欄位。
```
typedef struct {
  ...
  EFI_HII_DATE DateValue;
} UEFI_VARIABLE_STRUCTURE;
```

結果會顯示以下元素。
 
![Date1](Date1.png?raw=true "Date1")

日期以 `MM/DD/YYYY` 格式顯示。因此可以儲存 `02/20/2022`，但不能儲存 `20/02/2022`。

日期檢查甚至會考慮閏年。可以輸入 `02/29/2020`，但不能輸入 `02/29/2021`。

# `time` 元素

VFR 的 `time` 輸入元素用來儲存時間（<https://edk2-docs.gitbook.io/edk-ii-vfr-specification/2_vfr_description_in_bnf/211_vfr_form_definition#2.11.6.10-vfr-time-statement-definition>）。

將以下程式碼加入 `UefiLessonsPkg/HIIFormDataElements/Form.vfr`。
```
time
  varid = FormData.TimeValue,
  prompt = STRING_TOKEN(TIME_PROMPT),
  help = STRING_TOKEN(TIME_HELP),
endtime;
```

在 `UefiLessonsPkg/HIIFormDataElements/Strings.uni` 加入字串。
```
#string TIME_PROMPT            #language en-US  "Time prompt"
#string TIME_HELP              #language en-US  "Time help"
```

時間使用專用的 `EFI_HII_TIME` 型別編碼（<https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Uefi/UefiInternalFormRepresentation.h>）。
```
typedef struct {
  UINT8    Hour;
  UINT8    Minute;
  UINT8    Second;
} EFI_HII_TIME;
```

因此要在 `UefiLessonsPkg/HIIFormDataElements/Data.h` 的結構中加入這個欄位。
```
typedef struct {
  ...
  EFI_HII_TIME TimeValue;
} UEFI_VARIABLE_STRUCTURE;
```

結果會顯示以下元素。

![Time1](Time1.png?raw=true "Time1")

和 `date` 元素一樣，HII Form Browser 會阻止使用者設定無效的時間。
