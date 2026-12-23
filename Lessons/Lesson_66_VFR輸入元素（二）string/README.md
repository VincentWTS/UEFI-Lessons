# Lesson 66｜其他 VFR 輸入元素（二）`string`

[回到課程目錄](../../README.md#課程目錄)

來看另一個可輸入資料的 VFR 元素 `string`（<https://edk2-docs.gitbook.io/edk-ii-vfr-specification/2_vfr_description_in_bnf/211_vfr_form_definition#2.11.6.7.1-vfr-string-statement-definition>）。

這個元素用來儲存 `CHAR16` 字串。

以下是要加入 VFR 的最精簡程式碼。`minsize` 和 `maxsize` 是 `string` 元素的必填欄位。
```
string
  varid = FormData.StringValue,
  prompt = STRING_TOKEN(STRING_PROMPT),
  help = STRING_TOKEN(STRING_HELP),
  minsize = 5,
  maxsize = 10,
endstring;
```

也要在 `UefiLessonsPkg/HIIFormDataElements/Strings.uni` 加入新的 Token。
```
#string STRING_PROMPT          #language en-US  "String prompt"
#string STRING_HELP            #language en-US  "String help"
```

至於 `UEFI_VARIABLE_STRUCTURE`，需要加入一個元素型別為 `UINT16` 的陣列，元素數量至少要達到 `maxsize` 的值。
```
typedef struct {
  UINT8 CheckboxValue;
  UINT16 NumericValue;
  UINT16 StringValue[10];
} UEFI_VARIABLE_STRUCTURE;
```

如果陣列的元素數量小於 `maxsize`，EDK II 就會建置失敗。
```
ERROR 12288: String MaxSize can't be larger than the max number of elements in string array.
```

別忘了在載入新版 Driver 前刪除舊的 UEFI 變數。
```
Shell> dmpstore -guid 531bc507-9191-4fa2-9446-b844e35dd12a -d
Delete variable '531BC507-9191-4FA2-9446-B844E35DD12A:FormData': Success
Shell> load fs0:HIIFormDataElements.efi
```

元素的預設外觀如下。
![String1](String1.png?raw=true "String1")

由於有 `minsize` 限制，輸入的字串不能少於 5 個字元。
![String2](String2.png?raw=true "String2")

也不能超過 10 個字元。達到上限後，HII 就不允許繼續輸入。
![String3](String3.png?raw=true "String3")

長度符合限制就能成功儲存資料。
![String4](String4.png?raw=true "String4")

接著查看 UEFI 變數的儲存內容。
```
Shell> dmpstore -guid 531bc507-9191-4fa2-9446-b844e35dd12a
Variable NV+BS '531BC507-9191-4FA2-9446-B844E35DD12A:FormData' DataSize = 0x17
  00000000: 00 00 00 55 00 45 00 46-00 49 00 2D 00 4C 00 65  *...U.E.F.I.-.L.e*
  00000010: 00 73 00 73 00 6F 00                             *.s.s.o.*
```

可以看到，填滿陣列的字串沒有 `\0` 結尾字元。為方便處理，建議宣告陣列時，比 VFR 的 `maxsize` 欄位值多保留一個元素。
也就是宣告為 `CHAR16 StringValue[11]`。

這樣就更容易解析 UEFI 變數中的字串欄位。
```
Shell> dmpstore -guid 531bc507-9191-4fa2-9446-b844e35dd12a
Variable NV+BS '531BC507-9191-4FA2-9446-B844E35DD12A:FormData' DataSize = 0x19
  00000000: 00 00 00 55 00 45 00 46-00 49 00 2D 00 4C 00 65  *...U.E.F.I.-.L.e*
  00000010: 00 73 00 73 00 6F 00 00-00                       *.s.s.o...*
```

# MULTI_LINE 旗標

VFR 規格定義了 `MULTI_LINE` 旗標，供 `string` 元素使用。
```
string
  varid = FormData.StringValue,
  prompt = STRING_TOKEN(STRING_PROMPT),
  help = STRING_TOKEN(STRING_HELP),
  flags = MULTI_LINE,
  minsize = 5,
  maxsize = 10,
endstring;
```

這個旗標用來提示 Form Browser 可以允許多行文字。撰寫原文時，OVMF 的 Form Browser 尚未使用這個旗標。

# IFR

可以查看 `Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/HIIFormDataElements/HIIFormDataElements/DEBUG/Form.lst` 中的 IFR 程式碼。
```
    string
>00000082: 1C 90 09 00 0A 00 03 00 01 00 03 00 00 05 0A 00
      varid = FormData.StringValue,
      prompt = STRING_TOKEN(0x0009),
      help = STRING_TOKEN(0x000A),
      minsize = 5,
      maxsize = 10,
    endstring;
>00000092: 29 02
```

這些資料對應到 `EFI_IFR_STRING` 結構。
```
Summary:
Defines the string question.

Prototype:
#define EFI_IFR_STRING_OP 0x1C

typedef struct _EFI_IFR_STRING {
 EFI_IFR_OP_HEADER Header;
 EFI_IFR_QUESTION_HEADER Question;
 UINT8 MinSize;
 UINT8 MaxSize;
 UINT8 Flags;
} EFI_IFR_STRING;

Members:
Header 		The sequence that defines the type of opcode as well as the length of the opcode being defined.
		Header.OpCode = EFI_IFR_STRING_OP.
Question 	The standard question header.
MinSize 	The minimum number of characters that can be accepted for this opcode.
MaxSize 	The maximum number of characters that can be accepted for this opcode.
Flags 		Flags which control the string editing behavior.

Description:
This creates a string question. The minimum length is MinSize and the maximum length is MaxSize
```

可以自行解析，做法和前面相同。

# 注意事項

撰寫原文時，即使將 `StringValue` 宣告成 10 個元素的陣列，卻把型別寫成 `UINT8`，EDK II 建置系統仍然可以編譯成功。但執行時會出問題。HII 會讓你「儲存」表單，也不會報錯。由於實際儲存的值始終與表單資料不同，HII 會反覆提示你儲存表單。
