# Lesson 65｜其他 VFR 輸入元素（一）`numeric`

[回到課程目錄](../../README.md#課程目錄)

上一課用了 VFR 的 `checkbox` 元素。接著來看其他可以讓使用者輸入資料的 VFR 元素。

# 建立在 `efivarstore` 中使用自訂結構的 HII 應用程式

建立含有一個核取方塊的 `HIIFormDataElements` Driver，沿用 `HIIFormCheckbox` Driver 的程式碼。

本課的 UEFI 變數會儲存表單中不同 VFR 元素的資料，因此要把存放核取方塊狀態的 `UINT8` 欄位放進自訂結構。

建立標頭檔 `UefiLessonsPkg/HIIFormDataElements/Data.h`，用 typedef 定義自訂的 UEFI 變數儲存結構。也把變數名稱和 GUID 的定義移到這個標頭檔中。本例的 GUID 沿用 `FORMSET_GUID`。

`UefiLessonsPkg/HIIFormDataElements/Data.h`
```
#ifndef _DATA_H_
#define _DATA_H_

#define FORMSET_GUID  {0x531bc507, 0x9191, 0x4fa2, {0x94, 0x46, 0xb8, 0x44, 0xe3, 0x5d, 0xd1, 0x2a}}

#define UEFI_VARIABLE_STRUCTURE_NAME L"FormData"

#pragma pack(1)
typedef struct {
  UINT8 CheckboxValue;
} UEFI_VARIABLE_STRUCTURE;
#pragma pack()

#endif
```

接著修改 `UefiLessonsPkg/HIIFormDataElements/HIIFormDataElements.c`。
```
...
#include "Data.h"			<--- add include

...

EFI_STRING      UEFIVariableName = UEFI_VARIABLE_STRUCTURE_NAME;   <--- add constant for the UEFI variable name


EFI_STATUS
EFIAPI
HIIFormDataElementsUnload (
  EFI_HANDLE ImageHandle
  )
{
  ...

  UEFI_VARIABLE_STRUCTURE EfiVarstore;		<--- use our custom storage instead of `UINT8`
  BufferSize = sizeof(UEFI_VARIABLE_STRUCTURE); <---

  Status = gRT->GetVariable(
                UEFIVariableName,				<--- use variable with UEFI variable name
                &mHiiVendorDevicePath.VendorDevicePath.Guid,
                NULL,
                &BufferSize,
                &EfiVarstore);
  if (!EFI_ERROR(Status)) {
    Status = gRT->SetVariable(
                  UEFIVariableName,                             <--- use variable with UEFI variable name
                  &mHiiVendorDevicePath.VendorDevicePath.Guid,
                  0,
                  0,
                  NULL);
  ...
}


EFI_STATUS
EFIAPI
HIIFormDataElementsEntryPoint (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  ...

  UEFI_VARIABLE_STRUCTURE EfiVarstore;        	<--- use our custom storage instead of `UINT8`
  BufferSize = sizeof(UEFI_VARIABLE_STRUCTURE); <---

  Status = gRT->GetVariable (
                UEFIVariableName,				<--- use variable with UEFI variable name
                &mHiiVendorDevicePath.VendorDevicePath.Guid,
                NULL,
                &BufferSize,
                &EfiVarstore);
  if (EFI_ERROR(Status)) {
    ZeroMem(&EfiVarstore, sizeof(EfiVarstore));
    Status = gRT->SetVariable(
                  UEFIVariableName,                             <--- use variable with UEFI variable name
                  &mHiiVendorDevicePath.VendorDevicePath.Guid,
                  EFI_VARIABLE_NON_VOLATILE | EFI_VARIABLE_BOOTSERVICE_ACCESS,
                  sizeof(EfiVarstore),
                  &EfiVarstore);
  ...
}
```

`UefiLessonsPkg/HIIFormDataElements/Form.vfr` 也要修改。
```
#include <Uefi/UefiMultiPhase.h>
#include "Data.h"                             <--- add include

formset
  guid     = FORMSET_GUID,
  title    = STRING_TOKEN(FORMSET_TITLE),
  help     = STRING_TOKEN(FORMSET_HELP),

  efivarstore UEFI_VARIABLE_STRUCTURE,                                          <--- use our custom type
    attribute = EFI_VARIABLE_BOOTSERVICE_ACCESS | EFI_VARIABLE_NON_VOLATILE,
    name  = FormData,                                                           <--- new UEFI variable name
    guid  = FORMSET_GUID;

  form
    formid = 1,
    title = STRING_TOKEN(FORMID1_TITLE);

    checkbox
      varid = FormData.CheckboxValue,                                           <--- access as structure element
      prompt = STRING_TOKEN(CHECKBOX_PROMPT),
      help = STRING_TOKEN(CHECKBOX_HELP),
    endcheckbox;
endformset;
```

建置 Driver 並確認一切運作正常。

# Numeric 元素

VFR 的 `numeric` 元素讓使用者可以在 HII 表單中輸入數值。詳見 https://edk2-docs.gitbook.io/edk-ii-vfr-specification/2_vfr_description_in_bnf/211_vfr_form_definition#2.11.6.6.1-vfr-numeric-statement-definition

新元素需要儲存空間，請在 UEFI 變數結構中加入 `UINT8 NumericValue` 欄位。
```
typedef struct {
  UINT8 CheckboxValue;
  UINT8 NumericValue;
} UEFI_VARIABLE_STRUCTURE;
```
也在 `UefiLessonsPkg/HIIFormDataElements/Strings.uni` 加入幾個 HII 表單需要的字串。
```
#string NUMERIC_PROMPT         #language en-US  "Numeric prompt"
#string NUMERIC_HELP           #language en-US  "Numeric help"
```

這個元素最精簡的 VFR 程式碼如下。
```
numeric
  varid = FormData.NumericValue,
  prompt = STRING_TOKEN(NUMERIC_PROMPT),
  help = STRING_TOKEN(NUMERIC_HELP),
  minimum = 5,
  maximum = 20,
endnumeric;
```
`minimum` 和 `maximum` 是 `numeric` 元素的必填欄位。本例將數值範圍限制在 `5..20`。

UEFI 變數的大小已經改變，建議在載入 Driver 前先刪除舊變數。
```
FS0:\> dmpstore -guid 531bc507-9191-4fa2-9446-b844e35dd12a -d
FS0:\> load HIIFormDataElements.efi
```

載入後，表單如下。

![Numeric1](Numeric1.png?raw=true "Numeric1") 

可以看到初始值為 0（因為用了 `ZeroMem(&EfiVarstore, sizeof(EfiVarstore))`），超出允許的範圍（5～20）。這是因為本例的 HII 表單無法控制初始值，上下限只用來限制使用者的輸入。

如果嘗試輸入範圍外的數值（例如 `4`），表單會拒絕接受。

![Numeric2](Numeric2.png?raw=true "Numeric2") 

表單引擎甚至會阻止使用者繼續輸入不合法的數字。例如，第一個數字輸入 `3` 後，就無法再輸入下一個數字，因為無論接哪個數字都會超出允許的範圍。

只要數值在允許範圍內，就能成功輸入並按 `F10` 儲存。

![Numeric3](Numeric3.png?raw=true "Numeric3")

![Numeric4](Numeric4.png?raw=true "Numeric4")

用 `dmpstore` 指令即可確認數值已經寫入。本例的值位於儲存區的第二個位元組（`0x0f = 15`）。
```
Shell> dmpstore -guid 531bc507-9191-4fa2-9446-b844e35dd12a
Variable NV+BS '531BC507-9191-4FA2-9446-B844E35DD12A:FormData' DataSize = 0x02
  00000000: 00 0F                                            *..*
```

# step 欄位

VFR 的 `numeric` 元素可以包含 `step` 欄位。例如下面的寫法。
```
numeric
  varid = FormData.NumericValue,
  prompt = STRING_TOKEN(NUMERIC_PROMPT),
  help = STRING_TOKEN(NUMERIC_HELP),
  minimum = 5,
  maximum = 20,
  step = 2,
endnumeric;
```

加入這個欄位後，表單左下角會出現 `Adjust Value` 提示。
![Numeric5](Numeric5.png?raw=true "Numeric5")

這表示按 `+` 或 `-` 可以增加或減少數值。每按一次 `+` 或 `-`，就會依照 `step` 欄位設定的間距調整數值。表單引擎也會考慮上下限。例如目前的值為 `19`，按 `+` 後會變成 `20`。再按一次 `+` 會回到 `5`，接著按 `+` 就會變成 `7`，依此類推。

# IFR 程式碼

照例來分析 IFR 程式碼（`Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/HIIFormDataElements/HIIFormDataElements/DEBUG/Form.lst`）。
```
    numeric
>0000006C: 07 91 07 00 08 00 02 00 01 00 01 00 00 10 05 14 02
      varid = FormData.NumericValue,
      prompt = STRING_TOKEN(0x0007),
      help = STRING_TOKEN(0x0008),
      minimum = 5,
      maximum = 20,
      step = 2,
    endnumeric;
>0000007D: 29 02
```

要解讀這些資料，先查閱 UEFI 規格。
```
EFI_IFR_NUMERIC

Summary:
Creates a number question.

Prototype:
#define EFI_IFR_NUMERIC_OP 0x07

typedef struct _EFI_IFR_NUMERIC {
 EFI_IFR_OP_HEADER   Header;
 EFI_IFR_QUESTION_HEADER Question;
 UINT8 Flags;

 union {
   struct {
    UINT8 MinValue;
    UINT8 MaxValue;
    UINT8 Step;
   } u8;
   struct {
    UINT16 MinValue;
    UINT16 MaxValue;
    UINT16 Step;
   } u16;
   struct {
    UINT32 MinValue;
    UINT32 MaxValue;
    UINT32 Step;
   } u32;
   struct {
    UINT64 MinValue;
    UINT64 MaxValue;
    UINT64 Step;
   } u64;
 } data;
} EFI_IFR_NUMERIC;

Members:
Header 		The sequence that defines the type of opcode as well as the length of the opcode being defined. Header.OpCode = EFI_IFR_NUMERIC_OP.
Question 	The standard question header.
Flags 		Specifies flags related to the numeric question.
MinValue 	The minimum value to be accepted by the browser for this opcode. The size of the data field may vary from 8 to 64 bits.
MaxValue 	The maximum value to be accepted by the browser for this opcode. The size of the data field may vary from 8 to 64 bits.
Step 		Defines the amount to increment or decrement the value each time a user requests a value change. If the step value is 0, then
		the input mechanism for the numeric value is to be free-form and require the user to type in the actual value. The size of the
		data field may vary from 8 to 64 bits.
```

介紹核取方塊時已經看過 `EFI_IFR_OP_HEADER` 和 `EFI_IFR_QUESTION_HEADER`。扣除這兩部分後，與 `checkbox` 範例不同的新資料只剩下 `10 05 14 02`。

因此本例中各個新欄位的值如下。
```
typedef struct _EFI_IFR_NUMERIC {
 EFI_IFR_OP_HEADER   Header;
 EFI_IFR_QUESTION_HEADER Question;
 UINT8 Flags;                        = 0x10
 struct {
    UINT8 MinValue;                  = 0x05
    UINT8 MaxValue;                  = 0x14
    UINT8 Step;                      = 0x02
 } u8;
} EFI_IFR_NUMERIC;
```

除了 `Flags` 欄位的值為 0x10，其餘都符合預期。這個值代表什麼？

numeric 專用的旗標如下。
```
#define EFI_IFR_NUMERIC_SIZE           0x03
#define EFI_IFR_NUMERIC_SIZE_1         0x00
#define EFI_IFR_NUMERIC_SIZE_2         0x01
#define EFI_IFR_NUMERIC_SIZE_4         0x02
#define EFI_IFR_NUMERIC_SIZE_8         0x03

#define EFI_IFR_DISPLAY                0x30
#define EFI_IFR_DISPLAY_INT_DEC        0x00
#define EFI_IFR_DISPLAY_UINT_DEC       0x10
#define EFI_IFR_DISPLAY_UINT_HEX       0x20
```

本例的 numeric 設定了 `EFI_IFR_DISPLAY_UINT_DEC` 和 `EFI_IFR_NUMERIC_SIZE_1` 旗標，表示以無號十進位數顯示，大小為 1 個位元組。

# numeric 旗標

要變更旗標值，可以在 VFR 中使用以下關鍵字。
```
NUMERIC_SIZE_1
NUMERIC_SIZE_2
NUMERIC_SIZE_4
NUMERIC_SIZE_8
DISPLAY_INT_DEC
DISPLAY_UINT_DEC
DISPLAY_UINT_HEX
```

例如，設定 `flags = DISPLAY_UINT_HEX` 就會以十六進位顯示數值。
```
numeric
  varid = FormData.NumericValue,
  prompt = STRING_TOKEN(NUMERIC_PROMPT),
  help = STRING_TOKEN(NUMERIC_HELP),
  flags = DISPLAY_UINT_HEX,
  minimum = 5,
  maximum = 200,
  step = 2,
endnumeric;
```

![Numeric6](Numeric6.png?raw=true "Numeric6")


要允許輸入負整數，請加入 `DISPLAY_INT_DEC` 旗標。
```
numeric
  varid = FormData.NumericValue,
  prompt = STRING_TOKEN(NUMERIC_PROMPT),
  help = STRING_TOKEN(NUMERIC_HELP),
  flags = DISPLAY_INT_DEC,
  minimum = -5,
  maximum = 20,
  step = 2,
endnumeric;
```

![Numeric7](Numeric7.png?raw=true "Numeric7")


至於大小旗標，預設會依照儲存變數的大小自動設定。

例如，將數值欄位的型別改為 `UINT32`。
```
typedef struct {
  UINT8 CheckboxValue;
  UINT32 NumericValue;
} UEFI_VARIABLE_STRUCTURE;
```

以下這段 VFR 程式碼
```
numeric
  varid = FormData.NumericValue,
  prompt = STRING_TOKEN(NUMERIC_PROMPT),
  help = STRING_TOKEN(NUMERIC_HELP),
  minimum = 0x11223344,
  maximum = 0xAABBCCDD,
  step = 2,
endnumeric;
```

會產生下列 IFR。
```
    numeric
>0000006C: 07 9A 07 00 08 00 02 00 01 00 01 00 00 12 44 33 22 11 DD CC BB AA 02 00 00 00
      varid = FormData.NumericValue,
      prompt = STRING_TOKEN(0x0007),
      help = STRING_TOKEN(0x0008),
      minimum = 0x11223344,
      maximum = 0xaabbccdd,
      step = 2,
    endnumeric;
>00000086: 29 02
```

解析後的結果如下。
```
flags   = 0x12       = EFI_IFR_DISPLAY_UINT_DEC | EFI_IFR_NUMERIC_SIZE_4
minimum = 0x11223344
maximum = 0xaabbccdd
step    = 0x00000002
```

大小旗標已經從 `EFI_IFR_NUMERIC_SIZE_1` 變成 `EFI_IFR_NUMERIC_SIZE_4`。

建置系統會在建置時檢查儲存空間大小。例如，把型別改回 `UINT8`，卻保留 `UINT32` 範圍的 min、max 和 step 值，建置就會失敗。
```
ERROR 12288: Overflow: Value 0x11223344 is too large to store in a UINT8
```

也不能指定與儲存空間大小不符的旗標，否則會看到以下錯誤。
```
ERROR 12288: Numeric Flag is not same to Numeric VarData type
```

使用 `efivarstore` 時可以省略大小旗標。這個旗標主要用於其他類型的儲存區。如果想在 VFR 中明確標示儲存空間大小，也可以寫出來。

別忘了，每次修改本例 UEFI 變數的大小後，都要在載入新版 Driver 前刪除舊變數。
```
FS0:\> dmpstore -guid 531bc507-9191-4fa2-9446-b844e35dd12a -d
```

可以用 `|` 運算子組合多個旗標。
```
flags = NUMERIC_SIZE_8 | DISPLAY_UINT_HEX,
```
