# Lesson 57｜使用 VFR 建立簡單的表單，以 `EFI_FORM_BROWSER2_PROTOCOL.SendForm()` 顯示表單並分析 IFR 資料

[回到課程目錄](../../README.md#課程目錄)

HII 的主要用途是提供設定選單，讓使用者調整 UEFI 設定。

前面介紹過 HII 字串和字型。現在來看整合這些元素的最後一環，也就是 HII 表單。

HII Form Package 的資料採用 IFR（Internal Form Representation）格式。IFR 由一連串操作碼（opcode）組成，閱讀和解析都很費工，因此很難手動建立 Form Package。

為了方便撰寫 HII 表單，EDK II 提供了較容易閱讀的 VFR 語言。VFR 是 Visual Form Representation 的縮寫，與 Internal Form Representation 相對。規格請參閱 https://edk2-docs.gitbook.io/edk-ii-vfr-specification/
EDK II 提供 `VfrCompile` 工具，將 VFR 程式碼轉換成含有 IFR opcode 的 C 陣列。原始碼見 https://github.com/tianocore/edk2/tree/master/BaseTools/Source/C/VfrCompile

試著寫一個能顯示簡單表單的應用程式。

建立使用 HiiLib 的 `HIISimpleForm` 應用程式。
```
[Defines]
  INF_VERSION                    = 1.25
  BASE_NAME                      = HIISimpleForm
  FILE_GUID                      = df2f1465-2bf1-492c-af6c-232ac40bdf82
  MODULE_TYPE                    = UEFI_APPLICATION
  VERSION_STRING                 = 1.0
  ENTRY_POINT                    = UefiMain

[Sources]
  HIISimpleForm.c

[Packages]
  MdePkg/MdePkg.dec
  MdeModulePkg/MdeModulePkg.dec

[LibraryClasses]
  UefiApplicationEntryPoint
  UefiLib
  HiiLib
```
```
#include <Library/UefiBootServicesTableLib.h>
#include <Library/UefiLib.h>

#include <Library/HiiLib.h>

EFI_STATUS
EFIAPI
UefiMain (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  return EFI_SUCCESS;
}
```
將它加入 DSC 檔案 UefiLessonsPkg/UefiLessonsPkg.dsc。
```
[Components]
  ...
  UefiLessonsPkg/HIISimpleForm/HIISimpleForm.inf
```

以下是第一個 VFR 檔案 `UefiLessonsPkg/HIISimpleForm/Form.vfr`。
```
#define HIISIMPLEFORM_FORMSET_GUID  {0xef2acc91, 0x7b50, 0x4ab9, {0xab, 0x67, 0x2b, 0x4, 0xf8, 0xbc, 0x13, 0x5e}}

formset
  guid     = HIISIMPLEFORM_FORMSET_GUID,
  title    = STRING_TOKEN(HIISIMPLEFORM_FORMSET_TITLE),
  help     = STRING_TOKEN(HIISIMPLEFORM_FORMSET_HELP),
endformset;
```

VFR 的內容都要寫在 `formset` 元件內。這個元件以 `formset` 關鍵字開頭，以 `endformset` 關鍵字結尾。`formset` 有三個必填欄位，分別是 `guid`、`title` 和 `help`。

可以直接填入 `guid` 的值。
```
guid     = {0xef2acc91, 0x7b50, 0x4ab9, {0xab, 0x67, 0x2b, 0x4, 0xf8, 0xbc, 0x13, 0x5e}}
```
也可以像上例一樣，用類似 C 語法的 define 敘述來定義。

`title` 和 `help` 欄位要填入字串 ID。我們用 `STRING_TOKEN(...)` 取得 ID，並在 UNI 檔案（本例為 `UefiLessonsPkg/HIISimpleForm/Strings.uni`）中定義字串。
```
#langdef en-US "English"

#string HIISIMPLEFORM_FORMSET_TITLE          #language en-US  "Simple Formset"
#string HIISIMPLEFORM_FORMSET_HELP           #language en-US  "This is a very simple formset"
```

當其他 Formset 引用這個 Formset 時，就會顯示 `title` 和 `help` 欄位。請看 https://github.com/tianocore/edk2/blob/master/OvmfPkg/PlatformDxe/PlatformForms.vfr
```
formset
  guid  = OVMF_PLATFORM_CONFIG_GUID,
  title = STRING_TOKEN(STR_FORMSET_TITLE),
  help  = STRING_TOKEN(STR_FORMSET_HELP),
  ...
endformset;
```
以及 https://github.com/tianocore/edk2/blob/master/OvmfPkg/PlatformDxe/Platform.uni
```
#langdef en-US "English"

#string STR_FORMSET_TITLE        #language en-US "OVMF Platform Configuration"
#string STR_FORMSET_HELP         #language en-US "Change various OVMF platform settings."
```
在 BIOS 選單中會看到以下畫面。

![Formset_title_help](Formset_title_help.png?raw=true "Formset_title_help")

有了 VFR 和 UNI 檔案，就可以將表單發布到 HII。請將這兩個檔案加入 `UefiLessonsPkg/HIISimpleForm/HIISimpleForm.inf` 的 `Sources` 區段。
```
[Sources]
  ...
  Strings.uni
  Form.vfr
```

以下是 `UefiLessonsPkg/HIISimpleForm/HIISimpleForm.c` 的程式碼，負責將表單和字串加入 HII Database。
```
#include <Library/UefiBootServicesTableLib.h>
#include <Library/UefiLib.h>

#include <Library/HiiLib.h>

extern UINT8 FormBin[];

EFI_STATUS
EFIAPI
UefiMain (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  EFI_HII_HANDLE Handle = HiiAddPackages(
                             &gEfiCallerIdGuid,
                             NULL,
                             HIISimpleFormStrings,
                             FormBin,
                             NULL
                             );
  if (Handle == NULL) {
    return EFI_OUT_OF_RESOURCES;
  }

  return EFI_SUCCESS;
}
```

這裡用 `FormBin` 陣列發布表單資料。EDK II 建置系統會為每個 VFR 檔案產生一個 HII Form Package，並把資料放進 `<VFR name>Bin` 陣列。與 UNI 檔案一樣，陣列開頭有 4 個位元組的標頭，記錄 Package 大小，因此可直接交給 `HiiAddPackages` 函式使用。
由於建置系統會在自動產生的 `*.c` 檔案中定義陣列，對應的 `*.h` 裡沒有宣告，我們還得在自己的檔案中用 `extern` 宣告它。

實際建置 Module，再查看 `Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/HIISimpleForm/HIISimpleForm/DEBUG/Form.c`
```
unsigned char FormBin[] = {
  // ARRAY LENGTH

  0x3D,  0x00,  0x00,  0x00,

  // PACKAGE HEADER

  0x39,  0x00,  0x00,  0x02,

  // PACKAGE DATA

  0x0E,  0xA7,  0x91,  0xCC,  0x2A,  0xEF,  0x50,  0x7B,  0xB9,  0x4A,  0xAB,  0x67,  0x2B,  0x04,  0xF8,  0xBC,
  0x13,  0x5E,  0x02,  0x00,  0x03,  0x00,  0x01,  0x71,  0x99,  0x03,  0x93,  0x45,  0x85,  0x04,  0x4B,  0xB4,
  0x5E,  0x32,  0xEB,  0x83,  0x26,  0x04,  0x0E,  0x5C,  0x06,  0x00,  0x00,  0x00,  0x00,  0x5C,  0x06,  0x00,
  0x00,  0x01,  0x00,  0x29,  0x02

};
```

建置系統還會產生另一個值得一看的檔案。請查看 `Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/HIISimpleForm/HIISimpleForm/DEBUG/Form.lst`
```
//
//  VFR compiler version  2.01 (UEFI 2.4) Developer Build based on Revision: Unknown
//
extern unsigned char HIISimpleFormStrings[];
formset
>00000000: 0E A7 91 CC 2A EF 50 7B B9 4A AB 67 2B 04 F8 BC 13 5E 02 00 03 00 01 71 99 03 93 45 85 04 4B B4 5E 32 EB 83 26 04 0E
>00000027: 5C 06 00 00 00 00
>0000002D: 5C 06 00 00 01 00
  guid = {0xef2acc91, 0x7b50, 0x4ab9, {0xab, 0x67, 0x2b, 0x4, 0xf8, 0xbc, 0x13, 0x5e}},
  title = STRING_TOKEN(0x0002),
  help = STRING_TOKEN(0x0003),
endformset;
>00000033: 29 02

//
// All Opcode Record List
//
>00000000: 0E A7 91 CC 2A EF 50 7B B9 4A AB 67 2B 04 F8 BC 13 5E 02 00 03 00 01 71 99 03 93 45 85 04 4B B4 5E 32 EB 83 26 04 0E
>00000027: 5C 06 00 00 00 00
>0000002D: 5C 06 00 00 01 00
>00000033: 29 02

Total Size of all record is 0x00000035
```
從這裡可以看出 `PACKAGE DATA` 部分如何由 IFR opcode 組成。這些資料位於 `FormBin` 陣列中，註解也標出了對應的 VFR 程式碼。

# 解析 IFR 資料

目前的資料包含 4 個元件，分別是 1 個 `EFI_IFR_FORM_SET`、2 個 `EFI_IFR_DEFAULTSTORE` 和 1 個 `EFI_IFR_END`，在 `Form.lst` 中各占一行。

和 String Package 一樣，各種元件都有共用的標頭。先來看它的定義。
```
EFI_IFR_OP_HEADER:

Summary:
Standard opcode header

Prototype:
typedef struct _EFI_IFR_OP_HEADER {
 UINT8 OpCode;
 UINT8 Length:7;
 UINT8 Scope:1;
} EFI_IFR_OP_HEADER;

Members:
OpCode 		Defines which type of operation is being described by this header.
Length 		Defines the number of bytes in the opcode, including this header.
Scope   	If this bit is set, the opcode begins a new scope, which is ended by an EFI_IFR_END opcode.

Description:
Forms are represented in a binary format roughly similar to processor instructions. Each header contains an opcode, a length and a scope indicator.
If Scope indicator is set, the scope exists until it reaches a corresponding EFI_IFR_END opcode. Scopes may be nested within other scopes.
```

接著看 `EFI_IFR_FORM_SET` 的定義。
```
EFI_IFR_FORM_SET

Summary:
The form set is a collection of forms that are intended to describe the pages that will be displayed to the user.

Prototype:

#define EFI_IFR_FORM_SET_OP 0x0E

typedef struct _EFI_IFR_FORM_SET {
 EFI_IFR_OP_HEADER Header;
 EFI_GUID Guid;
 EFI_STRING_ID FormSetTitle;
 EFI_STRING_ID Help;
 UINT8 Flags;
//EFI_GUID ClassGuid[…];
} EFI_IFR_FORM_SET;

Members:
Header 		The sequence that defines the type of opcode as well as the length of the opcode being defined. Header.OpCode = EFI_IFR_FORM_SET_OP.
Guid 		The unique GUID value associated with this particular form set.
FormSetTitle    The string token reference to the title of this particular form set.
Help            The string token reference to the help of this particular form set.
Flags           Flags which describe additional features of the form set. Bits 0:1 = number of members in ClassGuid. Bits 2:7 = Reserved. Should be set to zero.
ClassGuid       Zero to four class identifiers.

Description
The form set consists of a header and zero or more forms.
```
雖然 VFR 中沒有宣告 Class GUID，但輸出的 opcode 中仍有一個 `ClassGuid`，值為 `93039971-8545-4b04-b45e-32eb8326040e`。若未指定其他 Class GUID，建置系統就會指定這個預設值。詳見 https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Guid/HiiPlatformSetupFormset.h
```
#define EFI_HII_PLATFORM_SETUP_FORMSET_GUID \
  { 0x93039971, 0x8545, 0x4b04, { 0xb4, 0x5e, 0x32, 0xeb, 0x83, 0x26, 0x4, 0xe } }
```
若要指定其他 Class GUID，VFR 語法如下。
```
classguid = <...>
```

接著有兩個 `EFI_IFR_DEFAULTSTORE` 元素。
```
EFI_IFR_DEFAULTSTORE

Summary:
Provides a declaration for the type of default values that a question can be associated with

Prototype:
#define EFI_IFR_DEFAULTSTORE_OP 0x5c

typedef struct _EFI_IFR_DEFAULTSTORE {
 EFI_IFR_OP_HEADER Header;
 EFI_STRING_ID DefaultName;
 UINT16 DefaultId;
} EFI_IFR_DEFAULTSTORE;

Members
Header 		The sequence that defines the type of opcode as well as the length of the opcode being defined.
		For this tag, Header.OpCode = EFI_IFR_DEFAULTSTORE_OP
DefaultName 	A string token reference for the human readable string associated with the type of default being declared.
DefaultId 	The default identifier, which is unique within the current form set. The default identifier creates a group of defaults

Description:
Declares a class of default which can then have question default values associated with. An EFI_IFR_DEFAULTSTORE with a specified DefaultId must appear in the IFR before it can be referenced by an EFI_IFR_DEFAULT.
```

由於 `EFI_IFR_FORM_SET` 開啟了作用域，需要用 `EFI_IFR_END` 結束。
```
EFI_IFR_END

Summary:
End of the current scope.

Prototype:

#define EFI_IFR_END_OP 0x29

typedef struct _EFI_IFR_END {
 EFI_IFR_OP_HEADER Header;
} EFI_IFR_END;

Members:
Header Standard opcode header, where OpCode is EFI_IFR_END_OP.

Description:
Marks the end of the current scope.
```

# 顯示表單

要顯示表單，需要呼叫 `EFI_FORM_BROWSER2_PROTOCOL` 的 `SendForm` 函式。
```
EFI_FORM_BROWSER2_PROTOCOL.SendForm()

Summary:
Initialize the browser to display the specified configuration forms.

Prototype:
typedef
EFI_STATUS
(EFIAPI *EFI_SEND_FORM2) (
 IN CONST EFI_FORM_BROWSER2_PROTOCOL *This,
 IN EFI_HII_HANDLE *Handles,
 IN UINTN HandleCount,
 IN CONST EFI_GUID *FormsetGuid, OPTIONAL
 IN EFI_FORM_ID FormId, OPTIONAL
 IN CONST EFI_SCREEN_DESCRIPTOR *ScreenDimensions, OPTIONAL
 OUT EFI_BROWSER_ACTION_REQUEST *ActionRequest OPTIONAL
 );

Parameters:
This			A pointer to the EFI_FORM_BROWSER2_PROTOCOL instance.
Handles			A pointer to an array of HII handles to display.
HandleCount		The number of handles in the array specified by Handle.
FormsetGuid		This field points to the EFI_GUID which must match the Guid field or one of the
                	elements of the ClassId field in the EFI_IFR_FORM_SET op-code. If FormsetGuid
                	is NULL, then this function will display the form set class
                	EFI_HII_PLATFORM_SETUP_FORMSET_GUID.
FormId			This field specifies the identifier of the form within the form set to render as the first
			displayable page. If this field has a value of 0x0000, then the Forms Browser will
			render the first enabled form in the form set.
ScreenDimensions	Points to recommended form dimensions, including any non-content area, in characters.
ActionRequested		Points to the action recommended by the form.

Description:
This function is the primary interface to the Forms Browser. The Forms Browser displays the forms specified by FormsetGuid and FormId from all of HII handles specified by Handles. If more than one form can be displayed, the Forms Browser will provide some means for the user to navigate between the
forms in addition to that provided by cross-references in the forms themselves.
```

大部分參數都可省略，因此可以這樣呼叫。
```
EFI_STATUS Status;
EFI_FORM_BROWSER2_PROTOCOL* FormBrowser2;
Status = gBS->LocateProtocol(&gEfiFormBrowser2ProtocolGuid, NULL, (VOID**)&FormBrowser2);
if (EFI_ERROR(Status)) {
  return Status;
}

Status = FormBrowser2->SendForm (
                         FormBrowser2,
                         &Handle,
                         1,
                         NULL,
                         0,
                         NULL,
                         NULL
                         );
```

別忘了將 `gEfiFormBrowser2ProtocolGuid` 加入應用程式的 INF 檔案。
```
[Protocols]
  gEfiFormBrowser2ProtocolGuid
```
也要引入必要的標頭檔。
```
#include <Protocol/FormBrowser2.h>
```

程式結束前，記得移除已經用不到的 HII Package。
```
HiiRemovePackages(Handle);
```

現在建置並執行應用程式，會發現 Form Browser 沒有顯示任何內容，立刻就將控制權交還給 Shell。
這是因為 Formset 裡還沒有可顯示的內容。表單是 Formset 的核心元素，先在 `UefiLessonsPkg/HIISimpleForm/Form.vfr` 中加入最簡單的表單。
```
formset
  guid     = HIISIMPLEFORM_FORMSET_GUID,
  title    = STRING_TOKEN(HIISIMPLEFORM_FORMSET_TITLE),
  help     = STRING_TOKEN(HIISIMPLEFORM_FORMSET_HELP),
  form formid = 1,
    title = STRING_TOKEN(HIISIMPLEFORM_FORMID1_TITLE);
  endform;
endformset;
```
每個表單至少要有 `formid` 和 `title` 這兩個必填欄位。`title` 是顯示表單時的頁面標題，`formid` 則供其他程式碼引用這個表單。

和其他表單屬性一樣，`formid` 可以單獨寫成一行。
```
form
  formid = 1,
  title = STRING_TOKEN(HIISIMPLEFORM_FORMID1_TITLE);
endform;
```
一般會把 `formid` 和 `form` 關鍵字寫在同一行。這兩種寫法在 VFR 中等效。

別忘了在 `UefiLessonsPkg/HIISimpleForm/Strings.uni` 加入新字串。
```
...
#string HIISIMPLEFORM_FORMID1_TITLE          #language en-US  "Simple Form"
```

重新建置並執行應用程式，就會看到以下畫面。
![SimpleForm](SimpleForm.png?raw=true "SimpleForm")

# 解析 IFR 資料

再查看 `Form.lst`，會看到以下內容。
```
//
//  VFR compiler version  2.01 (UEFI 2.4) Developer Build based on Revision: Unknown
//
extern unsigned char HIISimpleFormStrings[];
formset
>00000000: 0E A7 91 CC 2A EF 50 7B B9 4A AB 67 2B 04 F8 BC 13 5E 02 00 03 00 01 71 99 03 93 45 85 04 4B B4 5E 32 EB 83 26 04 0E
>00000027: 5C 06 00 00 00 00
>0000002D: 5C 06 00 00 01 00
  guid = {0xef2acc91, 0x7b50, 0x4ab9, {0xab, 0x67, 0x2b, 0x4, 0xf8, 0xbc, 0x13, 0x5e}},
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

這次多了兩個 IFR opcode。第一個是 `EFI_IFR_FORM`。
```
EFI_IFR_FORM

Summary:
Creates a form.

Prototype:
#define EFI_IFR_FORM_OP 0x01

typedef struct _EFI_IFR_FORM {
 EFI_IFR_OP_HEADER Header;
 EFI_FORM_ID FormId;
 EFI_STRING_ID FormTitle;
} EFI_IFR_FORM;

Members:
Header 		The sequence that defines the type of opcode as well as the length of the opcode being defined. Header.OpCode = EFI_IFR_FORM_OP.
FormId 		The form identifier, which uniquely identifies the form within the form set. The form identifier, along with the device path
		and form set GUID, uniquely identifies a form within a system.
FormTitle 	The string token reference to the title of this particular form.

Description:
A form is the encapsulation of what amounts to a browser page. The header defines a FormId, which is referenced by the form set, among others. It also defines a FormTitle, which is a string to be used as the title for the form.
```
這個 opcode 也會開啟作用域，因此還多了一個 `EFI_IFR_END` opcode。


