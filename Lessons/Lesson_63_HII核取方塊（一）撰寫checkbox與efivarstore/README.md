# Lesson 63｜建立含核取方塊的 HII 表單（一）撰寫 `checkbox` 與 `efivarstore` 元素的 VFR 程式碼

[回到課程目錄](../../README.md#課程目錄)

現在試著用表單儲存使用者輸入的資料。

先從最簡單的 checkbox（核取方塊）開始（<https://edk2-docs.gitbook.io/edk-ii-vfr-specification/2_vfr_description_in_bnf/211_vfr_form_definition#2.11.6.5.1-vfr-checkbox-statement-definition>）。

# 起始範例

以 `HIIStaticFormDriver` 的程式碼為基礎，建立 `HIIFormCheckbox`。

`UefiLessonsPkg/HIIFormCheckbox/HIIFormCheckbox.inf`:
```
[Defines]
  INF_VERSION                    = 1.25
  BASE_NAME                      = HIIFormCheckbox
  FILE_GUID                      = 771a4631-43ba-4852-9593-919d9de079f1
  MODULE_TYPE                    = UEFI_DRIVER
  VERSION_STRING                 = 1.0
  ENTRY_POINT                    = HIIFormCheckboxEntryPoint
  UNLOAD_IMAGE                   = HIIFormCheckboxUnload

[Sources]
  HIIStaticFormDriver.c
  Strings.uni
  Form.vfr

[Packages]
  MdePkg/MdePkg.dec
  MdeModulePkg/MdeModulePkg.dec

[LibraryClasses]
  UefiDriverEntryPoint
  UefiLib
  HiiLib
```

`UefiLessonsPkg/HIIFormCheckbox/HIIFormCheckbox.c`:
```
#include <Library/UefiBootServicesTableLib.h>
#include <Library/UefiLib.h>
#include <Library/HiiLib.h>


extern UINT8 FormBin[];

EFI_HII_HANDLE  mHiiHandle = NULL;


EFI_STATUS
EFIAPI
HIIFormCheckboxUnload (
  EFI_HANDLE ImageHandle
  )
{
  if (mHiiHandle != NULL)
    HiiRemovePackages(mHiiHandle);

  return EFI_SUCCESS;
}

EFI_STATUS
EFIAPI
HIIFormCheckboxEntryPoint (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  mHiiHandle = HiiAddPackages(
                 &gEfiCallerIdGuid,
                 NULL,
                 HIIFormCheckboxStrings,
                 FormBin,
                 NULL
                 );
  if (mHiiHandle == NULL) {
    return EFI_OUT_OF_RESOURCES;
  }

  return EFI_SUCCESS;
}
```

`UefiLessonsPkg/HIIFormCheckbox/Strings.uni`
```
#langdef en-US "English"

#string FORMSET_TITLE          #language en-US  "Simple Formset"
#string FORMSET_HELP           #language en-US  "This is a very simple formset"
#string FORMID1_TITLE          #language en-US  "Simple Form"
```

`UefiLessonsPkg/HIIFormCheckbox/Form.vfr`
```
#include <Uefi/UefiMultiPhase.h>

#define FORMSET_GUID  {0xef2acc91, 0x7b50, 0x4ab9, {0xab, 0x67, 0x2b, 0x4, 0xf8, 0xbc, 0x13, 0x5e}}

formset
  guid     = FORMSET_GUID,
  title    = STRING_TOKEN(FORMSET_TITLE),
  help     = STRING_TOKEN(FORMSET_HELP),

  form
    formid = 1,
    title = STRING_TOKEN(FORMID1_TITLE);
  endform;
endformset;
```

建置 Driver 後，就能用 `load HIIFormCheckbox` 指令載入。
```
FS0:\> load HIIFormCheckbox.efi
Image 'FS0:\HIIFormCheckbox.efi' loaded at 688B000 - Success
```

用 `ShowHII.efi` 應用程式確認 HII 資源已經建立。
```
FS0:\> ShowHII.efi
...
PackageList[20]: GUID=771A4631-43BA-4852-9593-919D9DE079F1; size=0x114
        Package[0]: type=FORMS; size=0x41
        Package[1]: type=STRINGS; size=0xBB
        Package[2]: type=END; size=0x4
```

再用 `DisplayHIIByGuid.efi` 應用程式查看表單。
```
FS0:\> DisplayHIIByGuid.efi 771A4631-43BA-4852-9593-919D9DE079F1
```

![Start](Start.png?raw=true "Starting Form")

# 加入 checkbox 元素

現在開始加入新功能。

在表單內插入以下程式碼。
```
checkbox
  prompt = STRING_TOKEN(CHECKBOX_PROMPT),
  help = STRING_TOKEN(CHECKBOX_HELP),
endcheckbox;
```

並在 UNI 檔案中定義字串。
```
#string CHECKBOX_PROMPT        #language en-US  "Checkbox prompt"
#string CHECKBOX_HELP          #language en-US  "Checkbox help"
```

表單上會出現以下元素。

![Checkbox1](Checkbox1.png?raw=true "Checkbox1")

按空白鍵就能切換勾選狀態。

![Checkbox2](Checkbox2.png?raw=true "Checkbox2")

可惜表單還無法儲存資料。無論離開表單時有沒有勾選，重新開啟後，核取方塊一律會清空。目前這個表單還派不上用場。

# IFR 程式碼

來分析新元素的 IFR 程式碼（`Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/HIIFormCheckbox/HIIFormCheckbox/DEBUG/Form.lst`）。

checkbox 元素會產生 `EFI_IFR_CHECKBOX` 和 `EFI_IFR_END` 兩個 opcode。
```
    checkbox
>00000039: 06 8E 05 00 06 00 01 00 00 00 FF FF 00 00
      prompt = STRING_TOKEN(0x0005),
      help = STRING_TOKEN(0x0006),
    endcheckbox;
>00000047: 29 02
```

以下是 `EFI_IFR_CHECKBOX` 的定義。
```
EFI_IFR_CHECKBOX

Summary:
Creates a boolean checkbox.

Prototype:

#define EFI_IFR_CHECKBOX_OP 0x06

typedef struct _EFI_IFR_CHECKBOX {
 EFI_IFR_OP_HEADER Header;
 EFI_IFR_QUESTION_HEADER Question;
 UINT8 Flags;
} EFI_IFR_CHECKBOX;

Members:
Header 		The standard question header, where Header.OpCode = EFI_IFR_CHECKBOX_OP.
Question 	The standard question header.
Flags 		Flags that describe the behavior of the question. All undefined bits should be zero.

Description:
Creates a Boolean checkbox question and adds it to the current form. The checkbox has two values:
FALSE if the box is not checked and TRUE if it is. 
```

複習一下，`EFI_IFR_OP_HEADER` 占 2 個位元組，因此 `06 8E` 就是 `06 8E 05 00 06 00 01 00 00 00 FF FF 00 00` 開頭的兩個位元組。
```
typedef struct _EFI_IFR_OP_HEADER {
 UINT8 OpCode;
 UINT8 Length:7;
 UINT8 Scope:1;
} EFI_IFR_OP_HEADER;
```

接著檢查 `EFI_IFR_QUESTION_HEADER` 欄位，對照剩下的資料 `05 00 06 00 01 00 00 00 FF FF 00 00`。
```
EFI_IFR_QUESTION_HEADER

Summary:
Standard question header.

Prototype:

typedef struct _EFI_IFR_QUESTION_HEADER {
 EFI_IFR_STATEMENT_HEADER Header;
 EFI_QUESTION_ID QuestionId;
 EFI_VARSTORE_ID VarStoreId;
 union {
  EFI_STRING_ID VarName;
  UINT16 VarOffset;
 } VarStoreInfo;
 UINT8 Flags;
} EFI_IFR_QUESTION_HEADER;

Members:
Header 		The standard statement header.
QuestionId 	The unique value that identifies the particular question being defined by the opcode. The value of zero is reserved.
Flags 		A bit-mask that determines which unique settings are active for this question.
VarStoreId 	Specifies the identifier of a previously declared variable store to use when storing the question’s value.
		A value of zero indicates no associated variable store.
VarStoreInfo 	If VarStoreId refers to Buffer Storage (EFI_IFR_VARSTORE or EFI_IFR_VARSTORE_EFI), then VarStoreInfo contains a 16-bit Buffer Storage offset (VarOffset).
		If VarStoreId refers to Name/Value Storage (EFI_IFR_VARSTORE_NAME_VALUE), then VarStoreInfo contains the String ID of the name (VarName) for this name/value pair.

Description:
This is the standard header for questions.
```

先看 `EFI_IFR_STATEMENT_HEADER`。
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
Help 	The string identifier of the help string for this particular statement. The value 0 indicates no help string.

Description:
This is the standard header for statements, including questions
```
根據 https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Uefi/UefiInternalFormRepresentation.h
```
typedef UINT16  EFI_STRING_ID;
```
對應關係如下（別忘了，目前還剩下 `05 00 06 00 01 00 00 00 FF FF 00 00`）。
```
EFI_STRING_ID Prompt = 00 05
EFI_STRING_ID Help = 00 06
```
這些欄位只是用來引用 HII String Package 中的字串。

現在還剩下 `01 00 00 00 FF FF 00 00`。

依據同一份 `UefiInternalFormRepresentation.h` 檔案的定義，繼續往下看。
```
typedef UINT16  EFI_QUESTION_ID;
typedef UINT16  EFI_VARSTORE_ID;
```

將資料逐一對照欄位，結果如下。
```
EFI_QUESTION_ID QuestionId;   = 00 01
EFI_VARSTORE_ID VarStoreId;   = 00 00
union {
 EFI_STRING_ID VarName;       = FF FF
 UINT16 VarOffset;
} VarStoreInfo;
UINT8 Flags;                  = 00
```

如果一直跟著算，會發現最後還有一個位元組 `00`。它就是 `UINT8 Flags` 欄位，位於 `EFI_IFR_CHECKBOX` 結構的末端。

你可能已經猜到問題出在哪裡。要儲存資料，必須先連結到某個變數儲存區。目前 `VarStoreId = 0`，依照上面的說明，代表 `no associated variable store`，也就是沒有關聯的儲存區。

變數儲存區有好幾種。甚至可以自行撰寫提交表單時的回呼邏輯，完全不用變數儲存區。
本課先從最簡單的 `efivarstore` 開始。

# 在 VFR 中加入 `efivarstore`

`efivarstore` 是一種簡單的 UEFI 變數儲存區。只要提供 UEFI 變數的 `GUID+name` 組合、型別和旗標即可（<https://edk2-docs.gitbook.io/edk-ii-vfr-specification/2_vfr_description_in_bnf/27_vfr_variable_store_definition#2.7.2-vfr-efi-variable-store-definition>）。

例如，假設某個 UEFI 變數使用自訂型別 `MyCustomStructure`，所屬 GUID 為 `MyVariableGuid`，名稱為 `MyVariableName`，旗標為 `EFI_VARIABLE_BOOTSERVICE_ACCESS`，就可以這樣宣告。
```
efivarstore MyCustomStructure
  attribute = EFI_VARIABLE_BOOTSERVICE_ACCESS,
  name      = MyVariableName,
  guid      = MyVariableGuid;
```

核取方塊不需要特殊結構，用 `UINT8` 就夠了。

將變數屬性設為 `EFI_VARIABLE_BOOTSERVICE_ACCESS | EFI_VARIABLE_NON_VOLATILE`，放在 `FORMSET_GUID` 下，命名為 `CheckboxValue`。

用 `varid = CheckboxValue` 語法就能將核取方塊的值與這個變數連結。
```
formset
  guid     = FORMSET_GUID,
  title    = STRING_TOKEN(FORMSET_TITLE),
  help     = STRING_TOKEN(FORMSET_HELP),

+ efivarstore UINT8,
+   attribute = EFI_VARIABLE_BOOTSERVICE_ACCESS | EFI_VARIABLE_NON_VOLATILE,
+   name  = CheckboxValue,
+   guid  = FORMSET_GUID;

  form
    formid = 1,
    title = STRING_TOKEN(FORMID1_TITLE);
    checkbox
+     varid = CheckboxValue,
      prompt = STRING_TOKEN(CHECKBOX_PROMPT),
      help = STRING_TOKEN(CHECKBOX_HELP),
    endcheckbox;
  endform;
endformset;
```

# IFR 的變化

看看這段新的 VFR 程式碼如何改變 IFR 結構。

首先，新增的 `efivarstore` 會產生以下程式碼。
```
  efivarstore UINT8,
>00000033: 26 28 01 00 91 CC 2A EF 50 7B B9 4A AB 67 2B 04 F8 BC 13 5E 03 00 00 00 01 00 43 68 65 63 6B 62 6F 78 56 61 6C 75 65 00
    attribute = 0x00000002 | 0x00000001,
    name = CheckboxValue,
    guid = {0xef2acc91, 0x7b50, 0x4ab9, {0xab, 0x67, 0x2b, 0x4, 0xf8, 0xbc, 0x13, 0x5e}};
```

開頭是 opcode 0x26，定義如下。
```
#define EFI_IFR_VARSTORE_EFI_OP         0x26
```
因此前 2 個位元組是 `EFI_IFR_OP_HEADER`。

其餘資料對應到 `EFI_IFR_VARSTORE_EFI` 結構中剩下的欄位。
```
EFI_IFR_VARSTORE_EFI

Summary:
Creates a variable storage short-cut for EFI variable storage.

Prototype:
#define EFI_IFR_VARSTORE_EFI_OP 0x26

typedef struct _EFI_IFR_VARSTORE_EFI {
 EFI_IFR_OP_HEADER Header;
 EFI_VARSTORE_ID VarStoreId;
 EFI_GUID Guid;
 UINT32 Attributes
 UINT16 Size;
 //UINT8 Name[];
} EFI_IFR_VARSTORE_EFI;

Members:
Header 		The byte sequence that defines the type of opcode as well as the length of the opcode being defined. For this tag,
		Header.OpCode = EFI_IFR_VARSTORE_EFI_OP.
VarStoreId 	The variable store identifier, which is unique within the current form set. This field is the value that uniquely identifies
		this variable store definition instance from others. Question headers refer to this value to designate which is the active
		variable that is being used. A value of zero is invalid.
Guid 		The EFI variable’s GUID definition. This field comprises one half of the EFI variable name, with the other half being the
		human-readable aspect of the name, which is specified in the Name field below.
Attributes	Specifies the flags to use for the variable.
Size		The size of the variable store.
Name		A null-terminated ASCII string that specifies one half of the EFI name for this variable store. The other half is specified in
		the Guid field (above). The Name field is not actually included in the structure but is included here to help illustrate the
		encoding of the opcode. The size of the string, including the null termination, is included in the opcode's header size.

Description:
This opcode describes an EFI Variable Variable Store within a form set. The Guid and Name specified here will be used with GetVariable() and SetVariable().
```

來看二進位資料如何對應到各個欄位。
```
EFI_VARSTORE_ID VarStoreId    // 01 00
EFI_GUID Guid;                // 91 CC 2A EF 50 7B B9 4A AB 67 2B 04 F8 BC 13 5E (= FORMSET_GUID) 
UINT32 Attributes             // 03 00 00 00
UINT16 Size;                  // 01 00
//UINT8 Name[];               // 43 68 65 63 6B 62 6F 78 56 61 6C 75 65 00  (= "C h e c k b o x V a l u e") 
```

可以看到，程式碼確實提供了 UEFI 變數的 `GUID+name` 組合，以及型別所占的大小和旗標。

再看表單如何引用這個儲存區。我們在表單中加入了 `varid = CheckboxValue`。
```
>00000061: 06 8E 05 00 06 00 01 00 01 00 00 00 00 00
      varid = CheckboxValue,
      prompt = STRING_TOKEN(0x0005),
      help = STRING_TOKEN(0x0006),
    endcheckbox;
```

資料的變化如下。
```
- 06 8E 05 00 06 00 01 00 00 00 FF FF 00 00
+ 06 8E 05 00 06 00 01 00 01 00 00 00 00 00
```

代表的意義如下。
```
                                  -          +                              
EFI_VARSTORE_ID VarStoreId;   = 00 00	// 01 00
union {
 EFI_STRING_ID VarName;       = FF FF	// 00 00
 UINT16 VarOffset;
} VarStoreInfo;
```

現在核取方塊指向 ID 為 1 的 VarStore，也就是剛才宣告的儲存區。

# 使用 VarStore 的 HII 核取方塊表單

再次查看應用程式的表單，會發現下方多了幾則操作提示，尤其是以下幾項。

- `F9=Reset to Defaults`

- `F10=Save`

![CheckboxWithVarstore1](CheckboxWithVarstore1.png?raw=true "CheckboxWithVarstore1")

現在變更設定時會出現 `Configuration changed` 訊息。

![CheckboxWithVarstore2](CheckboxWithVarstore2.png?raw=true "CheckboxWithVarstore2")

依照下方的提示，按 `F10` 儲存設定，會出現以下確認視窗。

![CheckboxWithVarstore3](CheckboxWithVarstore3.png?raw=true "CheckboxWithVarstore3")

但如果按 `Y`，表單就會顯示以下錯誤訊息。

![CheckboxWithVarstore4](CheckboxWithVarstore4.png?raw=true "CheckboxWithVarstore4")

要讓表單正常運作，還得修改 Driver 的程式碼。
