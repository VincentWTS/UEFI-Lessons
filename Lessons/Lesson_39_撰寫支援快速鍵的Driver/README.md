# Lesson 39｜使用 `RegisterKeyNotify` 與 `UnregisterKeyNotify` 函式撰寫支援快速鍵的 Driver

[回到課程目錄](../../README.md#課程目錄)

這一課要寫一個 Driver，為快速鍵組合註冊回呼函式。

在 UEFI 中，可以使用 `RegisterKeyNotify` 函式。它由 `EFI_SIMPLE_TEXT_INPUT_EX_PROTOCOL` 提供。
```
EFI_SIMPLE_TEXT_INPUT_EX_PROTOCOL.RegisterKeyNotify()

Summary:
Register a notification function for a particular keystroke for the input device.

Prototype:
typedef
EFI_STATUS
(EFIAPI *EFI_REGISTER_KEYSTROKE_NOTIFY) (
 IN EFI_SIMPLE_TEXT_INPUT_EX_PROTOCOL *This,
 IN EFI_KEY_DATA *KeyData,
 IN EFI_KEY_NOTIFY_FUNCTION KeyNotificationFunction,
 OUT VOID **NotifyHandle
 );

Parameters:
This 				A pointer to the EFI_SIMPLE_TEXT_INPUT_EX_PROTOCOL instance.
KeyData 			A pointer to a buffer that is filled in with the keystroke information
				for the key that was pressed. If KeyData.Key, KeyData.KeyState.KeyToggleState and
				KeyData.KeyState.KeyShiftState are 0, then any incomplete keystroke will trigger a
				notification of the KeyNotificationFunction.
KeyNotificationFunction		Points to the function to be called when the key sequence is typed
				specified by KeyData.
NotifyHandle 			Points to the unique handle assigned to the registered notification.

Description:
The RegisterKeystrokeNotify() function registers a function which will be called when a specified
keystroke will occur. The keystroke being specified can be for any combination of KeyData.Key or
KeyData.KeyState information.
```

回呼函式的原型如下。
```
typedef
EFI_STATUS
(EFIAPI *EFI_KEY_NOTIFY_FUNCTION) (
 IN EFI_KEY_DATA *KeyData
 );
```

`EFI_KEY_DATA` 是包含兩個欄位的結構。
```
typedef struct {
 EFI_INPUT_KEY Key;            // The EFI scan code and Unicode value returned from the input device.
 EFI_KEY_STATE KeyState;       // The current state of various toggled attributes as well as input modifier values.
} EFI_KEY_DATA
```

`EFI_INPUT_KEY` 型別定義在 https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Protocol/SimpleTextIn.h
```
typedef struct {
  UINT16  ScanCode;
  CHAR16  UnicodeChar;
} EFI_INPUT_KEY;
```
先前寫 `InteractiveApp` 時已經用過這個型別。

這次第一次用到 `EFI_KEY_STATE` 型別，定義見 https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Protocol/SimpleTextInEx.h
```
///
/// EFI_KEY_TOGGLE_STATE. The toggle states are defined.
/// They are: EFI_TOGGLE_STATE_VALID, EFI_SCROLL_LOCK_ACTIVE
/// EFI_NUM_LOCK_ACTIVE, EFI_CAPS_LOCK_ACTIVE
///
typedef UINT8 EFI_KEY_TOGGLE_STATE;

typedef struct _EFI_KEY_STATE {
  ///
  /// Reflects the currently pressed shift
  /// modifiers for the input device. The
  /// returned value is valid only if the high
  /// order bit has been set.
  ///
  UINT32                KeyShiftState;
  ///
  /// Reflects the current internal state of
  /// various toggled attributes. The returned
  /// value is valid only if the high order
  /// bit has been set.
  ///
  EFI_KEY_TOGGLE_STATE  KeyToggleState;
} EFI_KEY_STATE;
```

想了解 `KeyShiftState` 和 `KeyToggleState` 欄位記錄了哪些資訊，可以查看同一個檔案中的巨集定義。
```
//
// Any Shift or Toggle State that is valid should have
// high order bit set.
//
// Shift state
//
#define EFI_SHIFT_STATE_VALID     0x80000000
#define EFI_RIGHT_SHIFT_PRESSED   0x00000001
#define EFI_LEFT_SHIFT_PRESSED    0x00000002
#define EFI_RIGHT_CONTROL_PRESSED 0x00000004
#define EFI_LEFT_CONTROL_PRESSED  0x00000008
#define EFI_RIGHT_ALT_PRESSED     0x00000010
#define EFI_LEFT_ALT_PRESSED      0x00000020
#define EFI_RIGHT_LOGO_PRESSED    0x00000040
#define EFI_LEFT_LOGO_PRESSED     0x00000080
#define EFI_MENU_KEY_PRESSED      0x00000100
#define EFI_SYS_REQ_PRESSED       0x00000200

//
// Toggle state
//
#define EFI_TOGGLE_STATE_VALID    0x80
#define EFI_KEY_STATE_EXPOSED     0x40
#define EFI_SCROLL_LOCK_ACTIVE    0x01
#define EFI_NUM_LOCK_ACTIVE       0x02
#define EFI_CAPS_LOCK_ACTIVE      0x04
```

這兩份 edk2 檔案（https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Protocol/SimpleTextIn.h 和 <https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Protocol/SimpleTextInEx.h>）也定義了方向鍵、Home、End、Delete、F1～F24 等按鍵的 Scan Code。如果需要特殊按鍵的 Scan Code，可以到這兩份檔案裡查。

接著撰寫 Driver 的程式碼。

將 Driver 命名為 `HotKeyDriver`。它會在 Entry Point 函式中註冊快速鍵組合，並在 Unload 函式中取消註冊。

UefiLessonsPkg/HotKeyDriver/HotKeyDriver.inf:
```
[Defines]
  INF_VERSION                    = 1.25
  BASE_NAME                      = HotKeyDriver
  FILE_GUID                      = da316635-c66f-477e-9df6-880d2d729f1b
  MODULE_TYPE                    = UEFI_DRIVER
  VERSION_STRING                 = 1.0
  ENTRY_POINT                    = HotKeyDriverEntryPoint
  UNLOAD_IMAGE                   = HotKeyDriverUnload
  
[Sources]
  HotKeyDriver.c

[Packages]
  MdePkg/MdePkg.dec

[Protocols]
  gEfiSimpleTextInputExProtocolGuid            # <----- guid for EFI_SIMPLE_TEXT_INPUT_EX_PROTOCOL

[LibraryClasses]
  UefiDriverEntryPoint
  UefiLib
```

首先在 Driver 的 Entry Point 函式中尋找 `EFI_SIMPLE_TEXT_INPUT_EX_PROTOCOL`，使用的 GUID 是 `gEfiSimpleTextInputExProtocolGuid`（UefiLessonsPkg/HotKeyDriver/HotKeyDriver.c）。
```
#include <Protocol/SimpleTextInEx.h>

EFI_SIMPLE_TEXT_INPUT_EX_PROTOCOL* InputEx = NULL;

EFI_STATUS
EFIAPI
HotKeyDriverEntryPoint(
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  EFI_STATUS Status = gBS->LocateProtocol(
			 &gEfiSimpleTextInputExProtocolGuid,
			 NULL,
			 (VOID**)&InputEx
			 );
  if (EFI_ERROR(Status)) {
    Print(L"Error! Can't locate EFI_SIMPLE_TEXT_INPUT_EX_PROTOCOL: %r", Status);
    return Status;
  }

  ...

  return EFI_SUCCESS;
}
```

由於 Unload 函式也需要 `EFI_SIMPLE_TEXT_INPUT_EX_PROTOCOL`，因此用全域變數保存指向它的指標。

現在使用 `RegisterKeyNotify` API，註冊一個按下 `left ctrl + left alt + z` 時會執行的回呼函式。
```
  EFI_KEY_DATA HotKey;
  HotKey.Key.ScanCode = 0;
  HotKey.Key.UnicodeChar = L'z';
  HotKey.KeyState.KeyShiftState = EFI_LEFT_CONTROL_PRESSED | EFI_LEFT_ALT_PRESSED | EFI_SHIFT_STATE_VALID;
  HotKey.KeyState.KeyToggleState = 0;

  Status = InputEx->RegisterKeyNotify(InputEx,
			&HotKey,
			MyKeyNotificationFunction,
                        (VOID**)&NotifyHandle);

  if (EFI_ERROR(Status)) {
    Print(L"Error! Can't perform RegisterKeyNotify: %r", Status);
    return Status;
  }
```

在檔案開頭為 `NotifyHandle` 宣告全域變數（Driver 的 Unload 函式也會用到），並定義回呼函式 `MyKeyNotificationFunction`。
```
EFI_HANDLE NotifyHandle;

EFI_STATUS EFIAPI MyKeyNotificationFunction(EFI_KEY_DATA* KeyData)
{
	Print(L"\nHot Key 1 is pressed\n");         // we add '\n' in the begining, so the output wouldn't interfere with the UEFI shell prompt
	return EFI_SUCCESS;
}
```

再寫一個回呼函式，只要 Num Lock 開啟，按下 `z` 就會觸發。
```
  HotKey.KeyState.KeyShiftState = 0;
  HotKey.KeyState.KeyToggleState = EFI_TOGGLE_STATE_VALID | EFI_NUM_LOCK_ACTIVE | EFI_KEY_STATE_EXPOSED;
  Status = InputEx->RegisterKeyNotify(InputEx,
			&HotKey,
			MyKeyNotificationFunction1,
                        (VOID**)&NotifyHandle1);

  if (EFI_ERROR(Status)) {
    Print(L"Error! Can't perform RegisterKeyNotify: %r", Status);
    return Status;
  }
```
```
EFI_HANDLE NotifyHandle1;

EFI_STATUS EFIAPI MyKeyNotificationFunction1(EFI_KEY_DATA* KeyData)
{
	Print(L"\nHot Key 2 is pressed\n");     // we add '\n' in the begining, so the output wouldn't interfere with the UEFI shell prompt
	return EFI_SUCCESS;                       // or another our callback function
}
```

前面已經提過幾次，卸載 Driver 時必須取消註冊回呼函式。為什麼要這麼做？

因為 `MyKeyNotificationFunction` 和 `MyKeyNotificationFunction1` 的程式碼都位於 `HotKeyDriver` 占用的記憶體中。一旦卸載 `HotKeyDriver`，這塊記憶體就會釋放。若此時有人按下快速鍵，系統仍會嘗試透過指向這塊無效記憶體的指標呼叫函式，因而引發例外。

EFI_SIMPLE_TEXT_INPUT_EX_PROTOCOL 提供 `UnregisterKeyNotify` 函式來取消註冊。
```
EFI_SIMPLE_TEXT_INPUT_EX_PROTOCOL.UnregisterKeyNotify()

Summary:
Remove the notification that was previously registered.

Prototype:
typedef
EFI_STATUS
(EFIAPI *EFI_UNREGISTER_KEYSTROKE_NOTIFY) (
 IN EFI_SIMPLE_TEXT_INPUT_EX_PROTOCOL *This,
 IN VOID *NotificationHandle
 );

Parameters:
This 			A pointer to the EFI_SIMPLE_TEXT_INPUT_EX_PROTOCOL instance.
NotificationHandle	The handle of the notification function being unregistered.

Description:
The UnregisterKeystrokeNotify() function removes the notification which was previously registered. 
```

用它來取消註冊這兩個回呼函式。
```
EFI_STATUS
EFIAPI
HotKeyDriverUnload(
  IN EFI_HANDLE        ImageHandle
  )
{
  if (!InputEx)
    return EFI_SUCCESS;

  EFI_STATUS Status;

  if (!NotifyHandle) {
    Status = InputEx->UnregisterKeyNotify(InputEx,
                                   (VOID*)NotifyHandle);

    if (EFI_ERROR(Status)) {
      Print(L"Error! Can't perform RegisterKeyNotify: %r", Status);
      return Status;
    }
  }

  if (!NotifyHandle1) {
    Status = InputEx->UnregisterKeyNotify(InputEx,
                       (VOID*)NotifyHandle1);

    if (EFI_ERROR(Status)) {
      Print(L"Error! Can't perform RegisterKeyNotify: %r", Status);
      return Status;
    }
  }

  return EFI_SUCCESS;
}
```

接著建置並測試 Driver。

為了避免終端機將特殊按鍵轉換為逸出序列，這次啟動 QEMU 時請省略平常使用的 `-nographic` 選項。

可以使用 QEMU 原生圖形介面，也可以透過 VNC 伺服器顯示圖形畫面。
```
qemu-system-x86_64 \
  -drive if=pflash,format=raw,file=Build/OvmfX64/RELEASE_GCC5/FV/OVMF.fd \
  -drive format=raw,file=fat:rw:~/UEFI_disk
```
```
qemu-system-x86_64 \
  -drive if=pflash,format=raw,file=Build/OvmfX64/RELEASE_GCC5/FV/OVMF.fd \
  -drive format=raw,file=fat:rw:~/UEFI_disk
  -vnc :1
```

啟動 QEMU 後，在 OVMF 中載入 Driver。
```
FS0:\> load HotKeyDriver.efi
Image 'FS0:\HotKeyDriver.efi' loaded at 6646000 - Success
```

Num Lock 關閉時，只有第一個回呼函式會觸發。
- 按下 `left ctrl + left alt + z` 會印出以下訊息。
```
FS0:\>
Hot Key 1 is pressed
```
Num Lock 開啟時，結果如下。
- 按下 `z` 會印出 `Hot Key 2 is pressed`。
```
FS0:\>
Hot Key 2 is pressed
```
- 按下 `left ctrl + left alt + z` 會同時印出兩則訊息。
```
FS0:\>
Hot Key 1 is pressed
Hot Key 2 is pressed
```

測試不同按鍵組合前，記得在 UEFI Shell 中用 `cls` 清除畫面，才不會漏看新訊息。

另請注意，在本例的 QEMU `-nographic` 模式下，系統無法解析修飾鍵狀態，因此每次按下 `z` 都會觸發兩個回呼函式。
```
FS0:\> z
Hot Key 1 is pressed
Hot Key 2 is pressed
```

