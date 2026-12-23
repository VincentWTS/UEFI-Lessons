# UEFI Configuration Language 7｜為表單元素加入關鍵字，使用 `EFI_CONFIG_KEYWORD_HANDLER_PROTOCOL.SetData()` 函式修改關鍵字對應的資料

[回到課程目錄](../../README.md#課程目錄)

這一課要探討如何變更有對應關鍵字的表單元素。

我們先在自己的應用程式加入關鍵字，這樣就不用改動系統變數。

# 為表單元素加入關鍵字

以 `HIIFormDataElements` 這個 Driver 為例。加入關鍵字很簡單，只需修改 UNI 檔（這裡是 `Strings.uni`）。

首先新增 Namespace ID。做法是新增一個語言定義，識別碼格式為 `x-UEFI-*`。這裡使用 `x-UEFI-OEM`。語言的顯示文字不影響結果，先填入 `"OEM_NameSpace"`。
```
#langdef x-UEFI-OEM "OEM_NameSpace"
```

接著，針對每個要用關鍵字存取的表單元素，在提示文字中加入 `#language x-UEFI-OEM "<...>"` 對應的譯文。例如替 Checkbox、Numeric 和 String 元素加入關鍵字。
```
...
#string CHECKBOX_PROMPT        #language en-US  "Checkbox prompt"
                               #language x-UEFI-OEM  "CheckboxKey"
#string NUMERIC_PROMPT         #language en-US  "Numeric prompt"
                               #language x-UEFI-OEM  "NumericKey"
#string STRING_PROMPT          #language en-US  "String prompt"
                               #language x-UEFI-OEM  "StringKey"
...
```
這些譯文就是各元素的關鍵字。關鍵字名稱中也可以包含空格 `" "`。

建置更新後的 Driver，並在 UEFI Shell 載入。為了區隔各課範例，我另外建立了 `HIIFormDataElementsWithKeywords` 這個 Driver，內容就是複製 `HIIFormDataElements.efi` 再套用上述修改。
```
FS0:\> load HIIFormDataElementsWithKeywords.efi
Image 'FS0:\HIIFormDataElementsWithKeywords.efi' loaded at 6880000 - Success
```

現在用 `HIIKeyword` 應用程式列出新 Namespace 的所有鍵。
```
FS0:\> HIIKeyword.efi get "NAMESPACE=x-UEFI-OEM" ""
Response: NAMESPACE=x-UEFI-OEM&PATH=0104140075f599c2ddf17d4db7aae5064b3ecbd77fff0400&KEYWORD=CheckboxKey&VALUE=00&NAMESPACE=x-UEFI-OEM&PATH=0104140075f599c2ddf17d4db7aae5064b3ecbd77fff0400&KEYWORD=NumericKey&VALUE=0000&NAMESPACE=x-UEFI-OEM&PATH=0104140075f599c2ddf17d4db7aae5064b3ecbd77fff0400&KEYWORD=StringKey&VALUE=000000<...>


NAMESPACE=x-UEFI-OEM
PATH=0104140075f599c2ddf17d4db7aae5064b3ecbd77fff0400 (VenHw(C299F575-F1DD-4D7D-B7AA-E5064B3ECBD7))
KEYWORD=CheckboxKey
VALUE=00
00                                               | .

NAMESPACE=x-UEFI-OEM
PATH=0104140075f599c2ddf17d4db7aae5064b3ecbd77fff0400 (VenHw(C299F575-F1DD-4D7D-B7AA-E5064B3ECBD7))
KEYWORD=NumericKey
VALUE=0000
00 00                                            | ..

NAMESPACE=x-UEFI-OEM
PATH=0104140075f599c2ddf17d4db7aae5064b3ecbd77fff0400 (VenHw(C299F575-F1DD-4D7D-B7AA-E5064B3ECBD7))
KEYWORD=StringKey
VALUE=0000000000000000000000000000000000000000
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  | ................
00 00 00 00                                      | ....

```

確認也能存取個別鍵。
```
FS0:\> HIIKeyword.efi get "NAMESPACE=x-UEFI-OEM" "KEYWORD=NumericKey"
Response: NAMESPACE=x-UEFI-OEM&PATH=0104140075f599c2ddf17d4db7aae5064b3ecbd77fff0400&KEYWORD=NumericKey&VALUE=0000


NAMESPACE=x-UEFI-OEM
PATH=0104140075f599c2ddf17d4db7aae5064b3ecbd77fff0400 (VenHw(C299F575-F1DD-4D7D-B7AA-E5064B3ECBD7))
KEYWORD=NumericKey
VALUE=0000
00 00                                            | ..

```

# 使用 `EFI_CONFIG_KEYWORD_HANDLER_PROTOCOL.SetData()` 修改關鍵字對應的資料

現在為 `HIIKeyword` 應用程式加入修改關鍵字資料的功能。這需要用到 `SetData()` 函式，由 `EFI_CONFIG_KEYWORD_HANDLER_PROTOCOL` 提供。
```cpp
EFI_KEYWORD_HANDLER_PROTOCOL.SetData()

Summary:
Set the data associated with a particular configuration namespace keyword.

Prototype:

typedef
EFI_STATUS
(EFIAPI *EFI_KEYWORD_HANDLER _SET_DATA) (
 IN EFI_KEYWORD_HANDLER_PROTOCOL *This,
 IN CONST EFI_STRING KeywordString,
 OUT EFI_STRING *Progress,
 OUT UINT32 *ProgressErr
 );

Parameters:
This 		Pointer to the EFI_KEYWORD_HANDLER _PROTOCOL instance.
KeywordString 	A null-terminated string in <MultiKeywordResp> format.
Progress 	On return, points to a character in the KeywordString. Points to the string’s NULL terminator if the request was successful.
		Points to the most recent ‘&’ before the first failing name / value pair (or the beginning of the string if the failure is in the first name / value pair) if the request was not successful.
ProgressErr 	If during the processing of the KeywordString there was a failure, this parameter gives additional information about the possible source of the problem.

Description:
This function accepts a <MultiKeywordResp> formatted string, finds the associated keyword owners, creates a <MultiConfigResp> string from it and forwards it to the EFI_HII_ROUTING_PROTOCOL.RouteConfig function.
```

程式的呼叫方式更新如下。
```cpp
VOID Usage()
{
  Print(L"Usage:\n");
  Print(L"HIIKeyword get <NamespaceStr> <KeywordStr>\n");
  Print(L"HIIKeyword set <KeywordStr>\n");
}
```

實作比 `HIIKeyword get <...>` 還簡單。
```cpp
EFI_STRING Progress;
UINT32 ProgressErr;
if (!StrCmp(Argv[1], L"get")) {
  <...>
} else if (!StrCmp(Argv[1], L"set")) {
  if (Argc != 3) {
    Print(L"Wrong argument!\n");
    Usage();
    return EFI_INVALID_PARAMETER;
  }
  Status = gHiiConfigKeywordHandler->SetData(gHiiConfigKeywordHandler,
                                             Argv[2],
                                             &Progress,
                                             &ProgressErr);
  if (StrCmp(Progress, L'\0')) {
    Print(L"Part of string was unparsed %s\n", Progress);
  }
  if (ProgressErr) {
    Print(L"Error! ProgressErr=%s\n", ProgressErrorStr(ProgressErr));
  }
  if (EFI_ERROR(Status)) {
    Print(L"Error! SetData returned %r\n", Status);
    return Status;
  }
} else {
  Print(L"Wrong argument!\n");
  Usage();
  return EFI_INVALID_PARAMETER;
}
```

重新建置 `HIIKeyword.efi` 並測試新功能。先載入自訂的表單 Driver。
```
FS0:\> load HIIFormDataElementsWithKeywords.efi
Image 'FS0:\HIIFormDataElementsWithKeywords.efi' loaded at 6880000 - Success
```
接著用 `HIIKeyword.efi` 試著將 Numeric 元素的值改為 7。
```
FS0:\> HIIKeyword.efi set "NAMESPACE=x-UEFI-OEM&KEYWORD=NumericKey&VALUE=0007"
```
確認修改成功。
```
FS0:\> HIIKeyword.efi get "NAMESPACE=x-UEFI-OEM" "KEYWORD=NumericKey"
Response: NAMESPACE=x-UEFI-OEM&PATH=0104140075f599c2ddf17d4db7aae5064b3ecbd77fff0400&KEYWORD=NumericKey&VALUE=0007


NAMESPACE=x-UEFI-OEM
PATH=0104140075f599c2ddf17d4db7aae5064b3ecbd77fff0400 (VenHw(C299F575-F1DD-4D7D-B7AA-E5064B3ECBD7))
KEYWORD=NumericKey
VALUE=0007
07 00                                            | ..
```

也可以到 Form Browser 查看。

![1](1.png?raw=true "1")

請注意，和 `RouteConfig()` 一樣，透過 `EFI_CONFIG_KEYWORD_HANDLER_PROTOCOL.SetData()` 修改資料時，部分 VFR 檢查不會生效。例如目前 Numeric 的範圍即使限定為 `0..10`，
```
numeric
  ...
  minimum = 0,
  maximum = 10,
  ...
endnumeric;
```
仍然可以像這樣將值改成 `0xABCD`。
```
FS0:\> HIIKeyword.efi set "NAMESPACE=x-UEFI-OEM&KEYWORD=NumericKey&VALUE=ABCD"
```
同樣可以用我們的程式確認更新後的值。
```
FS0:\> HIIKeyword.efi get "NAMESPACE=x-UEFI-OEM" "KEYWORD=NumericKey"
Response: NAMESPACE=x-UEFI-OEM&PATH=0104140075f599c2ddf17d4db7aae5064b3ecbd77fff0400&KEYWORD=NumericKey&VALUE=abcd


NAMESPACE=x-UEFI-OEM
PATH=0104140075f599c2ddf17d4db7aae5064b3ecbd77fff0400 (VenHw(C299F575-F1DD-4D7D-B7AA-E5064B3ECBD7))
KEYWORD=NumericKey
VALUE=abcd
CD AB                                            | ..
```
也可以用 Form Browser 確認。

![2](2.png?raw=true "2")

