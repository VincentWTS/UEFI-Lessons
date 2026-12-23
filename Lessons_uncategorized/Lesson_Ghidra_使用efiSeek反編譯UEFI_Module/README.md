# Ghidra｜使用 `Ghidra` 與 `efiSeek` 外掛程式反編譯 UEFI Module

[回到課程目錄](../../README.md#課程目錄)

這一課要學習如何反組譯 UEFI Module。

常見的逆向工程框架有好幾種。本課選用 [Ghidra](https://ghidra-sre.org/)，因為它相當成熟、完全開放原始碼，而且免費。

![GHIDRA_logo](GHIDRA_logo.png)

Ghidra 的原始碼可以在 [GitHub](https://github.com/NationalSecurityAgency/ghidra) 找到。

最新版本可到 GitHub 的 [https://github.com/NationalSecurityAgency/ghidra/releases](https://github.com/NationalSecurityAgency/ghidra/releases) 下載。

原文撰寫時（2024 年 3 月），Ghidra 的最新版本是 [11.0.1](https://github.com/NationalSecurityAgency/ghidra/releases/tag/Ghidra_11.0.1_build)，以下範例也使用這個版本。

Ghidra 以 Java 撰寫，需要安裝 OpenJDK 才能執行。本例所需的版本是 64 位元 JDK 17。在 Ubuntu 可以透過套件管理工具安裝。
```
$ sudo apt install openjdk-17-jdk
```

現在可以下載並執行 Ghidra 了。
```
$ wget https://github.com/NationalSecurityAgency/ghidra/releases/download/Ghidra_11.0.1_build/ghidra_11.0.1_PUBLIC_20240130.zip
$ unzip ghidra_11.0.1_PUBLIC_20240130.zip
$ cd ghidra_11.0.1_PUBLIC
$ $ ./ghidraRun
```

第一次啟動時會顯示 Ghidra User Agreement。

![Agreement](Agreement.png)

同意條款後就會進入專案主視窗。

![noproject](noproject.png)

從選單選取 `File->New Project` 建立專案。接著會出現選擇專案類型的視窗。

![new_project1](new_project1.png)

選擇預設的 `Non-Shared Project`，按一下 `Next`。

在下一個視窗設定 `Project Directory` 和 `Project Name`。

![new_project2](new_project2.png)

接著就能在 Ghidra 主視窗看到剛建立的專案。

![test_project](test_project.png)

接下來匯入 `*.efi` 檔進行分析。從選單選取 `File->Import File`。先從最簡單的 UEFI Module 開始，選擇我們的 `SimplestApp.efi` 應用程式。

下一個視窗中，Ghidra 會將它辨識為 PE 格式的執行檔。保留原有設定，按一下 `OK`。

![fileparse](fileparse.png)

Ghidra 會列出檔案的相關資訊。

![fileinfo](fileinfo.png)

接著應用程式就會出現在專案底下。

![projectwithapp](projectwithapp.png)

按兩下 `SimplestApp.efi`，在 `CodeBrowser` 視窗中開啟。

Ghidra 會詢問是否分析檔案。按一下 `Yes`。

![analyze1](analyze1.png)

接著會出現 `Analysis Options` 視窗，可以選擇要對這個檔案執行哪些 `Analyzers`。點選個別分析器就能閱讀說明。這裡不用修改設定，準備好後按一下 `Analyze` 即可。

![analyze2](analyze2.png)

以下是執行所有預設分析器後的 Ghidra 畫面。

![analyze3](analyze3.png)

從右側視窗可以看到，Ghidra 已成功反編譯我們的 UEFI Module。
```cpp
/* WARNING: Globals starting with '_' overlap smaller symbols at the same address */

undefined8 entry(longlong param_1,longlong param_2)

{
  _DAT_00001750 = param_1;
  if (param_1 == 0) {
    FUN_00000e0b();
  }
  _DAT_00001748 = param_2;
  if (param_2 == 0) {
    FUN_00000e0b();
  }
  _.data = *(longlong *)(param_2 + 0x60);
  if (_.data == 0) {
    FUN_00000e0b();
  }
  return 0;
}
```

這份輸出已可用來分析，不過還能讓它更容易閱讀。

Ghidra 的優點之一是能透過外掛程式擴充功能。在研究反組譯結果之前，先認識 `efiSeek` 外掛程式。

# `efiSeek`

[`efiSeek`](https://github.com/DSecurity/efiSeek) 是協助分析 UEFI 韌體的 Ghidra 外掛程式，主要功能如下。
- 尋找已知的 EFI GUID。
- 辨識以 `LOCATE_PROTOCOL` 函式尋找的 Protocol。
- 辨識用作 `NOTIFY` 的函式。
- 辨識 Module 透過 `INSTALL_PROTOCOL_INTERFACE` 安裝的 Protocol。
- 辨識中斷處理函式，例如硬體中斷、軟體中斷或子中斷的處理函式。
- 提供腳本，在 Headless 模式匯入時，將 EFI Module 載入對應的目錄。
- 依中繼資料將 SMM Module 分類到不同資料夾（其餘略）。

複製儲存庫並建置。
```
$ git clone https://github.com/DSecurity/efiSeek.git
$ cd efiSeek/
$ chmod +x gradlew
$ GHIDRA_INSTALL_DIR=~/ghidra/ghidra_11.0.1_PUBLIC ./gradlew			# set your path to the GHIDRA_INSTALL_DIR
```

接著把產生的 `*.zip` 壓縮檔複製到 Ghidra 的 `Extensions/Ghidra/` 資料夾。
```
$ cp dist/ghidra_11.0.1_PUBLIC_20240330_efiSeek.zip  ../ghidra_11.0.1_PUBLIC/Extensions/Ghidra/
```

關閉 Ghidra 視窗後重新啟動。

從選單選取 `File->Install Extensions`。開啟的視窗中應該會看到 `efiSeek` 外掛程式。

![efiSeek1](efiSeek1.png)

勾選這個選項，按一下 `OK`。

![efiSeekr2](efiSeek2.png)

Ghidra 會提示你必須重新啟動。

![efiSeek3](efiSeek3.png)

按一下 `OK`，再重新啟動 Ghidra。

按兩下開啟 `SimplestApp.efi`。

現在分析器選項中應該會出現 `efiSeek` 外掛程式。

![efiSeek4](efiSeek4.png)

以下是分析完成後的 `CodeBrowser` 視窗。

![efiSeek5](efiSeek5.png)

可以看到反編譯的輸出更容易閱讀了。
```cpp
EFI_STATUS ModuleEntryPoint(EFI_HANDLE ImageHandle,EFI_SYSTEM_TABLE *SystemTable)

{
  gImageHandle_37 = ImageHandle;
  if (ImageHandle == (EFI_HANDLE)0x0) {
    FUN_80000e0b();
  }
  gST_36 = SystemTable;
  if (SystemTable == (EFI_SYSTEM_TABLE *)0x0) {
    FUN_80000e0b();
  }
  gBS_35 = SystemTable->BootServices;
  if (gBS_35 == (EFI_BOOT_SERVICES *)0x0) {
    FUN_80000e0b();
  }
  return 0;
}
```

# 反編譯器的輸出

試著解讀反編譯器的輸出。先看應用程式的原始碼。

```cpp
EFI_STATUS
EFIAPI
UefiMain (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  return EFI_SUCCESS;
}
```

```
[Defines]
  INF_VERSION                    = 1.25
  BASE_NAME                      = SimplestApp
  FILE_GUID                      = 4a298956-fbe0-47fb-ae3a-2d5a0a959a26
  MODULE_TYPE                    = UEFI_APPLICATION
  VERSION_STRING                 = 1.0
  ENTRY_POINT                    = UefiMain

[Sources]
  SimplestApp.c

[Packages]
  MdePkg/MdePkg.dec

[LibraryClasses]
  UefiApplicationEntryPoint
```

為什麼反編譯結果比原始碼多出這麼多程式碼？關鍵在於 `UefiApplicationEntryPoint` 這個 Library Class。

這個 Module 對 `_ModuleEntryPoint` 的定義如下。
```cpp
EFI_STATUS
EFIAPI
_ModuleEntryPoint (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  EFI_STATUS  Status;

  if (_gUefiDriverRevision != 0) {
    //
    // Make sure that the EFI/UEFI spec revision of the platform is >= EFI/UEFI spec revision of the application.
    //
    if (SystemTable->Hdr.Revision < _gUefiDriverRevision) {
      return EFI_INCOMPATIBLE_VERSION;
    }
  }

  //
  // Call constructor for all libraries.
  //
  ProcessLibraryConstructorList (ImageHandle, SystemTable);

  //
  // Call the module's entry point
  //
  Status = ProcessModuleEntryPointList (ImageHandle, SystemTable);

  //
  // Process destructor for all libraries.
  //
  ProcessLibraryDestructorList (ImageHandle, SystemTable);

  //
  // Return the return status code from the driver entry point
  //
  return Status;
}
```

大部分函式的定義都可以在自動產生的 `AutoGen.c` 檔案中找到（`Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/SimplestApp/SimplestApp/DEBUG/AutoGen.c`）。
```cpp
RETURN_STATUS
EFIAPI
PlatformDebugLibIoPortConstructor (
  VOID
  );

EFI_STATUS
EFIAPI
UefiBootServicesTableLibConstructor (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  );


VOID
EFIAPI
ProcessLibraryConstructorList (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  EFI_STATUS  Status;

  Status = PlatformDebugLibIoPortConstructor ();
  ASSERT_RETURN_ERROR (Status);

  Status = UefiBootServicesTableLibConstructor (ImageHandle, SystemTable);
  ASSERT_EFI_ERROR (Status);

}



VOID
EFIAPI
ProcessLibraryDestructorList (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{

}

const UINT32 _gUefiDriverRevision = 0x00000000U;


EFI_STATUS
EFIAPI
ProcessModuleEntryPointList (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )

{
  return UefiMain (ImageHandle, SystemTable);
}
```

編譯器已將空函式和對靜態變數 `_gUefiDriverRevision` 的檢查最佳化掉。由於應用程式的 Entry Point 幾乎是空的，`ProcessModuleEntryPointList`（也就是 `UefiMain`）也不會留下什麼程式碼。因此，反編譯結果中實際看到的程式碼來自 `ProcessLibraryConstructorList`（也就是 `UefiBootServicesTableLibConstructor`）。

查看 [UefiApplicationEntryPoint.inf](https://github.com/tianocore/edk2/blob/master/MdePkg/Library/UefiApplicationEntryPoint/UefiApplicationEntryPoint.inf)，就會發現它本身就使用了 [`UefiBootServicesTableLib`](https://github.com/tianocore/edk2/blob/master/MdePkg/Library/UefiBootServicesTableLib/UefiBootServicesTableLib.inf) 這個 Library Class。這就是它出現在 `AutoGen.c` 中的原因。

接著看 [UefiBootServicesTableLib 原始碼](https://github.com/tianocore/edk2/blob/master/MdePkg/Library/UefiBootServicesTableLib/UefiBootServicesTableLib.c)。
```cpp
EFI_HANDLE         gImageHandle = NULL;
EFI_SYSTEM_TABLE   *gST         = NULL;
EFI_BOOT_SERVICES  *gBS         = NULL;

/**
  The constructor function caches the pointer of Boot Services Table.

  The constructor function caches the pointer of Boot Services Table through System Table.
  It will ASSERT() if the pointer of System Table is NULL.
  It will ASSERT() if the pointer of Boot Services Table is NULL.
  It will always return EFI_SUCCESS.

  @param  ImageHandle   The firmware allocated handle for the EFI image.
  @param  SystemTable   A pointer to the EFI System Table.

  @retval EFI_SUCCESS   The constructor always returns EFI_SUCCESS.

**/

EFI_STATUS
EFIAPI
UefiBootServicesTableLibConstructor (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  //
  // Cache the Image Handle
  //
  gImageHandle = ImageHandle;
  ASSERT (gImageHandle != NULL);

  //
  // Cache pointer to the EFI System Table
  //
  gST = SystemTable;
  ASSERT (gST != NULL);

  //
  // Cache pointer to the EFI Boot Services Table
  //
  gBS = SystemTable->BootServices;
  ASSERT (gBS != NULL);

  return EFI_SUCCESS;
}
```

這正是我們在 Ghidra 看到的反編譯結果！再列一次方便比較。
```cpp
EFI_STATUS ModuleEntryPoint(EFI_HANDLE ImageHandle,EFI_SYSTEM_TABLE *SystemTable)

{
  gImageHandle_37 = ImageHandle;
  if (ImageHandle == (EFI_HANDLE)0x0) {
    FUN_80000e0b();
  }
  gST_36 = SystemTable;
  if (SystemTable == (EFI_SYSTEM_TABLE *)0x0) {
    FUN_80000e0b();
  }
  gBS_35 = SystemTable->BootServices;
  if (gBS_35 == (EFI_BOOT_SERVICES *)0x0) {
    FUN_80000e0b();
  }
  return 0;
}
```

反編譯器表現得很好，兩份程式碼幾乎可以逐行對應。

當然，兩者不可能完全一致。例如 C 前置處理器已經將 `EFI_SUCCESS` 和 `NULL` 這兩個巨集替換為 0。這些資訊在編譯過程中已經遺失，反編譯器也無法還原。

此外，原本使用 `ASSERT` 巨集的位置會看到實際的函式 `FUN_80000e0b()`。在反編譯視窗中按兩下即可查看實作，不過這個函式相當長。

從這個例子還可以看出編譯器如何移除空函式，以及如何進行尾端呼叫最佳化。

整體而言，程式流程很容易理解，也和原始碼一致。

# `SimpleDriver`

接著試著反編譯 UEFI Driver。從選單選取 `File->Import File`，載入 `SimpleDriver` 這個 UEFI Driver。

以下是它的原始碼。
```cpp
EFI_STATUS
EFIAPI
SimpleDriverUnload (
  EFI_HANDLE ImageHandle
  )
{
  Print(L"Bye-bye from driver!\n");

  return EFI_SUCCESS;
}

EFI_STATUS
EFIAPI
SimpleDriverEntryPoint (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  Print(L"Hello from driver!\n");

  return EFI_SUCCESS;
}
```

以下是 INF 檔。
```
[Defines]
  INF_VERSION                    = 1.25
  BASE_NAME                      = SimpleDriver
  FILE_GUID                      = 384aeb18-105d-4af1-bf17-5e349e8f4d4c
  MODULE_TYPE                    = UEFI_DRIVER
  VERSION_STRING                 = 1.0
  ENTRY_POINT                    = SimpleDriverEntryPoint
  UNLOAD_IMAGE                   = SimpleDriverUnload

[Sources]
  SimpleDriver.c

[Packages]
  MdePkg/MdePkg.dec

[LibraryClasses]
  UefiDriverEntryPoint
  UefiLib
```

反編譯結果如下。
```cpp
EFI_STATUS ModuleEntryPoint(EFI_HANDLE ImageHandle,EFI_SYSTEM_TABLE *SystemTable)

{
  char *pcVar1;
  EFI_GUID *SystemTable_00;
  undefined8 in_R9;
  void *local_20;

  gImageHandle_136 = ImageHandle;
  if (ImageHandle == (EFI_HANDLE)0x0) {
    FUN_8000108b();
  }
  gST_139 = SystemTable;
  if (SystemTable == (EFI_SYSTEM_TABLE *)0x0) {
    FUN_8000108b();
  }
  gBS_138 = SystemTable->BootServices;
  if (gBS_138 == (EFI_BOOT_SERVICES *)0x0) {
    FUN_8000108b();
  }
  gRS_137 = SystemTable->RuntimeServices;
  if (gRS_137 == (EFI_RUNTIME_SERVICES *)0x0) {
    FUN_8000108b();
  }
  SystemTable_00 = &EFI_LOADED_IMAGE_PROTOCOL_GUID;
  pcVar1 = (char *)(*gBS_138->HandleProtocol)(ImageHandle,&EFI_LOADED_IMAGE_PROTOCOL_GUID,&local_20)
  ;
  if ((longlong)pcVar1 < 0) {
    FUN_800011c0();
    pcVar1 = s_!(((INTN)(RETURN_STATUS)(Status)_80001a92;
    SystemTable_00 = (EFI_GUID *)0x74;
    FUN_8000108b();
  }
  *(undefined **)((longlong)local_20 + 0x58) = &LAB_8000140a;
  FUN_80001259((byte *)u_Hello_from_driver!_80001cb6,(EFI_SYSTEM_TABLE *)SystemTable_00,pcVar1,in_R9
              );
  return 0;
}
```

同樣從 Entry Point 看起。Driver 使用的是 [`UefiDriverEntryPoint`](https://github.com/tianocore/edk2/blob/master/MdePkg/Library/UefiDriverEntryPoint/UefiDriverEntryPoint.inf)，其中對 `_ModuleEntryPoint` 的定義如下。

```cpp
EFI_STATUS
EFIAPI
_ModuleEntryPoint (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  EFI_STATUS                 Status;
  EFI_LOADED_IMAGE_PROTOCOL  *LoadedImage;

  if (_gUefiDriverRevision != 0) {
    //
    // Make sure that the EFI/UEFI spec revision of the platform is >= EFI/UEFI spec revision of the driver
    //
    if (SystemTable->Hdr.Revision < _gUefiDriverRevision) {
      return EFI_INCOMPATIBLE_VERSION;
    }
  }

  //
  // Call constructor for all libraries
  //
  ProcessLibraryConstructorList (ImageHandle, SystemTable);

  //
  //  Install unload handler...
  //
  if (_gDriverUnloadImageCount != 0) {
    Status = gBS->HandleProtocol (
                    ImageHandle,
                    &gEfiLoadedImageProtocolGuid,
                    (VOID **)&LoadedImage
                    );
    ASSERT_EFI_ERROR (Status);
    LoadedImage->Unload = _DriverUnloadHandler;
  }

  //
  // Call the driver entry point
  //
  Status = ProcessModuleEntryPointList (ImageHandle, SystemTable);

  //
  // If all of the drivers returned errors, then invoke all of the library destructors
  //
  if (EFI_ERROR (Status)) {
    ProcessLibraryDestructorList (ImageHandle, SystemTable);
  }

  //
  // Return the cummalative return status code from all of the driver entry points
  //
  return Status;
}
```

和之前一樣，看看 `AutoGen.c` 檔案（`Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/SimpleDriver/SimpleDriver/DEBUG/AutoGen.c`）。
```cpp
RETURN_STATUS
EFIAPI
PlatformDebugLibIoPortConstructor (
  VOID
  );

EFI_STATUS
EFIAPI
UefiBootServicesTableLibConstructor (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  );

EFI_STATUS
EFIAPI
UefiRuntimeServicesTableLibConstructor (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  );

EFI_STATUS
EFIAPI
UefiLibConstructor (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  );


VOID
EFIAPI
ProcessLibraryConstructorList (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  EFI_STATUS  Status;

  Status = PlatformDebugLibIoPortConstructor ();
  ASSERT_RETURN_ERROR (Status);

  Status = UefiBootServicesTableLibConstructor (ImageHandle, SystemTable);
  ASSERT_EFI_ERROR (Status);

  Status = UefiRuntimeServicesTableLibConstructor (ImageHandle, SystemTable);
  ASSERT_EFI_ERROR (Status);

  Status = UefiLibConstructor (ImageHandle, SystemTable);
  ASSERT_EFI_ERROR (Status);

}



VOID
EFIAPI
ProcessLibraryDestructorList (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{

}

const UINT32 _gUefiDriverRevision = 0x00000000U;
const UINT32 _gDxeRevision = 0x00000000U;


EFI_STATUS
EFIAPI
ProcessModuleEntryPointList (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )

{
  return SimpleDriverEntryPoint (ImageHandle, SystemTable);
}

...

GLOBAL_REMOVE_IF_UNREFERENCED const UINT8 _gDriverUnloadImageCount = 1U;


EFI_STATUS
EFIAPI
ProcessModuleUnloadList (
  IN EFI_HANDLE        ImageHandle
  )
{
  return SimpleDriverUnload (ImageHandle);
}
```

因為編譯時就已經知道變數的值，`if (_gUefiDriverRevision != 0)` 這項檢查又被最佳化掉了。

我們已經知道，`ProcessLibraryConstructorList(...)` 會加入各個 Library 的 Constructor 程式碼。這裡包含 `UefiBootServicesTableLib`（由 [`UefiDriverEntryPoint.inf` 本身](https://github.com/tianocore/edk2/blob/master/MdePkg/Library/UefiDriverEntryPoint/UefiDriverEntryPoint.inf) 使用）、`UefiRuntimeServicesTableLib`（由 [`UefiLib`](https://github.com/tianocore/edk2/blob/master/MdePkg/Library/UefiLib/UefiLib.inf) 使用，我們為了呼叫 `Print` 才把它加入 Driver），還有 `UefiLib` 本身的 Constructor。最後一個 Constructor 基本上是空函式（[https://github.com/tianocore/edk2/blob/master/MdePkg/Library/UefiLib/UefiLib.c](https://github.com/tianocore/edk2/blob/master/MdePkg/Library/UefiLib/UefiLib.c)），
```
EFI_STATUS
EFIAPI
UefiLibConstructor (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  return EFI_SUCCESS;
}
```
所以編譯器將它最佳化掉了。

因此，Library 初始化程式碼的反編譯結果如下。
```cpp
  gImageHandle_136 = ImageHandle;
  if (ImageHandle == (EFI_HANDLE)0x0) {
    FUN_8000108b();
  }
  gST_139 = SystemTable;
  if (SystemTable == (EFI_SYSTEM_TABLE *)0x0) {
    FUN_8000108b();
  }
  gBS_138 = SystemTable->BootServices;
  if (gBS_138 == (EFI_BOOT_SERVICES *)0x0) {
    FUN_8000108b();
  }
  gRS_137 = SystemTable->RuntimeServices;
  if (gRS_137 == (EFI_RUNTIME_SERVICES *)0x0) {
    FUN_8000108b();
  }
```

執行 `ProcessLibraryConstructorList(...)` 之後，接著會呼叫 `HandleProtocol`。
```cpp
if (_gDriverUnloadImageCount != 0) {
  Status = gBS->HandleProtocol (
                  ImageHandle,
                  &gEfiLoadedImageProtocolGuid,
                  (VOID **)&LoadedImage
                  );
  ASSERT_EFI_ERROR (Status);
  LoadedImage->Unload = _DriverUnloadHandler;
}
```

編譯器又把全域變數的檢查最佳化掉了（這裡的變數是 `_gDriverUnloadImageCount`）。
```cpp
  char *pcVar1;
  EFI_GUID *SystemTable_00;
  void *local_20;
  ...

  SystemTable_00 = &EFI_LOADED_IMAGE_PROTOCOL_GUID;
  pcVar1 = (char *)(*gBS_138->HandleProtocol)(ImageHandle,&EFI_LOADED_IMAGE_PROTOCOL_GUID,&local_20)
  ;
  if ((longlong)pcVar1 < 0) {
    FUN_800011c0();
    pcVar1 = s_!(((INTN)(RETURN_STATUS)(Status)_80001a92;
    SystemTable_00 = (EFI_GUID *)0x74;
    FUN_8000108b();
  }
  *(undefined **)((longlong)local_20 + 0x58) = &LAB_8000140a
```

注意 `HandleProtocol` 的第二個引數。上面先讓 `SystemTable_00` 指向 `EFI_LOADED_IMAGE_PROTOCOL_GUID`，呼叫時則直接傳入該 GUID 的位址，兩種表示法等效。變數名稱可能是 `efiSeek` 推斷有誤。`((longlong)pcVar1 < 0)` 條件下的程式碼都對應 `ASSERT_EFI_ERROR (Status)` 檢查，先不用深究。`local_20` 就是我們的 `EFI_LOADED_IMAGE_PROTOCOL  *LoadedImage` 變數，而 `local_20 + 0x58` 是存放 `LoadedImage->Unload` 函式指標的位置。若要驗證，可以查看 `EFI_LOADED_IMAGE_PROTOCOL` 的定義，計算 `Unload` 欄位的位移。
```cpp
typedef struct {
   UINT32                        Revision;
   EFI_HANDLE                    ParentHandle;
   EFI_System_Table              *SystemTable;

   // Source location of the image
   EFI_HANDLE                    DeviceHandle;
   EFI_DEVICE_PATH_PROTOCOL      *FilePath;
   VOID                          *Reserved;

   // Image’s load options
   UINT32                        LoadOptionsSize;
   VOID                          *LoadOptions;

   // Location where image was loaded
   VOID                          *ImageBase;
   UINT64                        ImageSize;
   EFI_MEMORY_TYPE               ImageCodeType;
   EFI_MEMORY_TYPE               ImageDataType;
   EFI_IMAGE_UNLOAD              Unload;
} EFI_LOADED_IMAGE_PROTOCOL;
```

因此，`LAB_8000140a` 應該就是 `SimpleDriverUnload` 函式。按兩下 `LAB_8000140a` 跳到定義，就能看到 `SimpleDriverUnload` 的內容。
```cpp
undefined8
UndefinedFunction_8000140a
          (undefined8 param_1,EFI_SYSTEM_TABLE *param_2,undefined8 param_3,undefined8 param_4)

{
  FUN_80001259((byte *)u_Bye-bye_from_driver!_80001b14,param_2,param_3,param_4);
  return 0;
}
```
很明顯，`FUN_80001259` 就是 `Print` 函式。

最後，反編譯結果的最後一行來自以下原始碼。
```
  //
  // Call the driver entry point
  //
  Status = ProcessModuleEntryPointList (ImageHandle, SystemTable);

  ...

  return Status;
```

可以看到編譯器直接把 Driver 的 Entry Point 裡的 `Print` 敘述放了進來。
```cpp
  FUN_80001259((byte *)u_Hello_from_driver!_80001cb6,(EFI_SYSTEM_TABLE *)SystemTable_00,pcVar1,in_R9);
  return 0;
```

到這裡就解讀完整份反編譯結果了。這個例子再次展示編譯器如何大量使用尾端呼叫和行內展開最佳化，以及如何移除空函式。

# SimpleShellApp

試著反編譯一個使用 Shell Entry Point 的應用程式。以簡單的 `SimpleShellApp.efi` 為例，以下是它的 `*.c` 檔。
```cpp
INTN EFIAPI ShellAppMain(IN UINTN Argc, IN CHAR16 **Argv)
{
  gST->ConOut->OutputString(gST->ConOut, L"Hello again!\n");
  Print(L"Bye!\n");

  for (UINTN i=Argc; i>0; i--) {
    Print(L"Arg[%d]=%s\n", Argc-i, Argv[Argc-i]);
  }
  return 0;
}
```

對應的 INF 檔如下。
```
[Defines]
  INF_VERSION                    = 1.25
  BASE_NAME                      = SimpleShellApp
  FILE_GUID                      = 2afd1202-545e-4f8d-b8fb-bc179e84ddc8
  MODULE_TYPE                    = UEFI_APPLICATION
  VERSION_STRING                 = 1.0
  ENTRY_POINT                    = ShellCEntryLib

[Sources]
  SimpleShellApp.c

[Packages]
  MdePkg/MdePkg.dec

[LibraryClasses]
  UefiLib
  ShellCEntryLib
```

這個 Module 的反編譯結果如下。
```cpp
EFI_STATUS ModuleEntryPoint(EFI_HANDLE ImageHandle,EFI_SYSTEM_TABLE *SystemTable)

{
  EFI_STATUS EVar1;
  EFI_SYSTEM_TABLE *ImageHandle0;
  EFI_SYSTEM_TABLE *SystemTable93;
  EFI_SYSTEM_TABLE ***Interface;
  EFI_HANDLE pvVar2;
  EFI_SYSTEM_TABLE **local_28;
  EFI_SYSTEM_TABLE **local_20;

  gImageHandle_152 = ImageHandle;
  if (ImageHandle == (EFI_HANDLE)0x0) {
    FUN_8000108b();
  }
  gST_154 = SystemTable;
  if (SystemTable == (EFI_SYSTEM_TABLE *)0x0) {
    FUN_8000108b();
  }
  gBS_151 = SystemTable->BootServices;
  if (gBS_151 == (EFI_BOOT_SERVICES *)0x0) {
    FUN_8000108b();
  }
  gRS_153 = SystemTable->RuntimeServices;
  if (gRS_153 == (EFI_RUNTIME_SERVICES *)0x0) {
    FUN_8000108b();
  }
  Interface = &local_28;
  local_28 = (EFI_SYSTEM_TABLE **)0x0;
  local_20 = (EFI_SYSTEM_TABLE **)0x0;
  pvVar2 = ImageHandle;
  EVar1 = (*SystemTable->BootServices->OpenProtocol)
                    (ImageHandle,&EFI_SHELL_PARAMETERS_PROTOCOL_GUID,Interface,ImageHandle,
                     (EFI_HANDLE)0x0,2);
  if ((longlong)EVar1 < 0) {
    Interface = &local_20;
    EVar1 = (*SystemTable->BootServices->OpenProtocol)
                      (ImageHandle,&SHELL_INTERFACE_PROTOCOL_GUID,Interface,ImageHandle,
                       (EFI_HANDLE)0x0,2);
    if ((longlong)EVar1 < 0) {
      FUN_8000108b();
      return 0xffffffffffffffff;
    }
    SystemTable93 = local_20[2];
    ImageHandle0 = local_20[3];
  }
  else {
    ImageHandle0 = local_28[1];
    SystemTable93 = *local_28;
    ImageHandle = pvVar2;
  }
  EVar1 = FUN_8000140a(ImageHandle0,SystemTable93,Interface,ImageHandle);
  return EVar1;
}
```

同樣從 Entry Point 開始。這次使用 `ShellCEntryLib`。查看 INF 檔就會發現，它只是將 `UefiApplicationEntryPoint` 再封裝一層，詳見 [`https://github.com/tianocore/edk2/blob/master/ShellPkg/Library/UefiShellCEntryLib/UefiShellCEntryLib.inf`](https://github.com/tianocore/edk2/blob/master/ShellPkg/Library/UefiShellCEntryLib/UefiShellCEntryLib.inf)。

先前研究過 `UefiApplicationEntryPoint` 這個 Entry Point，知道它一開始會呼叫所有 Library 的 Constructor。以下反編譯結果就來自這部分。
```cpp
gImageHandle_152 = ImageHandle;
if (ImageHandle == (EFI_HANDLE)0x0) {
  FUN_8000108b();
}
gST_154 = SystemTable;
if (SystemTable == (EFI_SYSTEM_TABLE *)0x0) {
  FUN_8000108b();
}
gBS_151 = SystemTable->BootServices;
if (gBS_151 == (EFI_BOOT_SERVICES *)0x0) {
  FUN_8000108b();
}
gRS_153 = SystemTable->RuntimeServices;
if (gRS_153 == (EFI_RUNTIME_SERVICES *)0x0) {
  FUN_8000108b();
}
```
這裡沒有新內容，繼續往下看。複習一下，執行完 Library 的 Constructor 後，`UefiApplicationEntryPoint` 會呼叫 `ProcessModuleEntryPointList` 函式。

查看 `Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/SimpleShellApp/SimpleShellApp/DEBUG/AutoGen.c`，就會知道這個呼叫如何連到 `ShellCEntryLib` 這個 Entry Point。
```cpp
EFI_STATUS
EFIAPI
ProcessModuleEntryPointList (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )

{
  return ShellCEntryLib (ImageHandle, SystemTable);
}
```

`ShellCEntryLib` 的實作位於 [`ShellPkg/Library/UefiShellCEntryLib/UefiShellCEntryLib.c`](https://github.com/tianocore/edk2/blob/master/ShellPkg/Library/UefiShellCEntryLib/UefiShellCEntryLib.c)。
```cpp
EFI_STATUS
EFIAPI
ShellCEntryLib (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  INTN                           ReturnFromMain;
  EFI_SHELL_PARAMETERS_PROTOCOL  *EfiShellParametersProtocol;
  EFI_SHELL_INTERFACE            *EfiShellInterface;
  EFI_STATUS                     Status;

  ReturnFromMain             = -1;
  EfiShellParametersProtocol = NULL;
  EfiShellInterface          = NULL;

  Status = SystemTable->BootServices->OpenProtocol (
                                        ImageHandle,
                                        &gEfiShellParametersProtocolGuid,
                                        (VOID **)&EfiShellParametersProtocol,
                                        ImageHandle,
                                        NULL,
                                        EFI_OPEN_PROTOCOL_GET_PROTOCOL
                                        );
  if (!EFI_ERROR (Status)) {
    //
    // use shell 2.0 interface
    //
    ReturnFromMain = ShellAppMain (
                       EfiShellParametersProtocol->Argc,
                       EfiShellParametersProtocol->Argv
                       );
  } else {
    //
    // try to get shell 1.0 interface instead.
    //
    Status = SystemTable->BootServices->OpenProtocol (
                                          ImageHandle,
                                          &gEfiShellInterfaceGuid,
                                          (VOID **)&EfiShellInterface,
                                          ImageHandle,
                                          NULL,
                                          EFI_OPEN_PROTOCOL_GET_PROTOCOL
                                          );
    if (!EFI_ERROR (Status)) {
      //
      // use shell 1.0 interface
      //
      ReturnFromMain = ShellAppMain (
                         EfiShellInterface->Argc,
                         EfiShellInterface->Argv
                         );
    } else {
      ASSERT (FALSE);
    }
  }

  return ReturnFromMain;
}
```

這和以下反編譯結果很相似。
```cpp
EFI_STATUS EVar1;
EFI_SYSTEM_TABLE *ImageHandle0;
EFI_SYSTEM_TABLE *SystemTable93;
EFI_SYSTEM_TABLE ***Interface;
EFI_HANDLE pvVar2;
EFI_SYSTEM_TABLE **local_28;
EFI_SYSTEM_TABLE **local_20;

...

Interface = &local_28;
local_28 = (EFI_SYSTEM_TABLE **)0x0;
local_20 = (EFI_SYSTEM_TABLE **)0x0;
pvVar2 = ImageHandle;
EVar1 = (*SystemTable->BootServices->OpenProtocol)
                  (ImageHandle,&EFI_SHELL_PARAMETERS_PROTOCOL_GUID,Interface,ImageHandle,
                   (EFI_HANDLE)0x0,2);
if ((longlong)EVar1 < 0) {
  Interface = &local_20;
  EVar1 = (*SystemTable->BootServices->OpenProtocol)
                    (ImageHandle,&SHELL_INTERFACE_PROTOCOL_GUID,Interface,ImageHandle,
                     (EFI_HANDLE)0x0,2);
  if ((longlong)EVar1 < 0) {
    FUN_8000108b();
    return 0xffffffffffffffff;
  }
  SystemTable93 = local_20[2];
  ImageHandle0 = local_20[3];
}
else {
  ImageHandle0 = local_28[1];
  SystemTable93 = *local_28;
  ImageHandle = pvVar2;
}
EVar1 = FUN_8000140a(ImageHandle0,SystemTable93,Interface,ImageHandle);
return EVar1;
```

將輸出與原始碼對照，就能找出反編譯器判讀有誤的地方。

例如，`local_28` 的型別應該是 `EFI_SHELL_PARAMETERS_PROTOCOL*`，`local_20` 的型別應該是 `EFI_SHELL_INTERFACE*`。可惜 Ghidra 的 `efiSeek` 外掛程式不認得這些型別。它還經常把指標推斷為 `EFI_SYSTEM_TABLE*`，即使使用 `VOID*` 之類的型別更合適。因此別被到處出現的 `EFI_SYSTEM_TABLE` 誤導。`ImageHandle` 和 `SystemTable` 也一樣。反編譯器可能替與 `ImageHandle` 或 `SystemTable` 毫無關係的變數加上這些前綴。例如輸出中的 `ImageHandle0` 和 `SystemTable93`，其實是主控台應用程式的 `UINTN Argc` 和 `CHAR16 **Argv` 引數。所以有時關閉 `efiSeek` 外掛程式，只使用原生型別，反而更容易判讀。
```cpp
undefined8 entry(longlong param_1,longlong param_2)

{
  longlong lVar1;
  longlong lVar2;
  undefined8 uVar3;
  ulonglong *puVar4;
  longlong **pplVar5;
  longlong *local_28;
  longlong *local_20;

  <...>

  pplVar5 = &local_28;
  local_28 = (longlong *)0x0;
  local_20 = (longlong *)0x0;
  lVar2 = param_1;
  lVar1 = (**(code **)(*(longlong *)(param_2 + 0x60) + 0x118))
                    (param_1,&DAT_00002150,pplVar5,param_1,0,2);
  if (lVar1 < 0) {
    pplVar5 = &local_20;
    lVar2 = (**(code **)(*(longlong *)(param_2 + 0x60) + 0x118))(param_1,&.data,pplVar5,param_1,0,2)
    ;
    if (lVar2 < 0) {
      FUN_0000108b();
      return 0xffffffffffffffff;
    }
    lVar1 = local_20[2];
    puVar4 = (ulonglong *)local_20[3];
  }
  else {
    puVar4 = (ulonglong *)local_28[1];
    lVar1 = *local_28;
    param_1 = lVar2;
  }
  uVar3 = FUN_0000140a(puVar4,lVar1,pplVar5,param_1);
  return uVar3;
}
```

另一個看起來很奇怪的地方是 `local_20[3]` 這種陣列存取方式。解讀時先把 `local_20` 視為一般記憶體指標（即 `VOID*`），暫時不管它指向哪個 Protocol。接著將陣列存取換算成位移，如下所示。
```
local_20[3]  =  (void*)local_20 + sizeof(void*)*3
```

要了解這些位移的來源，需要查看 [`EFI_SHELL_PARAMETERS_PROTOCOL`](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Protocol/ShellParameters.h) 和 [`EFI_SHELL_INTERFACE`](https://github.com/tianocore/edk2/blob/master/ShellPkg/Include/Protocol/EfiShellInterface.h) 的定義。

```cpp
typedef struct _EFI_SHELL_PARAMETERS_PROTOCOL {
  CHAR16               **Argv;
  UINTN                Argc;
  SHELL_FILE_HANDLE    StdIn;
  SHELL_FILE_HANDLE    StdOut;
  SHELL_FILE_HANDLE    StdErr;
} EFI_SHELL_PARAMETERS_PROTOCOL;
```
```cpp
typedef struct {
  EFI_HANDLE                   ImageHandle;
  EFI_LOADED_IMAGE_PROTOCOL    *Info;
  CHAR16                       **Argv;
  UINTN                        Argc;
  CHAR16                       **RedirArgv;
  UINTN                        RedirArgc;
  EFI_FILE_PROTOCOL            *StdIn;
  EFI_FILE_PROTOCOL            *StdOut;
  EFI_FILE_PROTOCOL            *StdErr;
  EFI_SHELL_ARG_INFO           *ArgInfo;
  BOOLEAN                      EchoOn;
} EFI_SHELL_INTERFACE;
```
仔細看定義就會發現，這些位移只是用來存取 `**Argv` 和 `Argc` 欄位。

最後，按一下反編譯結果末尾的 `FUN_8000140a`，跳到真正像我們原本程式的那段程式碼。
```cpp
undefined8
FUN_8000140a(EFI_HANDLE ImageHandle0,EFI_SYSTEM_TABLE *SystemTable93,undefined8 param_3,
            undefined8 param_4)

{
  wchar_t *SystemTable;
  EFI_SYSTEM_TABLE *SystemTable_00;

  SystemTable = u_Hello_again!_80001ba4;
  (*gST_154->ConOut->OutputString)(gST_154->ConOut,(CHAR16 *)u_Hello_again!_80001ba4);
  FUN_80001259((byte *)u_Bye!_80001bc0,(EFI_SYSTEM_TABLE *)SystemTable,param_3,param_4);
  for (SystemTable_00 = (EFI_SYSTEM_TABLE *)0x0; (EFI_SYSTEM_TABLE *)ImageHandle0 != SystemTable_00;
      SystemTable_00 = (EFI_SYSTEM_TABLE *)((longlong)&(SystemTable_00->Hdr).Signature + 1)) {
    FUN_80001259((byte *)u_Arg[%d]=%s_80001bcc,SystemTable_00,
                 (&(SystemTable93->Hdr).Signature)[(longlong)SystemTable_00],param_4);
  }
  return 0;
}
```

先別被 `for` 迴圈的條件嚇到。
```cpp
for (SystemTable_00 = (EFI_SYSTEM_TABLE *)0x0; (EFI_SYSTEM_TABLE *)ImageHandle0 != SystemTable_00; SystemTable_00 = (EFI_SYSTEM_TABLE *)((longlong)&(SystemTable_00->Hdr).Signature + 1))
```
這又是因為反編譯器錯誤推斷了 `EFI_SYSTEM_TABLE` 型別。

關閉 `efiSeek` 分析器後再看同一個敘述，就合理多了。
```cpp
for (puVar2 = (ulonglong *)0x0; param_1 != puVar2; puVar2 = (ulonglong *)((longlong)puVar2 + 1))
```

希望這個簡單的例子能讓你了解反編譯器的侷限，以及逆向工程中可能遇到的問題。

# OptionROM

Ghidra 預設無法直接解析 Option ROM。可以透過 [ghidra-firmware-utils](https://github.com/al3xtjames/ghidra-firmware-utils) 外掛程式加入這項功能。

下載後看看實際效果。

安裝流程和 `efiSeek` 外掛程式很相似。先下載並建置外掛程式。
```
$ git clone https://github.com/al3xtjames/ghidra-firmware-utils.git
$ cd ghidra-firmware-utils/
$ GHIDRA_INSTALL_DIR=~/ghidra/ghidra_11.0.1_PUBLIC ./gradlew                                                  # set your path to the GHIDRA_INSTALL_DIR
$ cp dist/ghidra_11.0.1_PUBLIC_20240305_ghidra-firmware-utils.zip ../ghidra_11.0.1_PUBLIC/Extensions/Ghidra/
```
重新啟動 Ghidra，開啟 `File->Install Extensions` 選單。

可用的外掛程式清單中應該會出現 `ghidra-firmware-utils`。

![ghidra-firmware-utils1](ghidra-firmware-utils1.png)

選取它並按一下 `OK` 安裝。完成後再重新啟動 Ghidra。

以 `pc-bios/efi-pcnet.rom` 這個 Option ROM 為例，它來自 `qemu` 的建置結果。現在將這個檔案匯入 Ghidra，會出現以下視窗。

![ghidra-firmware-utils2](ghidra-firmware-utils2.png)

按一下 `File System`，查看 Option ROM 內的映像檔。

![ghidra-firmware-utils3](ghidra-firmware-utils3.png)

可以看到，EFI 和 Legacy 映像檔都已成功從 Option ROM 解析出來。接下來可以選擇想分析的映像檔，在上面按右鍵，選取 `Import` 加入專案。

# 其他工具

另一個廣受歡迎的逆向工程框架是 [IDA Pro](https://hex-rays.com/ida-pro/)。它也有協助分析 UEFI Module 的外掛程式，例如 [efiXplorer](https://github.com/binarly-io/efiXplorer)。IDA Pro 的主要缺點是需要付費，所以本系列課程選用 Ghidra。若你對逆向工程有興趣，也值得了解一下。
