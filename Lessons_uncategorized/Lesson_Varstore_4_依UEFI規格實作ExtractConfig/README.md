# Varstore 4｜建立使用 `Buffer Storage` 的 Driver（四）讓 `ExtractConfig()` 函式符合 UEFI 規格

[回到課程目錄](../../README.md#課程目錄)

# 讓 `EFI_HII_CONFIG_ACCESS_PROTOCOL.ExtractConfig()` 符合 UEFI 規格

以下是 UEFI 規格對 `EFI_HII_CONFIG_ACCESS_PROTOCOL.ExtractConfig()` 函式的部分說明。
```
If a NULL is passed in for the Request field, all of the settings being abstracted by this function will be returned in the Results field. In addition, if a ConfigHdr is
passed in with no request elements, all of the settings being abstracted for that particular ConfigHdr reference will be returned in the Results Field.
```

目前 `ExtractConfig` 的實作沒有涵蓋這些特殊情況。它只呼叫 `BlockToConfig`，而這個函式需要 `OFFSET=<...>&WIDTH=<...>` 配對才能正常運作。
```cpp
STATIC
EFI_STATUS
EFIAPI
ExtractConfig (
  IN CONST  EFI_HII_CONFIG_ACCESS_PROTOCOL  *This,
  IN CONST  EFI_STRING                      Request,
  OUT       EFI_STRING                      *Progress,
  OUT       EFI_STRING                      *Results
)
{
  if (Progress == NULL || Results == NULL) {
    return EFI_INVALID_PARAMETER;
  }

  // Here can be additional custom operations to get you VARIABLE_STRUCTURE data

  EFI_STATUS Status = gHiiConfigRouting->BlockToConfig(gHiiConfigRouting,
                                                       Request,
                                                       (UINT8*)&FormStorage,
                                                       sizeof(VARIABLE_STRUCTURE),
                                                       Results,
                                                       Progress);

  return Status;
}
```

可是剛才用 `HIIConfig.efi` 測試時，各種呼叫都能正常執行。為什麼？我們來查一下。

## 請求中沒有 `OFFSET=<...>&WIDTH=<...>` 配對

我在使用 `HIIConfig.efi` 時從 Driver 端除錯，發現一個有趣的現象。即使 `HIIConfig` 送出的是以下請求，
```
GUID=927580373a731b4f9557f22af743e8c2&NAME=0046006f0072006d0044006100740061&PATH=01041400641982fbb4ac7b439fe666aa7ad7c5d87fff0400
```
Driver 收到的卻是以下內容。
```
GUID=927580373a731b4f9557f22af743e8c2&NAME=0046006f0072006d0044006100740061&PATH=01041400641982fbb4ac7b439fe666aa7ad7c5d87fff0400&OFFSET=0000&WIDTH=0001&OFFSET=0001&WIDTH=0002&OFFSET=0003&WIDTH=0014&OFFSET=0019&WIDTH=0004&OFFSET=001d&WIDTH=0003&OFFSET=0020&WIDTH=0001&OFFSET=0021&WIDTH=0003
```

請求在 `EFI_HII_CONFIG_ROUTING_PROTOCOL.ExtractConfig()` 內部自動完成轉換。詳見 [ConfigRouting.c](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Universal/HiiDatabaseDxe/ConfigRouting.c)。

這就解釋了為什麼請求沒有 `OFFSET=<...>&WIDTH=<...>` 配對時，Driver 也能正常處理。

## `Request == NULL`

呼叫 `EFI_HII_CONFIG_ROUTING_PROTOCOL.ExtractConfig()` 時，若將設定請求傳入 `NULL`，函式會直接失敗。

不過，先前觀察到 Driver 會收到 `NULL` 請求，時機是在執行 `EFI_HII_CONFIG_ROUTING_PROTOCOL.ExportConfig()` 時。由於目前沒有處理這種情況（`BlockToConfig` 收到 `NULL` 請求會直接傳回錯誤），`ExportConfig()` 會再送出完整請求，而這個請求 Driver 可以處理。因此即使沒有實作 `NULL` 的處理邏輯，表面上仍看不到錯誤。

就目前的實作而言，處理 `Request == NULL` 的效果主要是讓 `EFI_HII_CONFIG_ROUTING_PROTOCOL.ExportConfig()` 少做一些工作。

## 修改 `ExtractConfig()`

即使目前的 Driver 能在 EDK II 正常運作，仍應遵守 UEFI 規格。否則未來 EDK II 改變行為，Driver 就可能無法運作。

可以這樣加入所需功能。
```cpp
STATIC
EFI_STATUS
EFIAPI
ExtractConfig (
  IN CONST  EFI_HII_CONFIG_ACCESS_PROTOCOL  *This,
  IN CONST  EFI_STRING                      Request,
  OUT       EFI_STRING                      *Progress,
  OUT       EFI_STRING                      *Results
)
{
  if (Progress == NULL || Results == NULL) {
    return EFI_INVALID_PARAMETER;
  }

  BOOLEAN AllocatedRequest = FALSE;
  EFI_STRING ConfigRequest = Request;                                       <--- by default our ConfigRequest that we would use with BlockToConfig function is equal to Request argument

  if ((Request == NULL) || (StrStr (Request, L"OFFSET") == NULL)) {         <--- check if Request argument is not enough for the direct BlockToConfig call
    EFI_STRING ConfigRequestHdr = HiiConstructConfigHdr(&StorageGuid, StorageName, mDriverHandle);
    UINTN Size = (StrLen(ConfigRequestHdr) + StrLen(L"&OFFSET=0&WIDTH=") + sizeof(UINT64)*2 + 1) * sizeof(CHAR16);  <--- sizeof(VARIABLE_STRUCTURE) is UINTN=UINT64, therefore to encode it we need 'sizeof(UINT64)*2' symbols
    ConfigRequest = AllocateZeroPool(Size);
    AllocatedRequest = TRUE;
    UnicodeSPrint(ConfigRequest, Size, L"%s&OFFSET=0&WIDTH=%016LX", ConfigRequestHdr, sizeof(VARIABLE_STRUCTURE));  <--- ConfigRequest = "Request + &OFFSET=0&WIDTH=XXXXXXXXXXXXXXXX"
    FreePool(ConfigRequestHdr);
  }

  EFI_STATUS Status = gHiiConfigRouting->BlockToConfig(gHiiConfigRouting,
                                                       ConfigRequest,				<--- here we use ConfigRequest that can be "Request" or "Request + &OFFSET=0&WIDTH=XXXXXXXXXXXXXXXX"
                                                       (UINT8*)&FormStorage,
                                                       sizeof(VARIABLE_STRUCTURE),
                                                       Results,
                                                       Progress);

  if (AllocatedRequest) {                                                   <--- if we've generated ConfigRequest string we need to free it
    FreePool(ConfigRequest);
    if (Request == NULL) {                                                  <--- also in this case BlockToConfig sets the Progress pointer to the ConfigRequest, but we need to sets this pointer to original Request
      *Progress = NULL;
    } else if (StrStr(Request, L"OFFSET") == NULL) {
      *Progress = Request + StrLen(Request);
    }
  }

  return Status;
}
```
這種寫法在 EDK II 很常見。閱讀其他 Driver 時要注意，開發者通常會把 `StrLen(L"&OFFSET=0&WIDTH=") + sizeof(UINT64)*2` 直接寫成計算結果 32。

# `HiiIsConfigHdrMatch`

Driver 通常還會檢查請求中的 `GUID` 和 `NAME` 是否符合目前的 Driver。這項檢查使用 `HiiIsConfigHdrMatch` 函式，實作見 `HiiLib` 的 [https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Library/UefiHiiLib/HiiLib.c](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Library/UefiHiiLib/HiiLib.c)。
```cpp
/**
  Determines if the routing data specified by GUID and NAME match a <ConfigHdr>.
  If ConfigHdr is NULL, then ASSERT().
  @param[in] ConfigHdr  Either <ConfigRequest> or <ConfigResp>.
  @param[in] Guid       GUID of the storage.
  @param[in] Name       NAME of the storage.
  @retval TRUE   Routing information matches <ConfigHdr>.
  @retval FALSE  Routing information does not match <ConfigHdr>.
**/
BOOLEAN
EFIAPI
HiiIsConfigHdrMatch (
  IN CONST EFI_STRING  ConfigHdr,
  IN CONST EFI_GUID    *Guid      OPTIONAL,
  IN CONST CHAR16      *Name      OPTIONAL
  )
```
這個函式要求傳入的設定字串不能為 `NULL`，因此可以這樣使用。
```cpp
if ((Request != NULL) && !HiiIsConfigHdrMatch(Request, &StorageGuid, StorageName)) {
  return EFI_NOT_FOUND;
}
```
當 Driver 有多個儲存區，需要判斷請求指定哪一個時，`HiiIsConfigHdrMatch` 特別有用。

加入這項檢查後，`ExtractConfig` 函式的最終版本如下。
```cpp
STATIC
EFI_STATUS
EFIAPI
ExtractConfig (
  IN CONST  EFI_HII_CONFIG_ACCESS_PROTOCOL  *This,
  IN CONST  EFI_STRING                      Request,
  OUT       EFI_STRING                      *Progress,
  OUT       EFI_STRING                      *Results
)
{
  if (Progress == NULL || Results == NULL) {
    return EFI_INVALID_PARAMETER;
  }

  if ((Request != NULL) && !HiiIsConfigHdrMatch(Request, &StorageGuid, StorageName)) {
    return EFI_NOT_FOUND;
  }

  BOOLEAN AllocatedRequest = FALSE;
  EFI_STRING ConfigRequest = Request;

  if ((Request == NULL) || (StrStr (Request, L"OFFSET") == NULL)) {
    EFI_STRING ConfigRequestHdr = HiiConstructConfigHdr(&StorageGuid, StorageName, mDriverHandle);
    UINTN Size = (StrLen(ConfigRequestHdr) + StrLen(L"&OFFSET=0&WIDTH=") + sizeof(UINTN)*2 + 1) * sizeof(CHAR16);
    ConfigRequest = AllocateZeroPool(Size);
    AllocatedRequest = TRUE;
    UnicodeSPrint(ConfigRequest, Size, L"%s&OFFSET=0&WIDTH=%016LX", ConfigRequestHdr, sizeof(VARIABLE_STRUCTURE));
    FreePool(ConfigRequestHdr);
  }

  EFI_STATUS Status = gHiiConfigRouting->BlockToConfig(gHiiConfigRouting,
                                                       ConfigRequest,
                                                       (UINT8*)&FormStorage,
                                                       sizeof(VARIABLE_STRUCTURE),
                                                       Results,
                                                       Progress);

  if (AllocatedRequest) {
    FreePool(ConfigRequest);
    if (Request == NULL) {
      *Progress = NULL;
    } else if (StrStr(Request, L"OFFSET") == NULL) {
      *Progress = Request + StrLen(Request);
    }
  }

  return Status;
}
```

重新建置 Driver，確認運作仍然正常。如前所述，從 Driver 的回應看不出差異。
但如果追蹤 Driver 的呼叫，就會發現現在執行 `ExportConfig()` 時（由 `HIIConfig.efi dump` 指令觸發），只會用 `NULL` 請求字串呼叫 Driver 一次。因為 Driver 已能成功處理這種請求，`ExportConfig()` 就不必解析 IFR 再組出完整請求了。

