# Password｜VFR 的 `password` 輸入元素（一）實作基本的 `Callback()` 處理密碼元素

[回到課程目錄](../../README.md#課程目錄)

這一課來研究 VFR 的 `password` 元素。

建立一個 Driver `PasswordForm`，使用以下 VFR 程式碼（`UefiLessonsPkg/PasswordForm/Form.vfr`）。
```
#include <Uefi/UefiMultiPhase.h>
#include "Data.h"

formset
  guid     = FORMSET_GUID,
  title    = STRING_TOKEN(FORMSET_TITLE),
  help     = STRING_TOKEN(FORMSET_HELP),

  varstore VARIABLE_STRUCTURE,
    name  = FormData,
    guid  = STORAGE_GUID;

  defaultstore StandardDefault,
    prompt      = STRING_TOKEN(STANDARD_DEFAULT_PROMPT),
    attribute   = 0x0000;

  form
    formid = 1,
    title = STRING_TOKEN(FORMID1_TITLE);

    password
      varid = FormData.Password,
      prompt = STRING_TOKEN(PASSWORD_PROMPT),
      help = STRING_TOKEN(PASSWORD_HELP),
      minsize = PASSWORD_MIN_LEN,
      maxsize = PASSWORD_MAX_LEN,
    endpassword;
  endform;
endformset;
```

可以透過 `minsize` 和 `maxsize` 欄位設定密碼的最短與最長長度。

和往常一樣，這些常數的定義以及整個 `varstore` 結構都放在標頭檔（`UefiLessonsPkg/PasswordForm/Data.h`）。
```
#ifndef _DATA_H_
#define _DATA_H_

#define FORMSET_GUID  {0xe54b953d, 0x7ddc, 0x455c, {0x8c, 0x1a, 0x59, 0x92, 0xbb, 0xc7, 0x72, 0xc4}}
#define DATAPATH_GUID {0xb289cf9f, 0xf911, 0x41fd, {0x9b, 0xad, 0x2c, 0x92, 0x57, 0x68, 0x86, 0x64}}
#define STORAGE_GUID  {0xe7f2d73c, 0x699a, 0x4606, {0x92, 0xb6, 0xa3, 0x5e, 0x49, 0x27, 0xc4, 0xd4}}

#define PASSWORD_MIN_LEN       6
#define PASSWORD_MAX_LEN       8
#define PASSWORD_STORAGE_SIZE  9


#pragma pack(1)
typedef struct {
  CHAR16 Password[PASSWORD_STORAGE_SIZE];
} VARIABLE_STRUCTURE;
#pragma pack()

#endif
```

可以看到，`password` 元素在內部就是一個字串。我們事先把陣列大小設為 `PASSWORD_STORAGE_SIZE = (PASSWORD_MAX_LEN + 1)`，這樣就能連同字串結尾的空字元一起儲存，方便使用標準字串函式處理密碼資料。

接著編譯並試用這個範例。

可惜，嘗試存取 `password` 元素時會出現以下錯誤。

![password1](password1.png?raw=true "password1")

因此要為元素加上 `flags = INTERACTIVE`。設定這個旗標後，存取元素時（開啟或關閉表單、嘗試變更元素的值）就會呼叫 `EFI_HII_CONFIG_ACCESS_PROTOCOL.Callback()`。

這張表單只有 `password` 一個元素，所以所有回呼都來自它。不過，為了養成好習慣，我們還是在 VFR 中加入 `key = KEY_PASSWORD`。
```
password
  varid = FormData.Password,
  prompt = STRING_TOKEN(PASSWORD_PROMPT),
  help = STRING_TOKEN(PASSWORD_HELP),
  flags = INTERACTIVE,
  key = KEY_PASSWORD,
  minsize = PASSWORD_MIN_LEN,
  maxsize = PASSWORD_MAX_LEN,
endpassword;
```

記得把 `#define KEY_PASSWORD 0x1234` 加入 `UefiLessonsPkg/PasswordForm/Data.h`。

在深入研究回呼程式碼之前，先看一下這個元素的 IFR 程式碼。

# `EFI_IFR_PASSWORD`

Password 元素會產生 `EFI_IFR_PASSWORD` 和 `EFI_IFR_END` 兩個 OpCode，見 `Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/PasswordForm/PasswordForm/DEBUG/Form.lst`。
```
    password
>00000058: 08 91 06 00 07 00 34 12 01 00 00 00 04 06 00 08 00
      varid = FormData.Password,
      prompt = STRING_TOKEN(0x0006),
      help = STRING_TOKEN(0x0007),
      flags = INTERACTIVE,
      key = 0x1234,
      minsize = 6,
      maxsize = 8,
    endpassword;
>00000069: 29 02
```

以下是 `EFI_IFR_PASSWORD` 的定義。
```
EFI_IFR_PASSWORD

Summary:
Creates a password question

Prototype:
#define EFI_IFR_PASSWORD_OP 0x08

typedef struct _EFI_IFR_PASSWORD {
  EFI_IFR_OP_HEADER Header;
  EFI_IFR_QUESTION_HEADER Question;
  UINT16 MinSize;
  UINT16 MaxSize;
} EFI_IFR_PASSWORD;

Members:
Header      The sequence that defines the type of opcode as well as the length of the opcode being defined.
            Header.OpCode = EFI_IFR_PASSWORD_OP
Question    The standard question header
MinSize     The minimum number of characters that can be accepted for this opcode
MaxSize     The maximum number of characters that can be accepted for this opcode

Description:
Creates a password question in the current form.
```

`EFI_IFR_OP_HEADER` 和 `EFI_IFR_QUESTION_HEADER` 已經介紹過多次，`MinSize` 和 `MaxSize` 也很直觀。這裡雖然沒有新內容，但可以確認我們已經看得懂底層的 IFR 程式碼了。

# 回呼程式碼

現在要實作 `EFI_HII_CONFIG_ACCESS_PROTOCOL.Callback()`，正確處理密碼元素。

這種元素比較特殊，UEFI 規格還特別提供了流程圖，說明瀏覽器應如何與含有 `password` 元素的 Driver 溝通。

![flowchart](flowchart.png?raw=true "flowchart")

規格還有流程圖的 `part two`，不過本文使用的 EDK II 版本似乎尚未支援。`part two` 適用於 `password` 元素未設定 `flags = INTERACTIVE` 的情況，前面已經看到，Form Browser 遇到這種情況只會顯示錯誤。

撰寫回呼程式碼之前，先了解 Form Browser 何時、如何呼叫 `Callback()`。

以下是觀察 Form Browser 得到的結果。

- 開啟表單時，密碼元素的 `Callback()` 函式會被呼叫兩次，分別帶入 `Action=EFI_BROWSER_ACTION_FORM_OPEN` 和 `Action=EFI_BROWSER_ACTION_RETRIEVE`。兩次傳入的 `Value` 都是指向空字串 "" 的 String Token。
```
EFI_BROWSER_ACTION_FORM_OPEN (Value="")
EFI_BROWSER_ACTION_RETRIEVE  (Value="")
```
即使密碼已有值，Form Browser 也不會把密碼傳給 `Callback()`。這是一項安全措施。

- 關閉表單時會呼叫一次 `Callback()`，一樣傳入空字串。
```
EFI_BROWSER_ACTION_FORM_CLOSE (Value="")
```

- 其餘的 `Callback()` 呼叫都會帶入 `Action=EFI_BROWSER_ACTION_CHANGING`。


在 `EFI_BROWSER_ACTION_FORM_OPEN` 和 `EFI_BROWSER_ACTION_RETRIEVE` 的回呼中不需要特別處理，因此可以把處理邏輯都放在 `EFI_BROWSER_ACTION_CHANGING` 的分支裡。
```cpp
STATIC
EFI_STATUS
EFIAPI
Callback (
  IN     CONST EFI_HII_CONFIG_ACCESS_PROTOCOL   *This,
  IN     EFI_BROWSER_ACTION                     Action,
  IN     EFI_QUESTION_ID                        QuestionId,
  IN     UINT8                                  Type,
  IN OUT EFI_IFR_TYPE_VALUE                     *Value,
  OUT    EFI_BROWSER_ACTION_REQUEST             *ActionRequest
  )
{
  if ((QuestionId == KEY_PASSWORD) && (Action == EFI_BROWSER_ACTION_CHANGING)) {
     <...>
  }

  return EFI_UNSUPPORTED;
}
```

接著看實際流程。依 UEFI 規格的密碼流程圖，存取密碼元素（嘗試變更密碼）時，瀏覽器會先詢問是否已設定密碼。為此，Form Browser 會呼叫 `Callback()`，傳入的 `Value` 是指向空字串的 String Token。EDK II 的 Form Browser 在這一步使用 `Action=EFI_BROWSER_ACTION_CHANGING`。

先看尚未設定密碼的情況。此時 `Callback()` 應對上述呼叫傳回 `EFI_SUCCESS`。

接著 Form Browser 會提示使用者輸入新密碼。

![password2](password2.png?raw=true "password2")

若輸入有效，Form Browser 會要求再輸入一次以確認密碼。

![password3](password3.png?raw=true "password3")

若輸入有誤（密碼長度小於 `minsize`，或兩次輸入的密碼不同），Form Browser 會呼叫 `Callback()`，這時 `Value` 的值為 0。請注意，這裡的 `Value` 是 String Token，值為 0 時不要呼叫 `HiiGetString` 嘗試取得實際字串。

以下流程圖列出 Form Browser 可能發出的呼叫。
```
   EFI_BROWSER_ACTION_CHANGING  (Value="")
[Callback returns EFI_SUCCESS to say that password is not set yet]
         |
  "Please type in your new password"
         ----------------------------------------------------------------------------
         |                                                                          |
  "Please confirm your new password"                                  "Please enter enough characters"
         |                                                          EFI_BROWSER_ACTION_CHANGING (Token=ZERO)
         |
         ----------------------------------------------------------------------------------------------------------------------------------
         |                                                                          |                                                     |
  EFI_BROWSER_ACTION_CHANGING (Value="<USER INPUT>")                  "Please enter enough characters"                          "Passwords are not the same"
   [Callback sets password and returns EFI_SUCCESS]                 EFI_BROWSER_ACTION_CHANGING (Token=ZERO)                  EFI_BROWSER_ACTION_CHANGING (Token=ZERO)       

```

支援這套邏輯的最簡程式碼如下。
```cpp
EFI_STATUS HandlePasswordInput(EFI_STRING Password)
{
  if (Password[0] == 0) {
    // Form Browser checks if password exists
    if (StrLen(FormStorage.Password) != 0) {
      //TODO
    }
    return EFI_SUCCESS;
  }
  
  // Form Browser sends 'new passwd' to set
  
  if (FormStorage.Password[0] == 0) {
    StrnCpyS(FormStorage.Password, PASSWORD_STORAGE_SIZE, Password, StrLen(Password));
    return EFI_SUCCESS;
  }
}

STATIC
EFI_STATUS
EFIAPI
Callback (
  IN     CONST EFI_HII_CONFIG_ACCESS_PROTOCOL   *This,
  IN     EFI_BROWSER_ACTION                     Action,
  IN     EFI_QUESTION_ID                        QuestionId,
  IN     UINT8                                  Type,
  IN OUT EFI_IFR_TYPE_VALUE                     *Value,
  OUT    EFI_BROWSER_ACTION_REQUEST             *ActionRequest
  )
{
  EFI_STATUS Status;
  if ((QuestionId == KEY_PASSWORD) && (Action == EFI_BROWSER_ACTION_CHANGING)) {
    if (Value->string == 0) {
      return EFI_UNSUPPORTED;
    }

    EFI_STRING Password = HiiGetString(mHiiHandle, Value->string, "en-US");
    Status = HandlePasswordInput(Password);
    FreePool(Password);
    return Status;
  }

  return EFI_UNSUPPORTED;  
}
```

現在可以在瀏覽器中設定初始密碼了。接下來研究已有密碼時，Form Browser 如何呼叫 `Callback()`。

和之前一樣，嘗試存取密碼元素時，瀏覽器會先詢問是否已設定密碼。這次應傳回錯誤。這裡採用 `EFI_ALREADY_STARTED`，也可以使用其他錯誤碼。

接著 Form Browser 會要求使用者輸入目前的密碼。

![password4](password4.png?raw=true "password4")

若長度足夠，瀏覽器會將輸入傳給 `Callback()`。`Callback()` 應檢查輸入是否與舊密碼相符，若相符就傳回 `EFI_SUCCESS`。

接著 Form Browser 會要求使用者輸入新密碼。

![password5](password5.png?raw=true "password5")

若輸入有效，就要求再次輸入以確認。

![password6](password6.png?raw=true "password6")

邏輯和先前相同。若輸入有誤（密碼長度小於 `minsize`，或兩次輸入的密碼不同），Form Browser 會呼叫 `Callback()`，並將 `Value` 設為 0。

再用一張流程圖整理。
```
  EFI_BROWSER_ACTION_CHANGING  (Value="")
[Callback should return EFI_ALREADY_STARTED to say the password is set]
         |
  "Please type in your password" 
         |
         ----------------------------------------------------------------------------
         |                                                                          |
  EFI_BROWSER_ACTION_CHANGING (Value="<USER INPUT>")                      "Please enter enough characters"
[Callback checks if <USER INPUT> equal to current password]
[and returns EFI_SUCCESS on match, EFI_NOT_READY on fail]
         |
         ---------------------------------------------------------------------------
         |                                                                          |
  "Please type in your new password"                                        "Incorrect password"
         |
         ----------------------------------------------------------------------------
         |                                                                          |
  "Please confirm your new password"                                      "Please enter enough characters"
         |                                                             EFI_BROWSER_ACTION_CHANGING (Token=ZERO)
         |                                                        
         ----------------------------------------------------------------------------------------------------------------------------------
         |                                                                          |                                                     |
  EFI_BROWSER_ACTION_CHANGING (Value="<USER INPUT>")                      "Please enter enough characters"                      "Passwords are not the same"
   [Callback sets password and returns EFI_SUCCESS]                    EFI_BROWSER_ACTION_CHANGING (Token=ZERO)               EFI_BROWSER_ACTION_CHANGING (Token=ZERO)   
```

現在 Form Browser 傳入非空字串可能是為了設定新密碼，也可能是為了驗證舊密碼。要正確處理輸入，就得知道流程目前走到哪一步。為此，建立一個全域變數 `BOOLEAN OldPasswordVerified`。
- 初始值設為 `FALSE`。
- 每次使用者輸入有誤，導致 Form Browser 重設流程時，將它設為 `FALSE`。
- 舊密碼驗證成功後，將它設為 `TRUE`。
- 密碼更新成功後，再將它設回 `FALSE`。

依照以上邏輯更新 `HandlePasswordInput()` 的程式碼。
```cpp
BOOLEAN OldPasswordVerified = FALSE;

EFI_STATUS HandlePasswordInput(EFI_STRING Password)
{
  if (Password[0] == 0) {
    // Form Browser checks if password exists
    if (FormStorage.Password[0] != 0) {
      return EFI_ALREADY_STARTED;
    } else {
      return EFI_SUCCESS;
    }
  } else {
    // Form Browser sends password value
    // It can be old password to check or initial/updated password to set

    if (FormStorage.Password[0] == 0) {
      // Set initial password
      StrnCpyS(FormStorage.Password, PASSWORD_STORAGE_SIZE, Password, StrLen(Password));
      return EFI_SUCCESS;
    }

    if (!OldPasswordVerified) {
      // Check old password
      if (StrCmp(Password, FormStorage.Password))
        return EFI_NOT_READY;

      OldPasswordVerified = TRUE;
      return EFI_SUCCESS;
    }

    // Update password
    StrnCpyS(FormStorage.Password, PASSWORD_STORAGE_SIZE, Password, StrLen(Password));
    OldPasswordVerified = FALSE;
    return EFI_SUCCESS;
  }
}
```

使用以下程式碼，就能透過 Form Browser 設定初始密碼，也能更新密碼。

下一課會討論為何不該在儲存區中以明文保存密碼，以及如何改善密碼儲存方式。
