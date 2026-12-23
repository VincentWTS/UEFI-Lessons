# Lesson 69｜VFR 條件關鍵字 `suppressif`、`grayoutif`、`disableif`、`warningif`、`nosubmitif` 與 `inconsistentif`

[回到課程目錄](../../README.md#課程目錄)

本課介紹幾種 VFR 內建的條件敘述。

深入了解這些新關鍵字之前，再看一次目前的表單。

![Before](Before.png?raw=true "Before")

本課會改變表單的外觀，請記住這個畫面，方便稍後比較。

本課的每種內建敘述都需要條件運算式。為了直接展示各元素的效果，範例一律用常數 `TRUE` 作為條件。

# suppressif

如果第一個巢狀物件的運算式求值結果為 TRUE，
suppress 標記就會隱藏內部的物件，讓使用者看不到它們。

這項操作的 opcode 如下。
```
#define EFI_IFR_SUPPRESS_IF_OP 0x0a
```

VFR Token 的定義請參閱 https://edk2-docs.gitbook.io/edk-ii-vfr-specification/2_vfr_description_in_bnf/211_vfr_form_definition#2.11.7.3-vfr-statement-suppressif-definition

以隱藏 `orderedlist` 元素為例。
```
suppressif TRUE;
    orderedlist
      ...
    endlist;
endif;
```

修改後的表單如下。

![SuppressIf](SuppressIf.png?raw=true "SuppressIf")

使用者已經看不到這個元素了。

`suppressif` 也可以用來隱藏 Question 中的個別選項。

例如，目前的 `oneof` Question 如下。

![SuppressIf_oneof1](SuppressIf_oneof1.png?raw=true "SuppressIf_oneof1")

在第 3 個選項外加上 `suppressif`。
```
oneof
  varid = FormData.OneOfValue,
  prompt = STRING_TOKEN(ONEOF_PROMPT),
  help = STRING_TOKEN(ONEOF_HELP),
  option text = STRING_TOKEN(ONEOF_OPTION1), value = 0x00, flags = 0;
  option text = STRING_TOKEN(ONEOF_OPTION2), value = 0x33, flags = 0;
  suppressif TRUE;
  option text = STRING_TOKEN(ONEOF_OPTION3), value = 0x55, flags = 0;
  endif;
endoneof;
```

這個選項就不會出現在清單中。

![SuppressIf_oneof2](SuppressIf_oneof2.png?raw=true "SuppressIf_oneof2")

# grayoutif

如果第一個巢狀物件的運算式求值結果為 TRUE，內部的所有敘述或 Question 都會呈現灰色，外觀與其他項目不同，也無法選取。

這項操作的 opcode 如下。
```
#define EFI_IFR_GRAY_OUT_IF_OP 0x19
```

VFR Token 的定義請參閱 https://edk2-docs.gitbook.io/edk-ii-vfr-specification/2_vfr_description_in_bnf/211_vfr_form_definition#2.11.7.4-vfr-statement-grayoutif-definition


試著讓 `orderedlist` 元素變成灰色。
```
grayoutif TRUE;
    orderedlist
      ...
    endlist;
endif;
```

這個元素就會像副標題一樣無法選取。

![GrayoutIf](GrayoutIf.png?raw=true "GrayoutIf")

# disableif

如果第一個巢狀物件的運算式求值結果為 TRUE，就會略過內部的所有敘述、Question、選項和運算式。

這項操作的 opcode 如下。
```
#define EFI_IFR_DISABLE_IF_OP 0x1E
```

VFR Token 的定義請參閱 https://edk2-docs.gitbook.io/edk-ii-vfr-specification/2_vfr_description_in_bnf/211_vfr_form_definition#2.11.7.2-vfr-statement-disalbeif-definition

試著停用 `orderedlist` 元素。
```
disableif TRUE;
    orderedlist
      ...
    endlist;
endif
```

在這個條件下，表單外觀和 `suppressif` 範例相同，畫面上看不到這個元素。

![DisableIf](DisableIf.png?raw=true "DisableIf")

# warningif

為 Question 建立驗證運算式和警告訊息。

這項操作的 opcode 如下。
```
#define EFI_IFR_WARNING_IF_OP 0x63
```

VFR Token 的定義請參閱 https://edk2-docs.gitbook.io/edk-ii-vfr-specification/2_vfr_description_in_bnf/211_vfr_form_definition#2.11.6.1.7-vfr-question-tag-warningif-definition-vfrstatement


這個內建敘述要放在 Question 裡。將它加入 `orderedlist`。
```
orderedlist
  varid = FormData.OrderedListValue,
  prompt = STRING_TOKEN(ORDERED_LIST_PROMPT),
  help = STRING_TOKEN(ORDERED_LIST_HELP),
  option text = STRING_TOKEN(ORDERED_LIST_OPTION1), value = 0x0A, flags = 0;
  option text = STRING_TOKEN(ORDERED_LIST_OPTION2), value = 0x0B, flags = 0;
  option text = STRING_TOKEN(ORDERED_LIST_OPTION3), value = 0x0C, flags = 0;
  warningif
    prompt = STRING_TOKEN(WARNING_IF_PROMPT),
    TRUE
  endif;
endlist;
```

在 `UefiLessonsPkg/HIIFormDataElements/Strings.uni` 加入新字串。
```
#string WARNING_IF_PROMPT      #language en-US  "WarningIf prompt"
```

變更變數後按 `enter`，就會顯示警告訊息。

![WarningIf](WarningIf.png?raw=true "WarningIf")

請注意，即使忽略警告，仍然可以按 `F10` 儲存變更後的資料。

`warningif` 可以設定警告訊息的顯示時間。
```
warningif
  prompt = STRING_TOKEN(WARNING_IF_PROMPT),
  timeout = 5,
  TRUE
endif;
```

本例的警告會在 5 秒後消失，使用者也可以提早按鍵確認變更。彈出視窗中會顯示倒數計時。

![WarningIf_timeout](WarningIf_timeout.png?raw=true "WarningIf_timeout")

# nosubmitif

建立一個在提交表單時才求值的條件運算式。若結果為 TRUE，就會顯示 Error 指定的錯誤訊息，並阻止使用者提交表單。

這項操作的 opcode 如下。
```
#define EFI_IFR_NO_SUBMIT_IF_OP 0x10
```

VFR Token 的定義請參閱 https://edk2-docs.gitbook.io/edk-ii-vfr-specification/2_vfr_description_in_bnf/211_vfr_form_definition#2.11.6.1.2-vfr-question-tag-nosubmitif-definition

這個內建敘述要放在 Question 裡。將它加入 `orderedlist`。
```
orderedlist
  varid = FormData.OrderedListValue,
  prompt = STRING_TOKEN(ORDERED_LIST_PROMPT),
  help = STRING_TOKEN(ORDERED_LIST_HELP),
  option text = STRING_TOKEN(ORDERED_LIST_OPTION1), value = 0x0A, flags = 0;
  option text = STRING_TOKEN(ORDERED_LIST_OPTION2), value = 0x0B, flags = 0;
  option text = STRING_TOKEN(ORDERED_LIST_OPTION3), value = 0x0C, flags = 0;
  nosubmitif
    prompt = STRING_TOKEN(NOSUBMIT_IF_PROMPT),
    TRUE
  endif;
endlist;
```

在 `UefiLessonsPkg/HIIFormDataElements/Strings.uni` 加入新字串。
```
#string NOSUBMIT_IF_PROMPT     #language en-US  "NoSubmitIf prompt"
```

使用這段程式碼後，仍然可以修改變數並按 `enter`。表單會顯示新值和 `Configuration changed` 訊息，但提交表單（`F10`）時會失敗。只要 `nosubmitif` 條件的求值結果為 `TRUE`，就無法儲存變數。

![NosubmitIf](NosubmitIf.png?raw=true "NosubmitIf")

# inconsistentif

為 Question 建立驗證運算式和錯誤訊息。表單內容不一致時，應阻止使用者提交結果。

VFR Token 的定義請參閱 https://edk2-docs.gitbook.io/edk-ii-vfr-specification/2_vfr_description_in_bnf/211_vfr_form_definition#2.11.6.1.1-vfr-question-tag-inconsistentif-definition

這項操作的 opcode 如下。
```
#define EFI_IFR_INCONSISTENT_IF_OP 0x011
```

這個內建敘述要放在 Question 裡。將它加入 `orderedlist`。
```
orderedlist
  varid = FormData.OrderedListValue,
  prompt = STRING_TOKEN(ORDERED_LIST_PROMPT),
  help = STRING_TOKEN(ORDERED_LIST_HELP),
  option text = STRING_TOKEN(ORDERED_LIST_OPTION1), value = 0x0A, flags = 0;
  option text = STRING_TOKEN(ORDERED_LIST_OPTION2), value = 0x0B, flags = 0;
  option text = STRING_TOKEN(ORDERED_LIST_OPTION3), value = 0x0C, flags = 0;
  inconsistentif
    prompt = STRING_TOKEN(INCONSISTENT_IF_PROMPT),
    TRUE
  endif;
endlist;
```

在 `UefiLessonsPkg/HIIFormDataElements/Strings.uni` 加入新字串。
```
#string INCONSISTENT_IF_PROMPT #language en-US  "InconsistentIf prompt"
```

如果新值會讓 `inconsistentif` 的求值結果為 TRUE，表單就會立即跳出訊息並保留原值。

![InconsistentIf](InconsistentIf.png?raw=true "InconsistentIf")
