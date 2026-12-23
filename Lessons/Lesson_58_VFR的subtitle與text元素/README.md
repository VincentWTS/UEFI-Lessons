# Lesson 58｜認識 VFR 的 `subtitle` 與 `text` 元素

[回到課程目錄](../../README.md#課程目錄)

開始探索表單元素吧。

建立 `HIIStaticForm` 應用程式，內容比照先前的 `HIISimpleForm`。本課只會修改表單內容，建立步驟就不再重複。

先從以下 VFR 開始。
```
#define HIISTATICFORM_FORMSET_GUID  {0x32783cc5, 0xe551, 0x4b61, {0xb7, 0xbd, 0x41, 0xba, 0x71, 0x7f, 0xba, 0x81}}

formset
  guid     = HIISTATICFORM_FORMSET_GUID,
  title    = STRING_TOKEN(HIISTATICFORM_FORMSET_TITLE),
  help     = STRING_TOKEN(HIISTATICFORM_FORMSET_HELP),
  form
    formid = 1,
    title = STRING_TOKEN(HIISTATICFORM_FORMID1_TITLE);
  endform;
endformset;
```
它會產生以下程式碼。
```
formset
>00000000: 0E A7 C5 3C 78 32 51 E5 61 4B B7 BD 41 BA 71 7F BA 81 02 00 03 00 01 71 99 03 93 45 85 04 4B B4 5E 32 EB 83 26 04 0E
>00000027: 5C 06 00 00 00 00
>0000002D: 5C 06 00 00 01 00
  guid = {0x32783cc5, 0xe551, 0x4b61, {0xb7, 0xbd, 0x41, 0xba, 0x71, 0x7f, 0xba, 0x81}},
  title = STRING_TOKEN(0x0002),
  help = STRING_TOKEN(0x0003),
  form
>00000033: 01 86 01 00 04 00
    formid = 1,
    title = STRING_TOKEN(0x0004);
  endform;
>00000039: 29 02
endformset;
>0000003B: 29 02
```
還記得嗎？這會建立一個只有標題的空白表單。

# 副標題

最簡單的表單元素是 subtitle（<https://edk2-docs.gitbook.io/edk-ii-vfr-specification/2_vfr_description_in_bnf/211_vfr_form_definition#2.11.5.1-vfr-subtitle-definition>）。這段文字用來顯示資訊，使用者無法選取。在 EDK II Form Browser 中，副標題以藍色顯示，可互動的元素則以黑色顯示。

可以用以下程式碼加入副標題。
```
subtitle
  text = STRING_TOKEN(SUBTITLE1),
endsubtitle;
```
更常見的是以下簡寫。
```
subtitle text = STRING_TOKEN(SUBTITLE1);
```

把這一行放進表單程式碼即可。
```
...
form
  formid = 1,
  title = STRING_TOKEN(HIISTATICFORM_FORMID1_TITLE);

  subtitle text = STRING_TOKEN(SUBTITLE1);
endform;
...
```

當然，還要在 UNI 檔案中宣告這個字串。
```
#string SUBTITLE1                            #language en-US  "Subtitle1"
```

這段 VFR 會產生以下畫面。

![Subtitle1](Subtitle1.png?raw=true "Subtitle1")

# IFR

```
formset
>00000000: 0E A7 C5 3C 78 32 51 E5 61 4B B7 BD 41 BA 71 7F BA 81 02 00 03 00 01 71 99 03 93 45 85 04 4B B4 5E 32 EB 83 26 04 0E
>00000027: 5C 06 00 00 00 00
>0000002D: 5C 06 00 00 01 00
  guid = {0x32783cc5, 0xe551, 0x4b61, {0xb7, 0xbd, 0x41, 0xba, 0x71, 0x7f, 0xba, 0x81}},
  title = STRING_TOKEN(0x0002),
  help = STRING_TOKEN(0x0003),
  form
>00000033: 01 86 01 00 04 00
    formid = 1,
    title = STRING_TOKEN(0x0004);
    subtitle text = STRING_TOKEN(0x0005);
>00000039: 02 87 05 00 00 00 00
>00000040: 29 02
  endform;
>00000042: 29 02
endformset;
>00000044: 29 02
```

比較修改前後的輸出，可以看到以下差異。
```
    subtitle text = STRING_TOKEN(0x0005);
>00000039: 02 87 05 00 00 00 00
>00000040: 29 02
```

這裡多了兩個 opcode，分別是 `EFI_IFR_SUBTITLE` 和 `EFI_IFR_END`。前面已經看過 `EFI_IFR_END` 的結構，現在來看 `EFI_IFR_SUBTITLE`。
```
EFI_IFR_SUBTITLE

Summary:
Creates a sub-title in the current form.

Prototype:

#define EFI_IFR_SUBTITLE_OP 0x02

typedef struct _EFI_IFR_SUBTITLE {
 EFI_IFR_OP_HEADER Header;
 EFI_IFR_STATEMENT_HEADER Statement;
 UINT8 Flags;
} EFI_IFR_SUBTITLE;

Members:
Header 		The sequence that defines the type of opcode as well as the length of the opcode being defined.
		For this tag, Header.OpCode = EFI_IFR_SUBTITLE_OP.
Flags 		Identifies specific behavior for the sub-title.
```


# 再加一個副標題

用相同的方式再加入一個副標題。
```
...
form
  formid = 1,
  title = STRING_TOKEN(HIISTATICFORM_FORMID1_TITLE);

  subtitle text = STRING_TOKEN(SUBTITLE1);
  subtitle text = STRING_TOKEN(SUBTITLE2);
endform;
...
```

新的副標題會顯示在下一行。所有表單元素都遵循這個原則，預設會換行顯示下一個元素。

![Subtitle2](Subtitle2.png?raw=true "Subtitle2")

# 運用副標題的作用域

如前所見，`EFI_IFR_SUBTITLE` 會開啟作用域，之後由 `EFI_IFR_END` 結束。

在副標題的作用域內定義元素，裡面的所有元素都會縮排。

將以下結構加入表單。
```
subtitle
  text = STRING_TOKEN(SUBTITLE3),

  subtitle text = STRING_TOKEN(SUBTITLE4);
endsubtitle;
```

查看 `Form.lst`，會看到以下內容。
```
    subtitle
>0000004B: 02 87 07 00 00 00 00
      text = STRING_TOKEN(0x0007),
      subtitle text = STRING_TOKEN(0x0008);
>00000052: 02 87 08 00 00 00 00
>00000059: 29 02
    endsubtitle;
>0000005B: 29 02
```
這裡的 opcode 順序是 `EFI_IFR_SUBTITLE`、`EFI_IFR_SUBTITLE`、`EFI_IFR_END`、`EFI_IFR_END`。如果沒有把 `SUBTITLE4` 放進 `SUBTITLE3` 的作用域，輸出順序就會是 `EFI_IFR_SUBTITLE`、`EFI_IFR_END`、`EFI_IFR_SUBTITLE`、`EFI_IFR_END`。


![Subtitle3](Subtitle3.png?raw=true "Subtitle3")

想更清楚看出差異，可以在 `SUBTITLE3` 的作用域內再加一個副標題，並在作用域結束後再加一個。
```
subtitle
  text = STRING_TOKEN(SUBTITLE3),

  subtitle text = STRING_TOKEN(SUBTITLE4);
  subtitle text = STRING_TOKEN(SUBTITLE5);
endsubtitle;

subtitle text = STRING_TOKEN(SUBTITLE6);
```

![Subtitle4](Subtitle4.png?raw=true "Subtitle4")

# 空字串

用副標題就能輕鬆在表單中加入空白行。

在 `SUBTITLE6` 定義之前插入以下程式碼。
```
subtitle text = STRING_TOKEN(STR_NULL);
```
將 `STR_NULL` 定義如下。
```
#string STR_NULL                             #language en-US  ""
```

結果如下。

![Subtitle5](Subtitle5.png?raw=true "Subtitle5")

# Text 元素

接著介紹 `text`（<https://edk2-docs.gitbook.io/edk-ii-vfr-specification/2_vfr_description_in_bnf/211_vfr_form_definition#2.11.5.2-vfr-text-definition>）。在表單最後一個副標題後加入以下程式碼。
```
text
  help = STRING_TOKEN(TEXT1_help),
  text = STRING_TOKEN(TEXT1_text);
```

查看 `Form.lst` 會發現 `text` 沒有開啟作用域，因此只產生一個 IFR opcode，也就是 `EFI_IFR_TEXT`。
```
    text
>00000078: 03 08 0C 00 0D 00 00 00
      help = STRING_TOKEN(0x000D),
      text = STRING_TOKEN(0x000C);
```

```
EFI_IFR_TEXT

Summary:
Creates a static text and image.

Prototype:

#define EFI_IFR_TEXT_OP 0x03

typedef struct _EFI_IFR_TEXT {
 EFI_IFR_OP_HEADER Header;
 EFI_IFR_STATEMENT_HEADER Statement;
 EFI_STRING_ID TextTwo;
} EFI_IFR_TEXT;

Members:
Header 		The sequence that defines the type of opcode as well as the length of the opcode being defined.
		For this tag, Header.OpCode = EFI_IFR_TEXT_OP.
Statement 	Standard statement header.
TextTwo 	The string token reference to the secondary string for this opcode.

Description:
This is a static text/image statement.
```
以下是 `EFI_IFR_STATEMENT_HEADER` 欄位的定義。
```
EFI_IFR_STATEMENT_HEADER

Summary:
Standard statement header.

Prototype:
typedef struct _EFI_IFR_STATEMENT_HEADER {
 EFI_STRING_ID Prompt;
 EFI_STRING_ID Help;
} EFI_IFR_STATEMENT_HEADER;

Members:
Prompt 	The string identifier of the prompt string for this particular statement. The value 0 indicates no prompt string.
Help 	The string identifier of the help string for this particular statement. The value 0 indicates no help string

Description:
This is the standard header for statements, including questions.
```

`text` 元素在畫面上看起來像這樣。

![Text1](Text1.png?raw=true "Text1")

`text` 和 `subtitle` 的主要差異在於使用者可以選取 `text` 元素。

緊接著再加一個 text 元素，差異就更明顯了。

![Text2](Text2.png?raw=true "Text2")

現在可以用方向鍵選取 `Text1 title` 或 `Text2 title`，說明文字也會隨著選取的標題自動切換。

# 再加一個文字欄位

還可以在 text 元素中加入第二個文字欄位。
```
text
  help = STRING_TOKEN(TEXT3_HELP),
  text = STRING_TOKEN(TEXT3_TEXT);
  text = STRING_TOKEN(TEXT3_TEXT_TWO);
```
它的字串 ID 會放在 `EFI_IFR_TEXT.TextTwo` 欄位中。

Form Browser 的顯示結果如下。第二個字串會出現在選單項目通常顯示選項的位置。

![Text3](Text3.png?raw=true "Text3")


