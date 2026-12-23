# Lesson 73｜使用 `default`、`defaultstore` 和 `resetbutton` 關鍵字設定 VFR Question 的預設值

[回到課程目錄](../../README.md#課程目錄)

本課介紹 VFR 資料元素的預設值。

# 設定元素的預設值

試著在 `HIIFormDataElements` 中加入預設值。

![Before](Before.png?raw=true "Before")

使用 `default` 關鍵字即可設定元素的預設值。
```
checkbox
  ...
  default = TRUE,
endcheckbox;

numeric
  ...
  default = 7,
endnumeric;

string
  ...
  default = STRING_TOKEN(STRING_DEFAULT),
endstring;

date
  ...
  default = 2021/05/22,
enddate;

time
  ...
  default = 23:55:33,
endtime;

oneof
  ...
  default = 0x33,
endoneof;

orderedlist
  ...
  default = {0x0c, 0x0b, 0x0a},
endlist;
```

別忘了在 `Strings.uni` 檔案中加入新的字串 Token。
```
#string STRING_DEFAULT         #language en-US  "String default"
```

表單剛載入時，你可能會發現 `orderedlist` 元素的順序已經變成預設順序。這有點奇怪，原作者推測可能是因為初始值 `0x000000` 對這個元素而言不代表有效的順序。

![After1](After1.png?raw=true "After1")

無論如何，可以看到按 `F9` 就能還原預設值。

![After1_1](After1_1.png?raw=true "After1_1")

按下後會出現確認視窗。

![After2](After2.png?raw=true "After2")

按 `Y` 就會更新表單的值。

![After3](After3.png?raw=true "After3")

要讓變更實際生效，還得按 `F10` 提交表單。

# IFR

查看 IFR 程式碼（`Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/HIIFormDataElements/HIIFormDataElements/DEBUG/Form.lst`）。
```
    checkbox
      ...
      default = TRUE,
>0000006A: 5B 06 00 00 00 01
    endcheckbox;

    numeric
      ...
      default = 7,
>00000086: 5B 07 00 00 01 07 00
    endnumeric;

    string
      ...
      default = STRING_TOKEN(0x001A),
>0000009F: 5B 07 00 00 07 1A 00
    endstring;

    date
      ...
      default = 2021/05/22,
>000000B6: 5B 09 00 00 06 E5 07 05 16
    enddate;

    time
      ...
      default = 23:55:33,
>000000CF: 5B 08 00 00 05 17 37 21
    endtime;

    oneof
      ...
      default = 0x33,
>000000FF: 5B 06 00 00 00 33
    endoneof;

    orderedlist
      ...
      default = {0x0c, 0x0b, 0x0a},
>0000012B: 5B 08 00 00 0B 0C 0B 0A
    endlist;
```

會發現所有預設值都透過 `EFI_IFR_DEFAULT` 這個 opcode 表示。
```
EFI_IFR_DEFAULT

Summary:
Provides a default value for the current question

Prototype:
#define EFI_IFR_DEFAULT_OP 0x5b

typedef struct _EFI_IFR_DEFAULT {
 EFI_IFR_OP_HEADER Header;
 UINT16 DefaultId;
 UINT8 Type;
 EFI_IFR_TYPE_VALUE Value;
} EFI_IFR_DEFAULT;

typedef struct _EFI_IFR_DEFAULT_2 {
 EFI_IFR_OP_HEADER Header;
 UINT16 DefaultId;
 UINT8 Type;
} EFI_IFR_DEFAULT_2;

Members:
Header    The sequence that defines the type of opcode as well as the length of the opcode being defined.
          For this tag, Header.OpCode = EFI_IFR_DEFAULT_OP.
DefaultId Identifies the default store for this value. The default store must have previously been created using EFI_IFR_DEFAULTSTORE.
Type      The type of data in the Value field. See EFI_IFR_TYPE_x in EFI_IFR_ONE_OF_OPTION.
Value     The default value. The actual size of this field depends on Type. If Type is EFI_IFR_TYPE_OTHER, then the default value
          is provided by a nested EFI_IFR_VALUE.

Description:
This opcode specifies a default value for the current question. There are two forms. The first (EFI_IFR_DEFAULT) assumes that the default value is a constant, embedded directly in the Value member. The second (EFI_IFR_DEFAULT_2) assumes that the default value is specified using a nested EFI_IFR_VALUE opcode.
```

上面的敘述都使用第一種結構（`EFI_IFR_DEFAULT`），也就是包含 `Value` 欄位的形式。以下複習一下可用的值型別。
```
#define EFI_IFR_TYPE_NUM_SIZE_8    0x00
#define EFI_IFR_TYPE_NUM_SIZE_16   0x01
#define EFI_IFR_TYPE_NUM_SIZE_32   0x02
#define EFI_IFR_TYPE_NUM_SIZE_64   0x03
#define EFI_IFR_TYPE_BOOLEAN       0x04
#define EFI_IFR_TYPE_TIME          0x05
#define EFI_IFR_TYPE_DATE          0x06
#define EFI_IFR_TYPE_STRING        0x07
#define EFI_IFR_TYPE_OTHER         0x08
#define EFI_IFR_TYPE_UNDEFINED     0x09
#define EFI_IFR_TYPE_ACTION        0x0A
#define EFI_IFR_TYPE_BUFFER        0x0B
#define EFI_IFR_TYPE_REF           0x0C
#define EFI_IFR_OPTION_DEFAULT     0x10
#define EFI_IFR_OPTION_DEFAULT_MFG 0x20
```

你可能也注意到，上面的敘述都設定了 `DefaultId = 0`。現在來看看什麼是 Default Store。

# Default Store

首先要知道，一個 UEFI Formset 可以定義多個 Default Store，分別存放不同組的預設值。

查看 `Form.lst` 檔案，會發現 `HIIFormDataElements` 的 Formset 已經自動建立兩個 Default Store（檔案路徑為 `Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/HIIFormDataElements/HIIFormDataElements/DEBUG/Form.lst`）。
```
formset
>00000000: 0E A7 07 C5 1B 53 91 91 A2 4F 94 46 B8 44 E3 5D D1 2A 02 00 03 00 01 71 99 03 93 45 85 04 4B B4 5E 32 EB 83 26 04 0E
>00000027: 5C 06 00 00 00 00
>0000002D: 5C 06 00 00 01 00
```

opcode `0x5c` 對應到 `EFI_IFR_DEFAULTSTORE`。
```
EFI_IFR_DEFAULTSTORE

Summary:
Provides a declaration for the type of default values that a question can be associated with.

Prototype:

#define EFI_IFR_DEFAULTSTORE_OP 0x5c

typedef struct _EFI_IFR_DEFAULTSTORE {
 EFI_IFR_OP_HEADER Header;
 EFI_STRING_ID DefaultName;
 UINT16 DefaultId;
} EFI_IFR_DEFAULTSTORE;

Members:
Header      The sequence that defines the type of opcode as well as the length of the opcode being defined.
            For this tag, Header.OpCode = EFI_IFR_DEFAULTSTORE_OP
DefaultName A string token reference for the human readable string associated with the type of default being declared.
DefaultId   The default identifier, which is unique within the current form set. The default identifier creates a group of defaults.

Description:
Declares a class of default which can then have question default values associated with. An EFI_IFR_DEFAULTSTORE with a specified DefaultId must appear in the IFR before it can be referenced by an EFI_IFR_DEFAULT.
```

上面的程式碼定義了兩個沒有名稱的 Default Store，ID 分別是 `0x0000` 和 `0x0001`。

UEFI 規格將 Default Store ID（`UINT16`）的取值範圍分成四類。
- `0x0000-0x3fff` 保留給 UEFI 規格使用
- `0x4000-0x7fff` 供平台提供者使用
- `0x8000-0xbfff` 供硬體廠商使用
- `0xc000-0xffff` 供韌體廠商使用

第一類中有三組預先定義的預設值。
- `0x0000` 為 Standard Defaults，用於讓系統或裝置正常運作。
- `0x0001` 為 Manufacturing Defaults，用於系統或裝置的製造流程。
- `0x0002` 為 Safe Defaults，用於讓系統以安全或低風險模式開機。

本例的 Formset 有兩個 Default Store，分別是 Standard Defaults 和 Manufacturing Defaults。VFR 編譯器會為每個 Formset 自動建立這兩組預設值。

以上各值的巨集定義都可以在這裡找到 https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Uefi/UefiInternalFormRepresentation.h
```
#define EFI_HII_DEFAULT_CLASS_STANDARD       0x0000
#define EFI_HII_DEFAULT_CLASS_MANUFACTURING  0x0001
#define EFI_HII_DEFAULT_CLASS_SAFE           0x0002
#define EFI_HII_DEFAULT_CLASS_PLATFORM_BEGIN 0x4000
#define EFI_HII_DEFAULT_CLASS_PLATFORM_END   0x7fff
#define EFI_HII_DEFAULT_CLASS_HARDWARE_BEGIN 0x8000
#define EFI_HII_DEFAULT_CLASS_HARDWARE_END   0xbfff
#define EFI_HII_DEFAULT_CLASS_FIRMWARE_BEGIN 0xc000
#define EFI_HII_DEFAULT_CLASS_FIRMWARE_END   0xffff
```

# 在 VFR 中定義 Default Store

要在 VFR 中支援多個 Default Store，通常需要明確定義它們。

VFR 為此提供了專用的 `defaultstore` 元素，詳見 https://edk2-docs.gitbook.io/edk-ii-vfr-specification/2_vfr_description_in_bnf/26_vfr_default_stores_definition

元素語法如下。
```
defaultstore <STORAGE NAME>,
  prompt      = <STRING TOKEN>,
  attribute   = <STORAGE ID>;
```

例如，要明確定義 Standard Defaults 和 Manufacturing Defaults，可以這樣寫。
```
defaultstore StandardDefault,
  prompt      = STRING_TOKEN(STANDARD_DEFAULT_PROMPT),
  attribute   = 0x0000;

defaultstore ManufactureDefault,
  prompt      = STRING_TOKEN(MFG_DEFAULT_PROMPT),
  attribute   = 0x0001;
```

當然，還要在 UNI 檔案中加入新的字串 Token。
```
#string STANDARD_DEFAULT_PROMPT     #language en-US "Standard default"
#string MFG_DEFAULT_PROMPT          #language en-US "Manufacture default"
```

現在就能為不同的 Default Store 分別指定預設值。
```
numeric
  ...
  default = 7, defaultstore = StandardDefault,
  default = 8, defaultstore = ManufactureDefault,
endnumeric;
```

# IFR

查看 IFR 程式碼，就能看出 `defaultstore` 程式碼如何改變 `EFI_IFR_DEFAULTSTORE` 這些 opcode。
```
formset
>00000000: 0E A7 07 C5 1B 53 91 91 A2 4F 94 46 B8 44 E3 5D D1 2A 02 00 03 00 01 71 99 03 93 45 85 04 4B B4 5E 32 EB 83 26 04 0E
>00000027: 5C 06 1B 00 00 00
>0000002D: 5C 06 1E 00 01 00
```
幾乎沒有變化，只有 `DefaultName` 欄位的字串 Token 更新了。

不過，現在可以看出預設值如何引用各個 Default Store。
```
    numeric
       ...
       default = 7, defaultstore = StandardDefault,
 >00000086: 5B 07 00 00 01 07 00                            // reference storage 0x0000
       default = 8, defaultstore = ManufactureDefault,
 >0000008D: 5B 07 01 00 01 08 00                            // reference storage 0x0001
     endnumeric;
```

# resetbutton

之前在 Form Browser 中按 `F9` 就能還原預設值。現在有多個 Default Store，該怎麼選擇？

VFR 提供了 `resetbutton` 元素，可以在表單上建立按鈕。按下按鈕後，就會將 Question 的值還原為對應 Default Store 中的預設值。

為兩個 Default Store 各建立一個按鈕。
```
    resetbutton
      defaultstore = MyStandardDefault,                              // <STORAGE NAME> of the target `defaultstore` element
      prompt   = STRING_TOKEN(STR_STANDARD_DEFAULT_PROMPT),
      help     = STRING_TOKEN(STR_STANDARD_DEFAULT_HELP),
    endresetbutton;

    resetbutton
      defaultstore = MyManufactureDefault,
      prompt   = STRING_TOKEN(STR_MANUFACTURE_DEFAULT_PROMPT),
      help     = STRING_TOKEN(STR_MANUFACTURE_DEFAULT_HELP),
    endresetbutton;
```

別忘了在 UNI 檔案中加入新的字串 Token。
```
#string BTN_STANDARD_DEFAULT_PROMPT #language en-US "Reset to standard default prompt"
#string BTN_STANDARD_DEFAULT_HELP   #language en-US "Reset to standard default help"
#string BTN_MFG_DEFAULT_PROMPT      #language en-US "Reset to manufacture default prompt"
#string BTN_MFG_DEFAULT_HELP        #language en-US "Reset to manufacture default help"
```

加入這段程式碼後，表單如下。

![ResetButton1](ResetButton1.png?raw=true "ResetButton1")

可以驗證第一個按鈕會將 `numeric` 的值設為 7。

![ResetButton2](ResetButton2.png?raw=true "ResetButton2")

第二個按鈕則會將值設為 8。

![ResetButton3](ResetButton3.png?raw=true "ResetButton3")

# IFR

`resetbutton` 在 IFR 中的表示方式如下。
```
    resetbutton
>00000146: 0D 88 1F 00 20 00 01 00
      defaultstore = ManufactureDefault,
      prompt = STRING_TOKEN(0x001F),
      help = STRING_TOKEN(0x0020),
    endresetbutton;
```

這個元素由 `EFI_IFR_RESET_BUTTON` 這個 opcode 定義。
```
EFI_IFR_RESET_BUTTON

Summary:
Create a reset or submit button on the current form.

Prototype:

#define EFI_IFR_RESET_BUTTON_OP 0x0d

typedef struct _EFI_IFR_RESET_BUTTON {
 EFI_IFR_OP_HEADER Header;
 EFI_IFR_STATEMENT_HEADER Statement;
 EFI_DEFAULT_ID DefaultId;
} EFI_IFR_RESET_BUTTON;

typedef UINT16 EFI_DEFAULT_ID;

Members:
Header     The standard header, where Header.OpCode = EFI_IFR_RESET_BUTTON_OP.
Statement  Standard statement header, including the prompt and help text.
DefaultId  Specifies the set of default store to use when restoring the defaults to the questions on this form.

Description:
This opcode creates a user-selectable button that resets the question values for all questions on the current form to the default values specified by DefaultId.
```

# 定義預設值的其他方法

`oneof` 是 HII 選單中很常見的元素。可以直接在選項的 `flags` 欄位中指定 Standard Defaults 和 Manufacturing Defaults，讓程式碼更容易閱讀。
```
oneof
  varid = FormData.OneOfValue,
  prompt = STRING_TOKEN(ONEOF_PROMPT),
  help = STRING_TOKEN(ONEOF_HELP),
  option text = STRING_TOKEN(ONEOF_OPTION1), value = 0x00, flags = 0;
  option text = STRING_TOKEN(ONEOF_OPTION2), value = 0x33, flags = MANUFACTURING;
  option text = STRING_TOKEN(ONEOF_OPTION3), value = 0x55, flags = DEFAULT;
endoneof;
```
本例將 `0x55` 設為標準預設值，將 `0x33` 設為製造預設值。可以用剛才建立的重設按鈕驗證。

可以混用 `flags` 和 `default` 關鍵字來指定預設值。UEFI 規格明確規定了這種情況下的優先順序，不過混用會讓程式碼比較難讀，因此不建議這樣做。

請留意，`flags` 只能指定 Standard Defaults 和 Manufacturing Defaults，無法引用使用其他 ID 的自訂 Default Store。

# 使用運算式設定預設值

預設值也可以用運算式定義，這時要用 `default value = <...>,` 語法。當預設值取決於另一個 Question 的值時，就經常用到這種寫法。例如以下程式碼。

```
oneof
  name = OneOfQuestion,
  varid = FormData.OneOfValue,
  prompt = STRING_TOKEN(ONEOF_PROMPT),
  help = STRING_TOKEN(ONEOF_HELP),
  option text = STRING_TOKEN(ONEOF_OPTION1), value = 0x00, flags = 0;
  option text = STRING_TOKEN(ONEOF_OPTION2), value = 0x33, flags = MANUFACTURING;
  option text = STRING_TOKEN(ONEOF_OPTION3), value = 0x55, flags = DEFAULT;
endoneof;

numeric
  name = NumericQuestion,
  varid = FormData.NumericValue,
  prompt = STRING_TOKEN(NUMERIC_PROMPT),
  help = STRING_TOKEN(NUMERIC_HELP),
  flags = NUMERIC_SIZE_2 | DISPLAY_UINT_HEX,
  minimum = 0,
  maximum = 0xff,
  step = 1,
  default value = questionref(OneOfQuestion),
endnumeric;
```

使用這段程式碼時，還原標準預設值會將 `numeric` 的值設為 `0x55`，還原製造預設值則會將 `numeric` 的值設為 `0x33`。

別忘了，必須先定義要引用的 `name`，才能使用 `questionref(<name>)`。

再次查看 IFR，會發現編碼方式完全不同。
```
    numeric
      ...
      default value = questionref(OneOfQuestion),
>000000AE: 5B 85 00 00 08	// EFI_IFR_DEFAULT_2 (structure form without a `Value` field)
>000000B3: 5A 82                // EFI_IFR_VALUE
>000000B5: 40 04 02 00		// EFI_IFR_QUESTION_REF1
```

可以看到，`Type` 欄位位於 `EFI_IFR_DEFAULT_2` 結構中，本例的值為 `EFI_IFR_TYPE_OTHER`。

如果想核對 IFR，以下是 `EFI_IFR_VALUE` 和 `EFI_IFR_QUESTION_REF1` 兩個 opcode 的定義。
```
EFI_IFR_VALUE

Summary:
Provides a value for the current question or default.

Prototype:

#define EFI_IFR_VALUE_OP 0x5a

typedef struct _EFI_IFR_VALUE {
 EFI_IFR_OP_HEADER Header;
} EFI_IFR_VALUE;

Members:
Header 	The sequence that defines the type of opcode as well as the length of the opcode being defined.
	For this tag, Header.OpCode = EFI_IFR_VALUE_OP

Description:
Creates a value for the current question or default with no storage. The value is the result of the expression nested in the scope.
```

```
EFI_IFR_QUESTION_REF1

Summary:
Push a question’s value on the expression stack

Prototype:

#define EFI_IFR_QUESTION_REF1_OP 0x40

typedef struct _EFI_IFR_QUESTION_REF1 {
 EFI_IFR_OP_HEADER Header;
 EFI_QUESTION_ID QuestionId;
} EFI_IFR_QUESTION_REF1;

Members:
Header 		The byte sequence that defines the type of opcode as well as the length of the opcode being defined.
		Header.OpCode = EFI_IFR_QUESTION_REF1_OP.
QuestionId 	The question’s identifier, which must be unique within the form set.

Description:
Push the value of the question specified by QuestionId on to the expression stack
```

# Default Store 的優先順序

假設用 `resetbutton` 還原 `ID=0x5555` 的 Default Store，但某個元素的 `default` 敘述只為其他 ID（例如 `ID=0x3333` 和 `ID=0x4444`）定義了預設值，結果會如何？

以下程式碼示範這種情況。
```
defaultstore FirstDefault,
  prompt      = STRING_TOKEN(FIRST_DEFAULT_PROMPT),
  attribute   = 0x3333;

defaultstore SecondDefault,
  prompt      = STRING_TOKEN(SECOND_DEFAULT_PROMPT),
  attribute   = 0x4444;

defaultstore ThirdDefault,
  prompt      = STRING_TOKEN(THIRD_DEFAULT_PROMPT),
  attribute   = 0x5555;

numeric
  varid = FormData.NumericValue,
  prompt = STRING_TOKEN(NUMERIC_PROMPT),
  help = STRING_TOKEN(NUMERIC_HELP),
  minimum = 0,
  maximum = 10,
  default = 7, defaultstore = FirstDefault,
  default = 8, defaultstore = SecondDefault,
endnumeric;

resetbutton
  defaultstore = TrirdDefault,
  prompt   = STRING_TOKEN(BTN_THIRD_DEFAULT_PROMPT),
  help     = STRING_TOKEN(BTN_THIRD_DEFAULT_HELP),
endresetbutton;
```

本例的 `numeric` 會採用 ID 最小的 `defaultstore` 所提供的值。這裡是 `FirstDefault`，因此元素的值會設為 `7`。

利用這項規則可以簡化程式碼。例如，如果製造預設值和標準預設值只有少數元素不同，就只需要為這些元素額外撰寫程式碼。
