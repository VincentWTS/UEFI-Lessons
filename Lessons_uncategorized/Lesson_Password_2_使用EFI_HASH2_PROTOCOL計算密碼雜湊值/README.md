# Password 2｜VFR 的 `password` 輸入元素（二）使用 `EFI_HASH2_PROTOCOL` 計算密碼字串的雜湊值

[回到課程目錄](../../README.md#課程目錄)

上一課研究了 VFR 的 `password` 元素，並將密碼以明文存入 `varstore`。實際產品千萬不要這樣儲存密碼，這會造成安全漏洞！至少應儲存密碼的雜湊值，讓取得資料庫的人無法直接讀出原始密碼。

舉個簡單的例子。表單只有 `password element` 時，不會出現在 `HIIConfig dump` 的輸出中。但我在表單加入 `checkbox` 元素後，`HIIConfig dump` 就印出了 `varstore` 中的所有值，包括密碼欄位目前的值。
```
GUID=3cd7f2e79a69064692b6a35e4927c4d4 (E7F2D73C-699A-4606-92B6-A35E4927C4D4)
NAME=0046006f0072006d0044006100740061 (FormData)
PATH=010414009fcf89b211f9fd419bad2c92576886647fff0400 (VenHw(B289CF9F-F911-41FD-9BAD-2C9257688664))
OFFSET=0  WIDTH=0000000000000013  VALUE=0100000074006500720063006500730079006d
6D 00 79 00 73 00 65 00 63 00 72 00 65 00 74 00  | m.y.s.e.c.r.e.t.
00 00 01                                         | ...

GUID=3cd7f2e79a69064692b6a35e4927c4d4 (E7F2D73C-699A-4606-92B6-A35E4927C4D4)
NAME=0046006f0072006d0044006100740061 (FormData)
PATH=010414009fcf89b211f9fd419bad2c92576886647fff0400 (VenHw(B289CF9F-F911-41FD-9BAD-2C9257688664))
ALTCFG=0000
OFFSET=0012  WIDTH=0001  VALUE=01
01                                               | .

GUID=3cd7f2e79a69064692b6a35e4927c4d4 (E7F2D73C-699A-4606-92B6-A35E4927C4D4)
NAME=0046006f0072006d0044006100740061 (FormData)
PATH=010414009fcf89b211f9fd419bad2c92576886647fff0400 (VenHw(B289CF9F-F911-41FD-9BAD-2C9257688664))
ALTCFG=0001
OFFSET=0012  WIDTH=0001  VALUE=01
01                                               | .
```

這顯然有問題，密碼可能因此外洩。我不確定這是否屬於 EDK II 程式碼的漏洞，但至少可以改存密碼字串的 SHA-512 雜湊值，避免直接儲存原始密碼。

來看看如何實作。

UEFI 規格為雜湊計算定義了 `EFI_HASH2_PROTOCOL`。深入了解規格之前，先看如何取得它。

這個 Protocol 要透過標準的 EFI Service Binding 機制取得，不能直接沿用一般的 `LocateProtocol` 流程。要取得 `EFI_HASH2_PROTOCOL`，先呼叫 `CreateChild()`（由 `EFI_HASH2_SERVICE_BINDING_PROTOCOL` 提供），再對傳回的 Handle 呼叫 `HandleProtocol()`。卸載 Driver 時，則要呼叫 `DestroyChild` 釋放資源。

透過 Service Binding，多個 Driver 可以使用雜湊服務。單一 Driver 也能同時執行多個互不干擾的雜湊運算。

試著取得 `EFI_HASH2_PROTOCOL`。
```cpp
<...>

#include <Protocol/Hash2.h>
#include <Protocol/ServiceBinding.h>

<...>

EFI_SERVICE_BINDING_PROTOCOL* hash2ServiceBinding;
EFI_HASH2_PROTOCOL* hash2Protocol;
EFI_HANDLE hash2ChildHandle = NULL;

<...>

EFI_STATUS
EFIAPI
PasswordFormWithHashUnload (
  EFI_HANDLE ImageHandle
  )
{
  hash2ServiceBinding->DestroyChild(hash2ServiceBinding, hash2ChildHandle);

  <...>
}

EFI_STATUS
EFIAPI
PasswordFormWithHashEntryPoint (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
{
  EFI_STATUS Status;
  Status = gBS->LocateProtocol(&gEfiHash2ServiceBindingProtocolGuid,
                               NULL,
                               (VOID **)&hash2ServiceBinding);
  if (EFI_ERROR(Status)) {
    Print(L"Error! Can't locate gEfiHash2ServiceBindingProtocolGuid: %r\n", Status);
    return Status;
  }

  Status = hash2ServiceBinding->CreateChild(hash2ServiceBinding,
                                            &hash2ChildHandle);
  if (EFI_ERROR(Status)) {
    Print(L"Error! Can't create child on gEfiHash2ServiceBindingProtocolGuid: %r\n", Status);
    return Status;
  }

  Status = gBS->OpenProtocol(hash2ChildHandle,
                             &gEfiHash2ProtocolGuid,
                             (VOID **)&hash2Protocol,
                             NULL,
                             hash2ChildHandle,
                             EFI_OPEN_PROTOCOL_BY_HANDLE_PROTOCOL);
  if (EFI_ERROR(Status)) {
    Print(L"Error! Can't open gEfiHashProtocolGuid: %r\n", Status);
    return Status;
  }

  <...>
}
```

記得在 INF 檔加入所需的 Protocol。
```
[Protocols]
  ...
  gEfiHash2ServiceBindingProtocolGuid
  gEfiHash2ProtocolGuid
```

接著看 `EFI_HASH2_PROTOCOL` 本身。
```
EFI_HASH2_PROTOCOL

Summary:
This protocol describes hashing functions for which the algorithm-required message padding and finalization are performed by the supporting driver. In previous versions of the specification, the algorithms supported by EFI_HASH2_PROTOCOL were also available for use with EFI_HASH_PROTOCOL but this usage has been deprecated.

GUID:
#define EFI_HASH2_PROTOCOL_GUID { 0x55b1d734, 0xc5e1, 0x49db, 0x96, 0x47, 0xb1, 0x6a, 0xfb, 0xe, 0x30, 0x5b}

typedef _EFI_HASH2_PROTOCOL {
 EFI_HASH2_GET_HASH_SIZE GetHashSize;
 EFI_HASH2_HASH Hash;
 EFI_HASH2_HASH_INIT HashInit;
 EFI_HASH2_HASH_UPDATE HashUpdate;
 EFI_HASH2_HASH_FINAL HashFinal;
} EFI_HASH2_PROTOCOL;

Parameters:
GetHashSize  Return the result size of a specific type of resulting hash.
Hash         Create a final non-extendable hash for a single message block in a single call.
HashInit     Initializes an extendable multi-part hash calculation
HashUpdate   Continues a hash in progress by supplying the first or next sequential portion of the message text
HashFinal    Finalizes a hash in progress by padding as required by algorithm and returning the hash output.
```

EDK II 將這個 Protocol 定義在標頭檔 [MdePkg/Include/Protocol/Hash2.h](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Protocol/Hash2.h)。

這個簡單的範例會使用 `EFI_HASH2_HASH Hash` 函式。

想了解 `HashInit`、`HashUpdate` 和 `HashFinal` 的運作方式，可以看一個簡單的例子。以下三種寫法會得到完全相同的雜湊值。
```
Hash("ABCDEF") | HashInit()           | HashInit ()
               | HashUpdate("ABCDEF") | HashUpdate ("ABC")
               | HashFinal()          | HashUpdate ("DE")
               |                      | HashUpdate ("F")
               |                      | HashFinal ()
```
對照這三種寫法，應該就能看出各函式的用途。

現在看看本課要使用的 `EFI_HASH2_HASH Hash` 函式規格。
```
EFI_HASH2_PROTOCOL.Hash()

Summary:
Creates a hash for a single message text. The hash is not extendable. The output is final with any algorithm-required
padding added by the function.

Prototype:

EFI_STATUS
EFIAPI
Hash(
  IN CONST EFI_HASH2_PROTOCOL *This,
  IN CONST EFI_GUID *HashAlgorithm,
  IN CONST UINT8 *Message,
  IN UINTN MessageSize,
  IN OUT EFI_HASH2_OUTPUT *Hash
);

Parameters:
This           Points to this instance of EFI_HASH2_PROTOCOL
HashAlgorithm  Points to the EFI_GUID which identifies the algorithm to use
Message        Points to the start of the message
MessageSize    The size of Message, in bytes
Hash           On input, points to a caller-allocated buffer of the size returned by GetHashSize() for the specified HashAlgorithm
               On output, the buffer holds the resulting hash computed from the message

Description:
This function creates the hash of specified single block message text based on the specified algorithm HashAlgorithm and copies the result to the caller-provided buffer Hash. The resulting hash cannot be extended. All padding required by HashAlgorithm is added by the implementation.
```

以下列出可用的雜湊演算法及其對應的 GUID。
```
SHA-1:  EFI_HASH_ALGORITHM_SHA1_GUID
SHA224: EFI_HASH_ALGORITHM_SHA224_GUID
SHA256: EFI_HASH_ALGORITHM_SHA256_GUID
SHA384: EFI_HASH_ALGORITHM_SHA384_GUID
SHA512: EFI_HASH_ALGORITHM_SHA512_GUID
MD5:    EFI_HASH_ALGORTIHM_MD5_GUID
```

本例選用上述演算法中的 `EFI_HASH_ALGORITHM_SHA512_GUID` 計算雜湊值。

`EFI_HASH2_PROTOCOL.Hash()` 透過 `EFI_HASH2_OUTPUT *Hash` 引數傳回結果。`EFI_HASH2_OUTPUT` 是一個 `union`，定義如下。
```cpp
typedef UINT8 EFI_MD5_HASH2[16];
typedef UINT8 EFI_SHA1_HASH2[20];
typedef UINT8 EFI_SHA224_HASH2[28];
typedef UINT8 EFI_SHA256_HASH2[32];
typedef UINT8 EFI_SHA384_HASH2[48];
typedef UINT8 EFI_SHA512_HASH2[64];

typedef union {
  EFI_MD5_HASH2       Md5Hash;
  EFI_SHA1_HASH2      Sha1Hash;
  EFI_SHA224_HASH2    Sha224Hash;
  EFI_SHA256_HASH2    Sha256Hash;
  EFI_SHA384_HASH2    Sha384Hash;
  EFI_SHA512_HASH2    Sha512Hash;
} EFI_HASH2_OUTPUT;
```

表單儲存區需要一個大小合適的欄位來保存密碼雜湊值。因為編譯時就要知道儲存區大小，而且演算法已固定，所以我們直接定義常數，不必呼叫 Protocol 的 `EFI_HASH2_GET_HASH_SIZE GetHashSize`。從上面的說明可知，SHA-512 雜湊值的長度為 64 個位元組。
```
#define HASHED_PASSWORD_SIZE   64

#pragma pack(1)
typedef struct {
  UINT8 Password[HASHED_PASSWORD_SIZE];
} VARIABLE_STRUCTURE;
#pragma pack()
```

可以看到，`Password` 欄位也從 `CHAR16` 字串改成了 `UINT8 []`。

現在可以建立 `ComputeStringHash` 函式，計算 `EFI_STRING` 的雜湊值。
```cpp
EFI_STATUS ComputeStringHash(EFI_STRING Password, UINT8* HashedPassword)
{
  EFI_GUID HashGuid = EFI_HASH_ALGORITHM_SHA512_GUID;
  EFI_HASH2_OUTPUT Hash;
  EFI_STATUS Status = hash2Protocol->Hash(hash2Protocol,
                                          &HashGuid,
                                          (UINT8*)Password,
                                          StrLen(Password)*sizeof(CHAR16),
                                          &Hash);
  if (EFI_ERROR(Status)) {
    return Status;
  }
  CopyMem(HashedPassword, Hash.Sha512Hash, HASHED_PASSWORD_SIZE);
  return EFI_SUCCESS;
}
```

利用這個函式更新 `HandlePasswordInput`，改為儲存雜湊值，避免保存明文密碼。
```cpp
EFI_STATUS HandlePasswordInput(EFI_STRING Password)
{
  EFI_STATUS Status;

  if (Password[0] == 0) {
    // Form Browser checks if password exists
    if (FormStorage.Password[0] != 0) {
      return EFI_ALREADY_STARTED;
    } else {
      return EFI_SUCCESS;
    }
  } else {
    // Form Browser sends password value
    // It can be old password to check or initial/updated password to set

    if (FormStorage.Password[0] == 0) {
      // Set initial password
      ComputeStringHash(Password, FormStorage.Password);
      if (EFI_ERROR(Status)) {
        return Status;
      }
      return EFI_SUCCESS;
    }

    if (!OldPasswordVerified) {
      // Check old password
      UINT8 TempHash[HASHED_PASSWORD_SIZE];
      ComputeStringHash(Password, TempHash);
      if (CompareMem(TempHash, FormStorage.Password, HASHED_PASSWORD_SIZE))
        return EFI_NOT_READY;

      OldPasswordVerified = TRUE;
      return EFI_SUCCESS;
    }

    // Update password
    Status = ComputeStringHash(Password, FormStorage.Password);
    if (EFI_ERROR(Status)) {
      return Status;
    }
    OldPasswordVerified = FALSE;
    return EFI_SUCCESS;
  }
}
```

現在可以建置並測試 Driver。

可惜，載入 Driver 時會失敗。
```
FS0:\> load PasswordFormWithHash.efi
Error! Can't locate gEfiHash2ServiceBindingProtocolGuid: Not Found
Image 'FS0:\PasswordFormWithHash.efi' error in StartImage: Not Found
```

本例使用的預設 OVMF 映像檔沒有 `EFI_HASH2_SERVICE_BINDING_PROTOCOL`。接著來解決這個問題。

`EFI_HASH2_SERVICE_BINDING_PROTOCOL` 由 [Hash2DxeCrypto](https://github.com/tianocore/edk2/tree/master/SecurityPkg/Hash2DxeCrypto) 提供。

由於它的 Module Type 是 `UEFI_DRIVER`，可以直接建置。
```
build --platform=SecurityPkg/SecurityPkg.dsc --module=SecurityPkg/Hash2DxeCrypto/Hash2DxeCrypto.inf --arch=X64 --buildtarget=RELEASE --tagname=GCC5
cp Build/SecurityPkg/RELEASE_GCC5/X64/SecurityPkg/Hash2DxeCrypto/Hash2DxeCrypto/OUTPUT/Hash2DxeCrypto.efi ~/disk
```

接著在 Shell 載入。
```
FS0:\> load Hash2DxeCrypto.efi
Image 'FS0:\Hash2DxeCrypto.efi' loaded at 640D000 - Success
```

現在就能順利載入 `PasswordFormWithHash` 這個 Driver。
```
FS0:\> load PasswordFormWithHash.efi
Image 'FS0:\PasswordFormWithHash.efi' loaded at 63D8000 - Success
```

可以測試表單的密碼元素，確認操作方式和之前相同。

使用者看不出差異，但重做本課開頭的測試，會得到以下結果。
```
GUID=3cd7f2e79a69064692b6a35e4927c4d4 (E7F2D73C-699A-4606-92B6-A35E4927C4D4)
NAME=0046006f0072006d0044006100740061 (FormData)
PATH=010414009fcf89b211f9fd419bad2c92576886647fff0400 (VenHw(B289CF9F-F911-41FD-9BAD-2C9257688664))
OFFSET=0  WIDTH=0000000000000041  VALUE=01a71c52e40993cb53ae8fc16c3ad3c0596cc03b67a225bef0effa0f43e9f362921ce17b26f9cf7ad6ed487fa955438206d0f211bffea4e9d216eb2b0d2133882f
2F 88 33 21 0D 2B EB 16 D2 E9 A4 FE BF 11 F2 D0  | /.3!.+..........
06 82 43 55 A9 7F 48 ED D6 7A CF F9 26 7B E1 1C  | ..CU..H..z..&{..
92 62 F3 E9 43 0F FA EF F0 BE 25 A2 67 3B C0 6C  | .b..C.....%.g;.l
59 C0 D3 3A 6C C1 8F AE 53 CB 93 09 E4 52 1C A7  | Y..:l...S....R..
01                                               | .

GUID=3cd7f2e79a69064692b6a35e4927c4d4 (E7F2D73C-699A-4606-92B6-A35E4927C4D4)
NAME=0046006f0072006d0044006100740061 (FormData)
PATH=010414009fcf89b211f9fd419bad2c92576886647fff0400 (VenHw(B289CF9F-F911-41FD-9BAD-2C9257688664))
ALTCFG=0000
OFFSET=0040  WIDTH=0001  VALUE=01
01                                               | .

GUID=3cd7f2e79a69064692b6a35e4927c4d4 (E7F2D73C-699A-4606-92B6-A35E4927C4D4)
NAME=0046006f0072006d0044006100740061 (FormData)
PATH=010414009fcf89b211f9fd419bad2c92576886647fff0400 (VenHw(B289CF9F-F911-41FD-9BAD-2C9257688664))
ALTCFG=0001
OFFSET=0040  WIDTH=0001  VALUE=01
01                                               | .
```

可以看到，現在表單儲存區中只有密碼的雜湊值。即使儲存區外洩，也無法直接從中讀出原始密碼。

> 譯註：本例示範 Hash2 API。單次 SHA-512 仍有離線猜測密碼的風險，不適合作為正式產品的密碼儲存方案。


# 將 `Hash2DxeCrypto` 編入 OVMF

如前所示，本例的 OVMF 預設不提供 `EFI_HASH2_SERVICE_BINDING_PROTOCOL`，必須手動載入 `Hash2DxeCrypto.efi` 這個 Driver。

另一種做法是把 `Hash2DxeCrypto` 納入 OVMF 建置，讓它每次開機時都在 DXE 階段執行。

先將它加入 DSC（`OvmfPkg/OvmfPkgX64.dsc`）。
```
[Components]

<...>

SecurityPkg/Hash2DxeCrypto/Hash2DxeCrypto.inf
```

也要加入 FDF（`OvmfPkg/OvmfPkgX64.fdf`）。
```
[FV.DXEFV]

<...>

INF SecurityPkg/Hash2DxeCrypto/Hash2DxeCrypto.inf
```

修改完成後重新編譯 OVMF 映像檔。
```
build --platform=OvmfPkg/OvmfPkgX64.dsc --arch=X64 --buildtarget=RELEASE --tagname=GCC5
```

現在 Shell 一啟動，應該就能直接載入 `PasswordFormWithHash`。

# `EFI_HASH2_PROTOCOL` 的替代方案

除了 `EFI_HASH2_PROTOCOL`，也可以直接使用 `BaseCryptLib` 中的雜湊函式，詳見 [https://github.com/tianocore/edk2/blob/master/CryptoPkg/Include/Library/BaseCryptLib.h](https://github.com/tianocore/edk2/blob/master/CryptoPkg/Include/Library/BaseCryptLib.h)。

例如，以下是 `Sha512HashAll` 函式的說明。
```cpp
/**
  Computes the SHA-512 message digest of a input data buffer.

  This function performs the SHA-512 message digest of a given data buffer, and places
  the digest value into the specified memory.

  If this interface is not supported, then return FALSE.

  @param[in]   Data        Pointer to the buffer containing the data to be hashed.
  @param[in]   DataSize    Size of Data buffer in bytes.
  @param[out]  HashValue   Pointer to a buffer that receives the SHA-512 digest
                           value (64 bytes).

  @retval TRUE   SHA-512 digest computation succeeded.
  @retval FALSE  SHA-512 digest computation failed.
  @retval FALSE  This interface is not supported.

**/
BOOLEAN
EFIAPI
Sha512HashAll (
  IN   CONST VOID  *Data,
  IN   UINTN       DataSize,
  OUT  UINT8       *HashValue
  );
```

計算時直接這樣呼叫即可。
```
#include <Library/BaseCryptLib.h>

...

UINT8 Hash[SHA512_DIGEST_SIZE];
BOOLEAN Status = Sha512HashAll(Password, StrLen(Password) * sizeof(CHAR16), Hash);
if (!Status) {
  return EFI_DEVICE_ERROR;
}
return EFI_SUCCESS;
```

缺點是會增加 Driver 映像檔的大小。透過 Protocol 呼叫函式時，Driver 只需取得函式指標，不必包含函式本身的實作。

採用 Library 時，建置過程會將所需的實作連結到 Driver 中。映像檔雖然變大，但 Driver 本身就具備所需功能。

原文撰寫時，EDK II 正逐步將程式碼改為使用 `EFI_HASH2_PROTOCOL`。當時大部分程式碼仍採用 Library，原作者建議逐步改用 Protocol。
