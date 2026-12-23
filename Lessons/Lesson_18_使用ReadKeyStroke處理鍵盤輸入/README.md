# Lesson 18｜使用 `ReadKeyStroke` 函式處理使用者輸入

[回到課程目錄](../../README.md#課程目錄)


這次要建立能處理使用者輸入的應用程式。

我們會用到 `ReadKeyStroke` 函式。
```
EFI_SIMPLE_TEXT_INPUT_PROTOCOL.ReadKeyStroke()

Summary:
Reads the next keystroke from the input device.

Prototype:
typedef
EFI_STATUS
(EFIAPI *EFI_INPUT_READ_KEY) (
 IN EFI_SIMPLE_TEXT_INPUT_PROTOCOL *This,
 OUT EFI_INPUT_KEY *Key
 );

Parameters:
This 		A pointer to the EFI_SIMPLE_TEXT_INPUT_PROTOCOL instance.
Key 		A pointer to a buffer that is filled in with the keystroke information
		for the key that was pressed.

Description:
The ReadKeyStroke() function reads the next keystroke from the input device.

Status Codes Returned:
EFI_SUCCESS 		The keystroke information was returned.
EFI_NOT_READY 		There was no keystroke data available.
EFI_DEVICE_ERROR 	The keystroke information was not returned due to hardware errors.
```

`EFI_INPUT_KEY` 結構的定義如下。
```
typedef struct {
 UINT16 ScanCode;
 CHAR16 UnicodeChar;
} EFI_INPUT_KEY;
```


使用以下程式碼建立 `InteractiveApp`。
```
#include <Library/UefiBootServicesTableLib.h>
#include <Library/UefiLib.h>

EFI_STATUS
EFIAPI
UefiMain (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  UINTN Index;
  EFI_INPUT_KEY Key;

  Print(L"Try to guess the secret symbol!\n");
  Print(L"To quit press 'q'\n");

  while(TRUE) {
    gBS->WaitForEvent(1, &(gST->ConIn->WaitForKey), &Index);
    gST->ConIn->ReadKeyStroke(gST->ConIn, &Key);
    Print(L"ScanCode = %04x, UnicodeChar = %04x (%c)\n", Key.ScanCode, Key.UnicodeChar, Key.UnicodeChar);

    if (Key.UnicodeChar == 'k') {
      Print(L"Correct!\n");
      break;
    } else if (Key.UnicodeChar == 'q') {
      Print(L"Bye!\n");
      break;
    } else {
      Print(L"Wrong!\n");
    }
  }
  gST->ConIn->Reset(gST->ConIn, FALSE);
  return EFI_SUCCESS;
}
```

程式碼很簡單，重點在迴圈的結束條件。
應用程式會請使用者猜一個字元，持續等待輸入，直到使用者按下正確的「k」或按「q」離開。

```
FS0:\> InteractiveApp.efi
Try to guess the secret symbol!
To quit press 'q'
ScanCode = 0000, UnicodeChar = 0066 (f)
Wrong!
ScanCode = 0000, UnicodeChar = 0074 (t)
Wrong!
ScanCode = 0000, UnicodeChar = 0073 (s)
Wrong!
ScanCode = 0000, UnicodeChar = 0069 (i)
Wrong!
ScanCode = 0000, UnicodeChar = 0061 (a)
Wrong!
ScanCode = 0000, UnicodeChar = 006E (n)
Wrong!
ScanCode = 0000, UnicodeChar = 006B (k)
Correct!
FS0:\>
```

# QEMU 有無使用 `-nographic` 選項時的按鍵處理差異

本系列一直使用 `-nographic` 選項啟動 QEMU。
```
qemu-system-x86_64 \
  -drive if=pflash,format=raw,file=Build/OvmfX64/RELEASE_GCC5/FV/OVMF.fd \
  -drive format=raw,file=fat:rw:~/UEFI_disk \
  -nographic
```

現在可以透過剛寫好的程式觀察這個模式如何處理特殊按鍵。例如按下 PageUp 時，輸出如下。
```
ScanCode = 0017, UnicodeChar = 0000 ( )
Wrong!
ScanCode = 0000, UnicodeChar = 005B ([)
Wrong!
ScanCode = 0000, UnicodeChar = 0035 (5)
Wrong!
ScanCode = 0000, UnicodeChar = 007E (~)
Wrong!
```
根據 UEFI 規格及 edk2 的 `SimpleTextIn` Protocol [標頭檔](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Protocol/SimpleTextIn.h)，PageUp 應該有自己的 Scan Code。這裡卻收到四個字元，開頭還是 Escape 的 Scan Code。
```
#define SCAN_PAGE_UP    0x0009
...
#define SCAN_ESC        0x0017
```

原因出在 QEMU 的 `-nographic` 選項。在這個模式下，特殊按鍵會像一般終端機一樣轉成 Escape Sequence。

想觀察按鍵原本的行為，可以用圖形模式啟動 QEMU。
```
qemu-system-x86_64 \
  -drive if=pflash,format=raw,file=Build/OvmfX64/RELEASE_GCC5/FV/OVMF.fd \
  -drive format=raw,file=fat:rw:~/UEFI_disk
```
如果系統沒有本機圖形顯示環境，可以使用 VNC 選項啟動 QEMU。QEMU 會在指定的連接埠提供 VNC 服務，你可以使用 VNC 用戶端（例如 [VNC Viewer](https://www.realvnc.com/en/connect/download/viewer/)）連線。

以下指令會在 `127.0.0.1:1` 啟動 VNC 服務。
```
qemu-system-x86_64 \
  -drive if=pflash,format=raw,file=Build/OvmfX64/RELEASE_GCC5/FV/OVMF.fd \
  -drive format=raw,file=fat:rw:~/UEFI_disk \
  -vnc :1
```

連上以圖形模式啟動的 QEMU 後，就能看到 PageUp 產生預期的 Scan Code。

![PageUp](PageUp.png?raw=true "QEMU 圖形模式下的 PageUp Scan Code")

