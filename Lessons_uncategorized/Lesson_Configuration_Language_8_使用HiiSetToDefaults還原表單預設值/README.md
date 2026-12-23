# UEFI Configuration Language 8｜使用 `HiiSetToDefaults` 函式，無須使用者操作即可將表單元素還原成預設值

[回到課程目錄](../../README.md#課程目錄)

第一次載入使用 `efivarstore` 的 HII 表單 Driver 時，必須建立變數來儲存表單資料。到目前為止，Driver 的 Entry Point 都採用以下寫法。
```cpp
UINTN BufferSize;
UEFI_VARIABLE_STRUCTURE EfiVarstore;
BufferSize = sizeof(UEFI_VARIABLE_STRUCTURE);
Status = gRT->GetVariable (
              UEFIVariableName,
              &UEFIVariableGuid,
              NULL,
              &BufferSize,
              &EfiVarstore);
if (EFI_ERROR(Status)) {
  ZeroMem(&EfiVarstore, sizeof(EfiVarstore));					<---- Data structure initialization
  Status = gRT->SetVariable(
                UEFIVariableName,
                &UEFIVariableGuid,
                EFI_VARIABLE_NON_VOLATILE | EFI_VARIABLE_BOOTSERVICE_ACCESS,
                sizeof(EfiVarstore),
                &EfiVarstore);
  if (EFI_ERROR(Status)) {
    Print(L"Error! Can't create variable! %r\n", Status);
  }
}
```
若系統中還沒有對應的 UEFI 變數，就為表單儲存結構建立一個。建立時用 `ZeroMem` 初始化結構，所以第一次開啟表單時，Checkbox 未勾選、Numeric 為 0、String 元素為空，其他欄位也都清為 0。

想讓欄位一開始就有合適的預設值，可以把 `ZeroMem` 換成自訂的初始化函式。不過，我們已經有宣告預設值的方式了。VFR 語法可以用 `default` 關鍵字設定表單元素的預設值。你已經知道如何在 Form Browser 中手動套用這些預設值，那麼該怎麼讓表單一開始就使用這些值呢？

來看看如何在不需要使用者操作的情況下，用 VFR 中的 `default` 資料初始化表單欄位。

其實我們已經學過所需的步驟。
- 使用 `EFI_HII_CONFIG_ROUTING_PROTOCOL.ExtractConfig()` 取得表單儲存區的設定。
- 從回應中擷取預設設定的部分（`ALTCFG=0000&...`）。
- 用這段資料組成設定請求，交給 `EFI_HII_CONFIG_ROUTING_PROTOCOL.RouteConfig()` 函式，將元素設為預設值。

從設定字串擷取所需的部分有些麻煩，因此 UEFI 規格提供了以下輔助函式。
```
EFI_HII_CONFIG_ROUTING_PROTOCOL.GetAltCfg()

Summary:
This helper function is to be called by drivers to extract portions of a larger configuration string.

Prototype:
typedef
EFI_STATUS
 (EFIAPI * EFI_HII_GET_ALT_CFG ) (
 IN CONST EFI_HII_CONFIG_ROUTING_PROTOCOL *This,
 IN CONST EFI_STRING ConfigResp,
 IN CONST EFI_GUID *Guid,
 IN CONST EFI_STRING Name,
 IN CONST EFI_DEVICE_PATH_PROTOCOL *DevicePath,
 IN CONST EFI_STRING AltCfgId,
 OUT EFI_STRING *AltCfgResp
 );

Parameters:
This		Points to the EFI_HII_CONFIG_ROUTING_PROTOCOL instance
ConfigResp	A null-terminated string in <ConfigAltResp> format
Guid		A pointer to the GUID value to search for in the routing portion of the ConfigResp
		string when retrieving the requested data. If Guid is NULL, then all GUID values will be searched for
Name		A pointer to the NAME value to search for in the routing portion of the ConfigResp
		string when retrieving the requested data. If Name is NULL, then all Name values will be searched for
DevicePath	A pointer to the PATH value to search for in the routing portion of the ConfigResp
		string when retrieving the requested data. If DevicePath is NULL, then all DevicePath values will be searched for
AltCfgId	A pointer to the ALTCFG value to search for in the routing portion of the
		ConfigResp string when retrieving the requested data. If this parameter is NULL, then the current setting will be retrieved
AltCfgResp	A pointer to a buffer which will be allocated by the function which contains the
		retrieved string as requested. This buffer is only allocated if the call was successful.
		The null-terminated string will be in <ConfigResp> format

Description:
This function retrieves the requested portion of the configuration string from a larger configuration string. This function will use the Guid, Name, and DevicePath parameters to find the appropriate
section of the ConfigResp string. Upon finding this portion of the string, it will use the AltCfgId parameter to find the appropriate instance of data in the ConfigResp string. Once found, the found
data will be copied to a buffer which is allocated by the function so that it can be returned to the caller. The caller is responsible for freeing this allocated buffer.
```

這樣一來，步驟就變成以下三項。
- 使用 `EFI_HII_CONFIG_ROUTING_PROTOCOL.ExtractConfig()` 取得表單儲存區的設定。
- 使用 `EFI_HII_CONFIG_ROUTING_PROTOCOL.GetAltCfg()` 取得所需的預設設定。
- 使用 `EFI_HII_CONFIG_ROUTING_PROTOCOL.RouteConfig()` 將元素設為預設值。

好消息是，`HiiLib` 已經提供 `HiiSetToDefaults` 函式，替我們完成這些步驟。詳見 [https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Library/UefiHiiLib/HiiLib.c](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Library/UefiHiiLib/HiiLib.c)。
```
/**
  Reset the default value specified by DefaultId to the driver
  configuration got by Request string.
  NULL request string support depends on the ExportConfig interface of
  HiiConfigRouting protocol in UEFI specification.
  @param Request    A null-terminated Unicode string in
                    <MultiConfigRequest> format. It can be NULL.
                    If it is NULL, all configuration for the
                    entirety of the current HII database will be reset.
  @param DefaultId  Specifies the type of defaults to retrieve.
  @retval TRUE    The default value is set successfully.
  @retval FALSE   The default value can't be found and set.
**/
BOOLEAN
EFIAPI
HiiSetToDefaults (
  IN CONST EFI_STRING  Request   OPTIONAL,
  IN UINT16            DefaultId
  )
```
我們只需為 Driver 的儲存區組出設定標頭，再呼叫這個函式。這些做法之前都學過了。

# `HIIFormDataElementsWithDefaultsSet`

為了區隔各課範例，這次另外建立 `HIIFormDataElementsWithDefaultsSet` 這個 Driver。它以 `HIIFormDataElements` 的程式碼為基礎，以下只說明不同之處。

只有在對應的 UEFI 變數尚未建立時，才需要執行新增的程式碼。
```cpp
Status = gRT->GetVariable(...)
if (EFI_ERROR(Status)) {
  ZeroMem(...);
  Status = gRT->SetVariable(...);
  if (EFI_ERROR(Status)) {
    Print(L"Error! Can't create variable! %r\n", Status);
  }
  <...>                                                         <------ add code that would set defaults to form elements
}
```
這段程式碼會呼叫 `EFI_HII_CONFIG_ROUTING_PROTOCOL` 的函式來取得表單的輸出，因此上面的程式碼必須放在呼叫 `HiiAddPackages` 之後。
```cpp
mHiiHandle = HiiAddPackages(...);

Status = gRT->GetVariable(...)
if (EFI_ERROR(Status)) {
  ZeroMem(...);
  Status = gRT->SetVariable(...);
  if (EFI_ERROR(Status)) {
    Print(L"Error! Can't create variable! %r\n", Status);
  }
  <...>
}
```
特別提醒這一點，是因為先前的執行順序剛好相反。

接著看初始化程式碼。Driver 中已有 `DriverHandle`，以及儲存區的 `GUID` 和 `Name`，可以直接呼叫 `HiiConstructConfigHdr` 建立設定標頭字串。再搭配所需的 `DefaultId` 編號，就能套用預設值。這裡將 `DefaultId` 設為 0，套用 Standard Default。
```
EFI_STRING ConfigStr = HiiConstructConfigHdr(&UEFIVariableGuid, UEFIVariableName, mDriverHandle);
UINT16 DefaultId = 0;
if (!HiiSetToDefaults(ConfigStr, DefaultId)) {
  Print(L"Error! Can't set default configuration #%d\n", DefaultId);
}
```
需要新增的程式碼就這些。想套用 `Manufacture defaults`，只要把 `DefaultId = 0` 改為 `DefaultId = 1`。

建置 Driver 並在 UEFI Shell 載入，就會看到表單在第一次開啟時已經填好預設值。

![1](1.png?raw=true "1")

