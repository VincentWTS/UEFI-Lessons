# Varstore 1｜建立使用 `Buffer Storage` 的 Driver（一）`varstore` 元素與 `EFI_HII_CONFIG_ACCESS_PROTOCOL`

[回到課程目錄](../../README.md#課程目錄)

到目前為止，我們都用 `EFI Variable Storage` 儲存 HII 表單設定。VFR 以 `efivarstore` 物件表示這種儲存方式。UEFI 規格對 `EFI Variable Storage` 的定義如下。
```
EFI Variable Storage
This is a specialized form of Buffer Storage, which uses the EFI runtime services GetVariable() and SetVariable() to access the entire buffer defined for the Variable Store as a single binary object.
```
這種表單會直接從全域 UEFI 變數儲存區讀寫設定，但有些情況並不適合這樣做。

例如，外接 PCIe 裝置透過 Option ROM 將表單加入 HII 子系統。這些設定適合放在全域 UEFI 變數儲存區嗎？假如日後移除裝置，設定卻會一直留在系統中。把設定存在裝置本身更合適，還能讓裝置只需設定一次，移到其他系統也不必重新設定。`efivarstore` 做不到這一點，因為它只能將表單設定存在全域 UEFI 變數儲存區。

另一種 `efivarstore` 無法滿足需求的情況，是讀寫表單資料時還要做其他操作。例如板上有一顆由 GPIO 控制的 LED，你想用 Checkbox 顯示 LED 目前的狀態，並控制亮滅。單靠 `efivarstore` 就無法實作這種表單。

好在 UEFI 規格提供了另一種儲存方式 `Buffer Storage`。
```
Buffer Storage
With buffer storage, the application, platform or driver provides the definition of a buffer which contains the values for one or more questions. The size of the entire
buffer is defined in the EFI_IFR_VARSTORE definition. Each question defines a field in the buffer by providing an offset within the buffer and the size of the required
storage. These variable stores are exposed by the app/driver using the EFI_HII_CONFIG_ACCESS_PROTOCOL, which is installed on the same handle as the package list.
Question values are retrieved via EFI_HII_CONFIG_ACCESS_PROTOCOL.ExtractConfig() and updated via EFI_HII_CONFIG_ACCESS_PROTOCOL.RouteConfig(). Rather than access the
buffer as a whole, Buffer Storage Variable Stores access each field independently, via a list of one or more (field offset, value) pairs encoded as variable length text
strings as defined for the EFI_HII_CONFIG_ACCESS_PROTOCOL
```
我們來解讀這段定義。

還記得先前如何用 `HIIConfig.efi` 應用程式，從命令列手動存取 HII 表單嗎？
- 讀取表單資料時使用 `EFI_HII_CONFIG_ROUTING_PROTOCOL.ExtractConfig()` 函式。它送出設定請求字串，傳回設定回應字串和進度字串。
- 寫入表單資料時使用 `EFI_HII_CONFIG_ROUTING_PROTOCOL.RouteConfig()` 函式。它送出設定請求字串，傳回進度字串。

使用 `EFI Variable Storage` 時，這些函式會在內部呼叫 `GetVariable()` 和 `SetVariable()` API，讀寫所需資料。

使用 `varstore` 時，底層行為完全由你決定，因為 `ExtractConfig()` 和 `RouteConfig()` 的處理程式都是你自己寫的！

怎麼做到的？你要發布一個包含自訂處理函式的 Protocol，名稱是 `EFI_HII_CONFIG_ACCESS_PROTOCOL`。
```
EFI_HII_CONFIG_ACCESS_PROTOCOL

Summary:
The EFI HII configuration routing protocol invokes this type of protocol when it needs to forward requests to a driver's configuration handler. This protocol is published by drivers providing and receiving configuration data from HII. The ExtractConfig() and RouteConfig() functions are typically invoked by the driver which implements the HII Configuration Routing Protocol. The Callback() function is typically invoked by the Forms Browser.

GUID:
#define EFI_HII_CONFIG_ACCESS_PROTOCOL_GUID \
 { 0x330d4706, 0xf2a0, 0x4e4f,\
 {0xa3,0x69, 0xb6, 0x6f,0xa8, 0xd5, 0x43, 0x85}}

Protocol Interface Structure:
typedef struct {
 EFI_HII_ACCESS_EXTRACT_CONFIG ExtractConfig;
 EFI_HII_ACCESS_ROUTE_CONFIG RouteConfig;
 EFI_HII_ACCESS_FORM_CALLBACK Callback;
} EFI_HII_CONFIG_ACCESS_PROTOCOL;

Parameters:
ExtractConfig	This function breaks apart the request strings routing them to the appropriate drivers. This function is analogous to the similarly named function in the HII Routing Protocol
RouteConfig	This function breaks apart the results strings and returns configuration information as specified by the request
Callback	This function is called from the configuration browser to communicate certain activities that were initiated by a user

Description:
This protocol provides a callable interface between the HII and drivers. Only drivers which provide IFR data to HII are required to publish this protocol.
```
運作方式如下。呼叫 `EFI_HII_CONFIG_ROUTING_PROTOCOL.ExtractConfig()` 取得表單設定時，底層的 `EFI_HII_CONFIG_ROUTING_PROTOCOL` 會將呼叫轉交給你實作的 `EFI_HII_CONFIG_ACCESS_PROTOCOL.ExtractConfig()` 函式。`RouteConfig()` 的情況也一樣。
```
EFI_HII_CONFIG_ROUTING_PROTOCOL.ExtractConfig() <-> EFI_HII_CONFIG_ACCESS_PROTOCOL.ExtractConfig()
EFI_HII_CONFIG_ROUTING_PROTOCOL.RouteConfig()   <-> EFI_HII_CONFIG_ACCESS_PROTOCOL.RouteConfig()
```

這兩個 Protocol 的 ExtractConfig() 和 RouteConfig() 函式介面分別完全相同。
```
typedef                                                     typedef
EFI_STATUS                                                  EFI_STATUS
 (EFIAPI * EFI_HII_EXTRACT_CONFIG ) (                        (EFIAPI * EFI_HII_ACCESS_EXTRACT_CONFIG ) (
 IN CONST EFI_HII_CONFIG_ROUTING_PROTOCOL *This,             IN CONST EFI_HII_CONFIG_ACCESS_PROTOCOL *This,
 IN CONST EFI_STRING Request,                                IN CONST EFI_STRING Request,
 OUT EFI_STRING *Progress,                                   OUT EFI_STRING *Progress,
 OUT EFI_STRING *Results                                     OUT EFI_STRING *Results
 );                                                          );



typedef                                                     typedef
EFI_STATUS                                                  EFI_STATUS
 (EFIAPI * EFI_HII_ROUTE_CONFIG ) (                         (EFIAPI * EFI_HII_ACCESS_ROUTE_CONFIG ) (
 IN CONST EFI_HII_CONFIG_ROUTING_PROTOCOL *This,             IN CONST EFI_HII_CONFIG_ACCESS_PROTOCOL *This,
 IN CONST EFI_STRING Configuration,                          IN CONST EFI_STRING Configuration,
 OUT EFI_STRING *Progress                                    OUT EFI_STRING *Progress
 );                                                          );
```

我們已經熟悉 `EFI_HII_CONFIG_ROUTING_PROTOCOL.ExtractConfig()` 和 `EFI_HII_CONFIG_ROUTING_PROTOCOL.RouteConfig()`，也知道可以送出哪些設定字串、預期會得到什麼回應。這就是 `EFI_HII_CONFIG_ACCESS_PROTOCOL.ExtractConfig()` 和 `EFI_HII_CONFIG_ACCESS_PROTOCOL.RouteConfig()` 必須實作的功能。細節留到實際撰寫時再談。

這兩個函式大致要完成以下工作。

`EFI_HII_CONFIG_ACCESS_PROTOCOL.ExtractConfig()`:
- 解析設定請求字串（`EFI_STRING Request`）。
- 讀取所需的儲存區設定。
- 傳回相應的設定回應字串（`EFI_STRING *Results`）和進度字串（`EFI_STRING *Progress`）。
`EFI_HII_CONFIG_ACCESS_PROTOCOL.RouteConfig()`:
- 解析設定請求字串（`EFI_STRING Configuration`）。
- 寫入所需的儲存區設定。
- 傳回進度字串（`EFI_STRING *Progress`）。

在 Driver 的 `EFI_HII_CONFIG_ROUTING_PROTOCOL.ExtractConfig()` 和 `EFI_HII_CONFIG_ROUTING_PROTOCOL.RouteConfig()` 中，只要正確填入輸出參數，就能自行決定如何讀寫儲存區設定。這也解決了本課開頭的兩個問題。現在可以把設定存在外接裝置上，也可以建立能即時讀寫硬體狀態的表單。

# `varstore`

接著建立一個 Driver，使用 `Buffer Storage` 儲存表單資料。

為了方便比較，這個範例提供的表單與 `HIIFormDataElements` 這個 Driver 相同，只是改用 `Buffer Storage` 取代 `EFI Variable Storage`。

VFR 使用 `varstore` 關鍵字定義 Buffer Storage，所以新範例取名為 `HIIFormDataElementsVarstore`。

`HIIFormDataElementsVarstore` 和 `HIIFormDataElements` 有很多相似之處，以下只說明需要修改的地方。

例如，VFR 只需將 `efivarstore` 改成 `varstore`，其餘維持原樣。
```
- efivarstore UEFI_VARIABLE_STRUCTURE,
-   attribute = EFI_VARIABLE_BOOTSERVICE_ACCESS | EFI_VARIABLE_NON_VOLATILE,
-   name  = FormData,
-   guid  = STORAGE_GUID;

+ varstore VARIABLE_STRUCTURE,
+   name  = FormData,
+   guid  = STORAGE_GUID;
```
`varstore` 的定義沒有指定變數屬性，因為儲存位置已不限於全域 UEFI 變數儲存區。因此我們也把底層結構改名為 `VARIABLE_STRUCTURE`。記得同步修改其他地方的名稱。

# `EFI_IFR_VARSTORE`

看看更新 VFR 後產生的新程式碼（`Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/HIIFormDataElementsVarstore/HIIFormDataElementsVarstore/DEBUG/Form.lst`）。
```
  varstore VARIABLE_STRUCTURE,
>00000033: 24 1F 92 75 80 37 3A 73 1B 4F 95 57 F2 2A F7 43 E8 C2 01 00 24 00 46 6F 72 6D 44 61 74 61 00
    name = FormData,
    guid = {0x37807592, 0x733a, 0x4f1b, {0x95, 0x57, 0xf2, 0x2a, 0xf7, 0x43, 0xe8, 0xc2}};
```

複習一下，前兩個位元組是 `EFI_IFR_OP_HEADER`。
```cpp
typedef struct _EFI_IFR_OP_HEADER {
 UINT8 OpCode;
 UINT8 Length:7;
 UINT8 Scope:1;
} EFI_IFR_OP_HEADER;
```

這裡的 `OpCode` 值為 `0x24`，對應 `EFI_IFR_VARSTORE`。
```
EFI_IFR_VARSTORE

Summary:
Creates a variable storage short-cut for linear buffer storage

Prototype:

#define EFI_IFR_VARSTORE_OP 0x24

typedef struct {
 EFI_IFR_OP_HEADER Header;
 EFI_GUID Guid;
 EFI_VARSTORE_ID VarStoreId;
 UINT16 Size;
 //UINT8 Name[];
} EFI_IFR_VARSTORE;

Members:
Header 		The byte sequence that defines the type of opcode as well as the length of the opcode being defined. For this tag, Header.OpCode = EFI_IFR_VARSTORE_OP
Guid 		The variable’s GUID definition. This field comprises one half of the variable name, with the other half being the humanreadable aspect of the name, which is represented by the
		string immediately following the Size field.
VarStoreId 	The variable store identifier, which is unique within the current form set. This field is the value that uniquely identify this instance from others. Question headers refer to this value
		to designate which is the active variable that is being used. A value of zero is invalid.
Size 		The size of the variable store.
Name 		A null-terminated ASCII string that specifies the name associated with the variable store. The field is not actually included in the structure but is included here to help illustrate
		the encoding of the opcode. The size of the string, including the null termination, is included in the opcode's header size.

Description:
This opcode describes a Buffer Storage Variable Store within a form set. A question can select this variable store by setting the VarStoreId field in its opcode header. An EFI_IFR_VARSTORE with a specified VarStoreId must appear in the IFR before it can be referenced by a question.
```

因此接下來的位元組包含 `EFI_IFR_VARSTORE` 結構，欄位值如下。
```
typedef struct {
 EFI_IFR_OP_HEADER Header;	// 24 1F
 EFI_GUID Guid;			// 92 75 80 37 3A 73 1B 4F 95 57 F2 2A F7 43 E8 C2 (={0x37807592, 0x733a, 0x4f1b, {0x95, 0x57, 0xf2, 0x2a, 0xf7, 0x43, 0xe8, 0xc2}})
 EFI_VARSTORE_ID VarStoreId;    // 01 00 (=0x0001)
 UINT16 Size;                   // 24 00
 //UINT8 Name[];                // 46 6F 72 6D 44 61 74 61 00  ("FormData")
} EFI_IFR_VARSTORE;
```

# `EntryPoint`/`Unload`

接著看 Driver 的主要 C 模組。我們需要建立並發布 `EFI_HII_CONFIG_ACCESS_PROTOCOL`。因為好幾個地方都會用到它，所以在檔案開頭宣告為全域變數。
```cpp
EFI_HII_CONFIG_ACCESS_PROTOCOL mConfigAccess;
```
在 Driver 的 Entry Point 填入這個 Protocol 的函式指標，並將它發布到系統。和之前一樣，還要安裝 DevicePath Protocol，加入必要的 HII Package。程式碼如下。
```cpp
EFI_STATUS
EFIAPI
HIIFormDataElementsVarstoreEntryPoint (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  mConfigAccess.ExtractConfig = &ExtractConfig;			// <--- reference ExtractConfig/RouteConfig/Callback functions that we would define later
  mConfigAccess.RouteConfig   = &RouteConfig;
  mConfigAccess.Callback      = &Callback;

  EFI_STATUS Status;
  Status = gBS->InstallMultipleProtocolInterfaces(
                  &mDriverHandle,
                  &gEfiDevicePathProtocolGuid,
                  &mHiiVendorDevicePath,
                  &gEfiHiiConfigAccessProtocolGuid,             // <--- add created mConfigAccess protocol
                  &mConfigAccess,
                  NULL
                  );
  if (EFI_ERROR (Status)) {
    return Status;
  }

  mHiiHandle = HiiAddPackages(
                 &gEfiCallerIdGuid,
                 mDriverHandle,
                 HIIFormDataElementsVarstoreStrings,
                 FormBin,
                 NULL
                 );
  if (mHiiHandle == NULL) {
    gBS->UninstallMultipleProtocolInterfaces(
           mDriverHandle,
           &gEfiDevicePathProtocolGuid,
           &mHiiVendorDevicePath,
           &gEfiHiiConfigAccessProtocolGuid,
           &mConfigAccess,
           NULL);
    return EFI_OUT_OF_RESOURCES;
  }

  return EFI_SUCCESS;
}
```

記得在檔案開頭加入 `#include <Protocol/HiiConfigAccess.h>`，並在 INF 檔加入以下內容。
```
[Protocols]
  gEfiHiiConfigAccessProtocolGuid
```

卸載 Driver 時，卸載函式必須移除 HII Package，並解除安裝所有新增的 Protocol。
```cpp
EFI_STATUS
EFIAPI
HIIFormDataElementsVarstoreUnload (
  EFI_HANDLE ImageHandle
  )
{
  if (mHiiHandle != NULL)
    HiiRemovePackages(mHiiHandle);

  EFI_STATUS Status = gBS->UninstallMultipleProtocolInterfaces(
                             mDriverHandle,
                             &gEfiDevicePathProtocolGuid,
                             &mHiiVendorDevicePath,
                             &gEfiHiiConfigAccessProtocolGuid,
                             &mConfigAccess,
                             NULL);

  return Status;
}
```

剩下的工作就是撰寫 `ExtractConfig`、`RouteConfig` 和 `Callback` 函式。

