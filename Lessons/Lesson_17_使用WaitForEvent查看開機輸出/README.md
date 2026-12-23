# Lesson 17｜在開機選項的應用程式中加入 `WaitForEvent` 函式，讓我們在開機時看得見輸出

[回到課程目錄](../../README.md#課程目錄)

上一課加入了自訂的開機選項。

這次就用它開機。

在 UEFI Shell 輸入 `exit`，回到 BIOS 選單。
```
Shell> exit
```
進入 `Boot Manager` 畫面，就能看到 `HelloWorld` 選項。
![Boot Manager](BootManager.png?raw=true "Boot manager")

試著從這個選項開機，會發現程式印完字串就立刻返回。

來調整一下程式，讓它等待使用者按鍵。
這裡需要用到會阻塞呼叫端的 `WaitForEvent` 函式。

```
EFI_BOOT_SERVICES.WaitForEvent()

Summary
Stops execution until an event is signaled.

Prototype
typedef

EFI_STATUS
(EFIAPI *EFI_WAIT_FOR_EVENT) (
 IN UINTN NumberOfEvents,
 IN EFI_EVENT *Event,
 OUT UINTN *Index
);

Parameters
NumberOfEvents 	The number of events in the Event array.
Event 		An array of EFI_EVENT.
Index 		Pointer to the index of the event which satisfied the wait condition.
```

這次要等的事件是 `EFI_EVENT WaitForKey`，由 `EFI_SIMPLE_TEXT_INPUT_PROTOCOL` 提供，可從 `gST->ConIn` 取得。
```
typedef struct _EFI_SIMPLE_TEXT_INPUT_PROTOCOL {
 EFI_INPUT_RESET Reset;
 EFI_INPUT_READ_KEY ReadKeyStroke;
 EFI_EVENT WaitForKey;
} EFI_SIMPLE_TEXT_INPUT_PROTOCOL;
```

了解這些 API 後，將下列程式碼加到 `HelloWorld` 主函式的最後。
```
UINTN Index;
gBS->WaitForEvent(1, &(gST->ConIn->WaitForKey), &Index);
```

重新編譯 OVMF，再從 BIOS 的 `Boot Manager` 選單選擇 `HelloWorld` 開機。
現在程式印出內容後會停下來，等待使用者按鍵。

大致上都正常，只有按下 `Enter` 時，`HelloWorld` 會立刻再執行一次。

原因是我們沒有讀取或清空輸入緩衝區。既然不需要知道按了哪個鍵，直接用 `Reset` 函式重設即可。
```
EFI_SIMPLE_TEXT_INPUT_PROTOCOL.Reset()

Summary:
Resets the input device hardware.

Prototype:
typedef
EFI_STATUS
(EFIAPI *EFI_INPUT_RESET) (
 IN EFI_SIMPLE_TEXT_INPUT_PROTOCOL *This,
 IN BOOLEAN ExtendedVerification
 );

Parameters:
This 			A pointer to the EFI_SIMPLE_TEXT_INPUT_PROTOCOL instance.
ExtendedVerification	Indicates that the driver may perform a more exhaustive verification
			operation of the device during reset.

Description:
The Reset() function resets the input device hardware.
The implementation of Reset is required to clear the contents of any input queues resident in memory
used for buffering keystroke data and put the input stream in a known empty state
```

在程式最後加入下列程式碼。
```
gST->ConIn->Reset(gST->ConIn, FALSE);
```

現在從 BIOS 的 `Boot Manager` 選單啟動程式，按任何鍵都能正常返回。

