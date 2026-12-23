# Varstore 6｜edk2 的快顯視窗，使用 `EFI_HII_POPUP_PROTOCOL.CreatePopup()` 與 `CreatePopUp` 函式建立快顯視窗

[回到課程目錄](../../README.md#課程目錄)

先前我們用 `DEBUG` 巨集觀察 `EFI_HII_CONFIG_ACCESS_PROTOCOL.Callback()` 函式的呼叫時機。這樣做有點麻煩，必須用 DEBUG 模式建置 Driver，還得一直查看 OVMF 紀錄中的訊息。這次來學習如何在 EDK II 建立彈出視窗。

UEFI 規格為此定義了以下 Protocol。
```
EFI_HII_POPUP_PROTOCOL

Summary:
This protocol provides services to display a popup window.
The protocol is typically produced by the forms browser and consumed by a driver’s callback handler.

GUID
#define EFI_HII_POPUP_PROTOCOL_GUID  { 0x4311edc0, 0x6054, 0x46d4, { 0x9e, 0x40, 0x89, 0x3e, 0xa9, 0x52, 0xfc, 0xcc } }

Protocol Interface Structure:
typedef struct {
 UINT64 Revision;
 EFI_HII_CREATE_POPUP CreatePopup;
} EFI_HII_POPUP_PROTOCOL;

Parameters:
Revision      Protocol revision
CreatePopup   Displays a popup window
```

目前 `Revision` 的值為 1。我們需要的函式是 `CreatePopup()`。
```
EFI_HII_POPUP_PROTOCOL.CreatePopup()

Summary:
Displays a popup window.

Prototype:
typedef
EFI_STATUS
(EFIAPI * EFI_HII_CREATE_POPUP) (
 IN EFI_HII_POPUP_PROTOCOL *This,
 IN EFI_HII_POPUP_STYLE PopupStyle,
 IN EFI_HII_POPUP_TYPE PopupType,
 EFI_HII_HANDLE HiiHandle
 IN EFI_STRING_ID Message,
 OUT EFI_HII_POPUP_SELECTION *UserSelection OPTIONAL,
);

Parameters:
This            A pointer to the EFI_HII_POPUP_PROTOCOL instance.
PopupStyle      Popup style to use
PopupType       Type of the popup to display
HiiHandle       HII handle of the string pack containing Message
Message         A message to display in the popup box.
UserSelection   User selection

Description:
The CreatePopup() function displays a modal message box that contains string specified by Message. Explicit line break characters can be used to specify a multi-line message. A popup window may contain user selectable options. The option selected by a user is returned via an optional UserSelection parameter.
```

這個函式建立的彈出視窗大致如下。
```
  +-------------------------------------------+
  |            ERROR/WARNING/INFO             |
  |-------------------------------------------|
  |              popup messages               |
  |                                           |
  |          user selectable options          |
  +-------------------------------------------+
```

彈出視窗有 3 種樣式（`PopupStyle` 引數），分別為 Info、Warning 和 Error。
```cpp
typedef enum {
 EfiHiiPopupStyleInfo,
 EfiHiiPopupStyleWarning,
 EfiHiiPopupStyleError
} EFI_HII_POPUP_STYLE;
```

視窗類型有 4 種（`PopupType` 引數），分別為 Ok、Ok-Cancel、Yes-No 和 Yes-No-Cancel。
```cpp
typedef enum {
 EfiHiiPopupTypeOk,
 EfiHiiPopupTypeOkCancel,
 EfiHiiPopupTypeYesNo,
 EfiHiiPopupTypeYesNoCancel
} EFI_HII_POPUP_TYPE;
```

依使用者選擇的選項，輸出參數 `UserSelection` 會是下列值之一。
```cpp
typedef enum {
 EfiHiiPopupSelectionOk,
 EfiHiiPopupSelectionCancel,
 EfiHiiPopupSelectionYes,
 EfiHiiPopupSelectionNo
} EFI_HII_POPUP_SELECTION;
```

函式實作可參考 [https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/DisplayEngineDxe/Popup.c](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/DisplayEngineDxe/Popup.c)。

現在修改 Driver，將 `DEBUG` 巨集的輸出改為彈出視窗。我們把相關功能封裝在 `HIIPopupCallbackInfo` 函式裡。
```cpp
STATIC
EFI_STATUS
EFIAPI
Callback (
  IIN     CONST EFI_HII_CONFIG_ACCESS_PROTOCOL   *This,
  IN     EFI_BROWSER_ACTION                     Action,
  IN     EFI_QUESTION_ID                        QuestionId,
  IN     UINT8                                  Type,
  IN OUT EFI_IFR_TYPE_VALUE                     *Value,
  OUT    EFI_BROWSER_ACTION_REQUEST             *ActionRequest
  )
{
  //DEBUG ((EFI_D_INFO, "Callback: Action=%s, QuestionId=0x%04x, Type=%s, Value=", ActionToStr(Action), QuestionId, TypeToStr(Type)));
  //DebugCallbackValue(Type, Value);

  HIIPopupCallbackInfo(Action, QuestionId, Type, Value);

  return EFI_UNSUPPORTED;
}
```

先前用另一個 `DEBUG` 敘述（藏在 `DebugCallbackValue` 裡）印出 `Value` 的做法在這裡行不通，因為 `EFI_HII_POPUP_PROTOCOL.CreatePopup()` 只能接受一個字串。因此要寫一個 `CallbackValueToStr` 函式，用 `UnicodeSPrint` 產生字串。透過引數傳回字串，記憶體的配置與釋放由呼叫端負責。
```cpp
VOID CallbackValueToStr(UINT8 Type, EFI_IFR_TYPE_VALUE *Value, EFI_STRING* ValueStr, UINTN ValueStrSize)
{
  switch (Type) {
    case EFI_IFR_TYPE_NUM_SIZE_8:
      UnicodeSPrint(*ValueStr, ValueStrSize, L"%d", Value->u8);
      break;
    case EFI_IFR_TYPE_NUM_SIZE_16:
      UnicodeSPrint(*ValueStr, ValueStrSize, L"%d", Value->u16);
      break;
    case EFI_IFR_TYPE_NUM_SIZE_32:
      UnicodeSPrint(*ValueStr, ValueStrSize, L"%d", Value->u32);
      break;
    case EFI_IFR_TYPE_NUM_SIZE_64:
      UnicodeSPrint(*ValueStr, ValueStrSize, L"%ld", Value->u64);
      break;
    case EFI_IFR_TYPE_BOOLEAN:
      UnicodeSPrint(*ValueStr, ValueStrSize, L"%d", Value->b);
      break;
    case EFI_IFR_TYPE_TIME:
      UnicodeSPrint(*ValueStr, ValueStrSize, L"%02d:%02d:%02d", Value->time.Hour, Value->time.Minute, Value->time.Second);
      break;
    case EFI_IFR_TYPE_DATE:
      UnicodeSPrint(*ValueStr, ValueStrSize, L"%04d/%02d/%02d", Value->date.Year, Value->date.Month, Value->date.Day);
      break;
    case EFI_IFR_TYPE_STRING:
      if (Value->string)
        UnicodeSPrint(*ValueStr, ValueStrSize, L"%s", HiiGetString(mHiiHandle, Value->string, "en-US"));
      else
        UnicodeSPrint(*ValueStr, ValueStrSize, L"NO STRING!");
      break;
    default:
      UnicodeSPrint(*ValueStr, ValueStrSize, L"Unknown");
      break;
  }
}
```

接著實作 `HIIPopupCallbackInfo`。先找到 `EFI_HII_POPUP_PROTOCOL`。
```cpp
EFI_STATUS Status;
EFI_HII_POPUP_PROTOCOL* HiiPopup;
Status = gBS->LocateProtocol(&gEfiHiiPopupProtocolGuid,
                             NULL,
                             (VOID **)&HiiPopup);
if (EFI_ERROR(Status)) {
  DEBUG ((EFI_D_ERROR, "Error! Can't find EFI_HII_POPUP_PROTOCOL\n"));
  return;
}
```
記得加入必要的標頭檔。
```
#include <Protocol/HiiPopup.h>
```
並將 `gEfiHiiPopupProtocolGuid` 加入 Driver 的 INF 檔。
```
[Protocols]
  ...
  gEfiHiiPopupProtocolGuid
```

接著建立彈出視窗要顯示的字串。因為函式接受的引數是 `EFI_STRING_ID`，所以要在 `Strings.uni` 檔新增一個字串。
```
#string POPUP_MESSAGE               #language en-US "Popup message"
```
用 `HiiSetString` 動態填入字串內容。
```cpp
  UINTN Size = 300;
  EFI_STRING ValueStr = AllocateZeroPool(Size);
  CallbackValueToStr(Type, Value, &ValueStr, Size);
  EFI_STRING PopupStr = AllocateZeroPool(Size);
  UnicodeSPrint(PopupStr, Size, L"Callback:\nAction=%s\nQuestionId=0x%04x\nType=%s\nValue=%s", ActionToStr(Action), QuestionId, TypeToStr(Type), ValueStr);
  FreePool(ValueStr);
  HiiSetString(mHiiHandle, STRING_TOKEN(POPUP_MESSAGE), PopupStr, NULL);

  <...>

  FreePool(PopupStr);
```

引數都準備好了，可以呼叫 `CreatePopup`。
```cpp
  EFI_HII_POPUP_SELECTION UserSelection;
  Status = HiiPopup->CreatePopup(HiiPopup,
                                 EfiHiiPopupStyleInfo,
                                 EfiHiiPopupTypeOkCancel,
                                 mHiiHandle,
                                 STRING_TOKEN(POPUP_MESSAGE),
                                 &UserSelection
                                );
```

以下是 `HIIPopupCallbackInfo` 的完整程式碼。
```cpp
VOID HIIPopupCallbackInfo(EFI_BROWSER_ACTION Action, EFI_QUESTION_ID QuestionId, UINT8 Type, EFI_IFR_TYPE_VALUE* Value)
{
  EFI_STATUS Status;
  EFI_HII_POPUP_PROTOCOL* HiiPopup;
  Status = gBS->LocateProtocol(&gEfiHiiPopupProtocolGuid,
                               NULL,
                               (VOID **)&HiiPopup);
  if (EFI_ERROR(Status)) {
    DEBUG ((EFI_D_ERROR, "Error! Can't find EFI_HII_POPUP_PROTOCOL\n"));
    return;
  }

  UINTN Size = 300;
  EFI_STRING ValueStr = AllocateZeroPool(Size);
  CallbackValueToStr(Type, Value, &ValueStr, Size);
  EFI_STRING PopupStr = AllocateZeroPool(Size);
  UnicodeSPrint(PopupStr, Size, L"Callback:\nAction=%s\nQuestionId=0x%04x\nType=%s\nValue=%s", ActionToStr(Action), QuestionId, TypeToStr(Type), ValueStr);
  FreePool(ValueStr);
  HiiSetString(mHiiHandle, STRING_TOKEN(POPUP_OK_MESSAGE), PopupStr, NULL);

  EFI_HII_POPUP_SELECTION UserSelection;
  Status = HiiPopup->CreatePopup(HiiPopup,
                                 EfiHiiPopupStyleInfo,
                                 EfiHiiPopupTypeOk,
                                 mHiiHandle,
                                 STRING_TOKEN(POPUP_OK_MESSAGE),
                                 &UserSelection
                                );
  FreePool(PopupStr);
  if (EFI_ERROR(Status)) {
    DEBUG ((EFI_D_ERROR, "Error! Can't create popup, %r\n", Status));
    return;
  }
}
```

這裡用 `EfiHiiPopupStyleInfo` 和 `EfiHiiPopupTypeOk` 設定彈出視窗的樣式和類型。

還記得這個例子中第一次執行的回呼嗎？
```
Callback: Action=EFI_BROWSER_ACTION_FORM_OPEN, QuestionId=0x5555, Type=EFI_IFR_TYPE_BOOLEAN, Value=0
```
改用彈出視窗後，訊息顯示如下。可以看到，Form Browser 在繪製表單之前就已經顯示了這則訊息。

![popup1](popup1.png?raw=true "popup1")

`EfiHiiPopupStyleInfo`、`EfiHiiPopupStyleWarning` 和 `EfiHiiPopupStyleError` 的外觀差異不大，只有視窗標題會改變。

例如，同一個彈出視窗採用 `EfiHiiPopupStyleWarning` 樣式時如下。

![popup2](popup2.png?raw=true "popup2")

改用 `EfiHiiPopupStyleError` 樣式時如下。

![popup3](popup3.png?raw=true "popup3")

切換 `EfiHiiPopupTypeOk`、`EfiHiiPopupTypeOkCancel`、`EfiHiiPopupTypeYesNo` 和 `EfiHiiPopupTypeYesNoCancel` 這四種類型，會改變視窗底部可供使用者選擇的選項。例如 `EfiHiiPopupTypeOkCancel` 顯示如下。

![popup4](popup4.png?raw=true "popup4")

你應該也能想像 `EfiHiiPopupTypeYesNo` 和 `EfiHiiPopupTypeYesNoCancel` 的樣子。要知道使用者選了哪一項，只需檢查輸出參數 `EFI_HII_POPUP_SELECTION UserSelection`。


# `CreatePopUp` 函式與 `UefiLib.h`

在 UEFI 規格引入 `EFI_HII_POPUP_PROTOCOL.CreatePopup()` 函式之前，EDK II 已經在 [`UefiLib`](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Library/UefiLib.h) 定義了自己的彈出視窗函式 `CreatePopUp`，這個函式不屬於 UEFI 規格。

```cpp
/**
  Draws a dialog box to the console output device specified by
  ConOut defined in the EFI_SYSTEM_TABLE and waits for a keystroke
  from the console input device specified by ConIn defined in the
  EFI_SYSTEM_TABLE.

  If there are no strings in the variable argument list, then ASSERT().
  If all the strings in the variable argument list are empty, then ASSERT().

  @param[in]   Attribute  Specifies the foreground and background color of the popup.
  @param[out]  Key        A pointer to the EFI_KEY value of the key that was
                          pressed.  This is an optional parameter that may be NULL.
                          If it is NULL then no wait for a keypress will be performed.
  @param[in]  ...         The variable argument list that contains pointers to Null-
                          terminated Unicode strings to display in the dialog box.
                          The variable argument list is terminated by a NULL.

**/
VOID
EFIAPI
CreatePopUp (
  IN  UINTN          Attribute,
  OUT EFI_INPUT_KEY  *Key       OPTIONAL,
  ...
  )
```
有興趣可以查看[函式實作](https://github.com/tianocore/edk2/blob/master/MdePkg/Library/UefiLib/Console.c)。

兩個函式的原型不同，適用情境也不同。`EFI_HII_POPUP_PROTOCOL.CreatePopup()` 與 HII 架構緊密整合，呼叫時需要有 `EFI_STRING_ID`，且必須來自某個 `EFI_HII_HANDLE`。這樣可以支援多語系字串，卻也讓簡單的主控台 `UEFI_APPLICATION` 較難使用它。

`CreatePopUp` 提供另一種控制彈出視窗的方式。它沒有內建的選項，但可以得知使用者實際按了哪個鍵，也能更細緻地控制視窗配色。

色彩的定義見 [https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Protocol/SimpleTextOut.h](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Protocol/SimpleTextOut.h)。可選的顏色如下。
```cpp
#define EFI_BLACK        0x00
#define EFI_BLUE         0x01
#define EFI_GREEN        0x02
#define EFI_CYAN         0x03
#define EFI_RED          0x04
#define EFI_MAGENTA      0x05
#define EFI_BROWN        0x06
#define EFI_LIGHTGRAY    0x07
#define EFI_BRIGHT       0x08
#define EFI_DARKGRAY     0x08
#define EFI_LIGHTBLUE    0x09
#define EFI_LIGHTGREEN   0x0A
#define EFI_LIGHTCYAN    0x0B
#define EFI_LIGHTRED     0x0C
#define EFI_LIGHTMAGENTA 0x0D
#define EFI_YELLOW       0x0E
#define EFI_WHITE        0x0F
```
可以用以下巨集搭配不同的前景色和背景色。
```
#define EFI_TEXT_ATTR(Foreground, Background)  ((Foreground) | ((Background) << 4))
```

若不想使用 `EFI_TEXT_ATTR` 巨集，也有單獨定義的背景色常數。
```cpp
#define EFI_BACKGROUND_BLACK     0x00
#define EFI_BACKGROUND_BLUE      0x10
#define EFI_BACKGROUND_GREEN     0x20
#define EFI_BACKGROUND_CYAN      0x30
#define EFI_BACKGROUND_RED       0x40
#define EFI_BACKGROUND_MAGENTA   0x50
#define EFI_BACKGROUND_BROWN     0x60
#define EFI_BACKGROUND_LIGHTGRAY 0x70
```

使用 `(EFI_WHITE | EFI_BACKGROUND_BLACK)` 或 `EFI_TEXT_ATTR(EFI_WHITE, EFI_BLACK)` 可以得到相同結果。EDK II 程式碼中較少使用 `EFI_TEXT_ATTR` 巨集。我猜可能是因為看到 `EFI_TEXT_ATTR(EFI_WHITE, EFI_BLACK)` 這種寫法時，很難記住哪個引數是前景色、哪個是背景色。

接著試用 `CreatePopUp` 函式。有兩點要注意。

- 使用者按下任意鍵，函式就會返回。如果只想回應 Enter 鍵，就要檢查 `EFI_INPUT_KEY` 引數傳回的值，做法如下。
```cpp
  EFI_INPUT_KEY Key;
  ...
  do {
    CreatePopUp(..., &Key, ...);
  } while (Key.UnicodeChar != CHAR_CARRIAGE_RETURN);
```
- 函式無法正確顯示含有 `\n` 的多行字串。若要顯示多行訊息，請將每一行分別當作引數傳入，最後以 `NULL` 結尾。

依照這兩點來寫 `PopupCallbackInfo` 函式，並在其中呼叫 `CreatePopUp`。
```cpp
VOID PopupCallbackInfo(EFI_BROWSER_ACTION Action, EFI_QUESTION_ID QuestionId, UINT8 Type, EFI_IFR_TYPE_VALUE* Value)
{
  EFI_INPUT_KEY Key;

  UINTN Size = 100;
  EFI_STRING ActionStr = AllocateZeroPool(Size);
  EFI_STRING QuestionIdStr = AllocateZeroPool(Size);
  EFI_STRING TypeStr = AllocateZeroPool(Size);
  EFI_STRING ValueStr = AllocateZeroPool(Size);
  EFI_STRING ValStr = AllocateZeroPool(Size);
  CallbackValueToStr(Type, Value, &ValStr, Size);
  UnicodeSPrint(ActionStr, Size, L"Action=%s", ActionToStr(Action));
  UnicodeSPrint(QuestionIdStr, Size, L"QuestionId=0x%04x", QuestionId);
  UnicodeSPrint(TypeStr, Size, L"Type=%s", TypeToStr(Type));
  UnicodeSPrint(ValueStr, Size, L"Value=%s", ValStr);
  do {
    CreatePopUp(EFI_TEXT_ATTR(EFI_LIGHTGRAY, EFI_BLUE), &Key, L"Callback:", ActionStr, QuestionIdStr, TypeStr, ValueStr, NULL);
  } while (Key.UnicodeChar != CHAR_CARRIAGE_RETURN);

  FreePool(ActionStr);
  FreePool(QuestionIdStr);
  FreePool(TypeStr);
  FreePool(ValueStr);
  FreePool(ValStr);
}
```
這次的彈出視窗如下。

![popup5](popup5.png?raw=true "popup5")

可以和 `EFI_HII_POPUP_PROTOCOL.CreatePopup()` 建立的視窗比較一下外觀。

使用 `CreatePopUp` 可以自由搭配色彩。以下是採用 `EFI_TEXT_ATTR(EFI_RED, EFI_BLACK)` 的視窗。

![popup6](popup6.png?raw=true "popup6")

# 在主控台應用程式中使用彈出視窗

主控台應用程式也能使用彈出視窗。要注意的是，每次呼叫後都必須自行清除畫面，否則即使關閉視窗，畫面上仍會留著視窗內容。

以下範例中，應用程式先後顯示兩則彈出訊息。第一則使用 `EFI_HII_POPUP_PROTOCOL.CreatePopup()`，第二則呼叫 `CreatePopUp`。兩個視窗互相重疊，即使應用程式執行完畢，畫面仍未清除。

![popup7](popup7.png?raw=true "popup7")

這種情況下可以用以下方式清除畫面。
```cpp
gST->ConOut->ClearScreen(gST->ConOut);
```
