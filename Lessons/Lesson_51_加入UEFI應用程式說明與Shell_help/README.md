# Lesson 51｜替 UEFI 應用程式加入說明，了解 Shell 的 `-?`、`help` 如何運作，以及 `EFI_SHELL_GET_HELP_TEXT` 函式與 `EFI_SHELL_PROTOCOL` 的關係

[回到課程目錄](../../README.md#課程目錄)

在 UEFI Shell 中執行指令時，加上 `-?` 參數就能查看指令的使用說明。以下是操作範例。
```
Shell> reset -?
Resets the system.

RESET [-w [string]]
RESET [-s [string]]
RESET [-c [string]]

  -s     - Performs a shutdown.
  -w     - Performs a warm boot.
  -c     - Performs a cold boot.
  string - Describes a reason for the reset.

NOTES:
  1. This command resets the system.
  2. The default is to perform a cold reset unless the -w parameter is
     specified.
  3. If a reset string is specified, it is passed into the Reset()
     function, and the system records the reason for the system reset.
```

這一課來看看如何為自己的應用程式加入這種 help／man 功能。

Shell 裡負責尋找及剖析 man 說明頁的 Module 是 `ShellManParser`。
- https://github.com/tianocore/edk2/blob/master/ShellPkg/Application/Shell/ShellManParser.h
- https://github.com/tianocore/edk2/blob/master/ShellPkg/Application/Shell/ShellManParser.c

仔細看這個 Module 裡的 `ProcessManFile` 函式，會發現它會嘗試執行以下操作。
- 使用 `gEfiHiiPackageListProtocolGuid` 開啟映像檔上的 Protocol。
- 找到後，呼叫 `gHiiDatabase->NewPackageList` 註冊取得的 Package List。
- 透過 `HiiGetString` 逐一讀取所有可能的 String ID。
- 如果 `ManFileFindTitleSection` 對某個字串回傳 true，就執行 `ManFileFindSections`。

`ManFileFindTitleSection` 的主要工作是找出符合特定 man 格式的字串。

格式細節請參閱 [UEFI Shell 規格書](https://uefi.org/sites/default/files/resources/UEFI_Shell_Spec_2_0.pdf)。

![說明頁語法（一）](Man1.png?raw=true "說明頁第一頁")
![說明頁語法（二）](Man2.png?raw=true "說明頁第二頁")

# 建立含精簡說明頁的應用程式

來建立一支附有使用說明的應用程式。

先執行 Shell 指令稿，套用範本建立應用程式。
```
./createNewApp.sh HIIStringsMan
```

將新建的應用程式加入 UefiLessonsPkg/UefiLessonsPkg.dsc。
```
[Components]
  UefiLessonsPkg/HIIStringsMan/HIIStringsMan.inf
```

還記得 `ShellManParser` 會在 `gEfiHiiPackageListProtocolGuid` 對應的 Protocol 資料中尋找說明字串嗎？因此要將說明字串直接放進映像檔的資源區段。請在 UefiLessonsPkg/HIIStringsMan/HIIStringsMan.inf 加入以下設定。
```
[Defines]
  ...
  UEFI_HII_RESOURCE_SECTION      = TRUE

[Sources]
  ...
  Strings.uni
```

字串檔 UefiLessonsPkg/HIIStringsMan/Strings.uni 至少需要以下內容。
```
#langdef en-US "English"

#string STR_HELP        #language en-US ""
".TH HIIStringsMan 0 "Simple application with a manual inside."\r\n"
".SH NAME\r\n"
"HIIStringsMan application.\r\n"
```

現在建置並執行應用程式，仍然看不到使用說明。
```
FS0:\> HIIStringsMan.efi -?
No help could be found for command 'HIIStringsMan.efi'.
FS0:\>
```

這是因為程式沒有參照這些 String Token，建置時就把它們當成未使用的項目移除了。查看 `Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/HIIStringsMan/HIIStringsMan/DEBUG/HIIStringsManStrDefs.h` 即可確認。
```
//
//Unicode String ID
//
// #define $LANGUAGE_NAME                                       0x0000 // not referenced
// #define $PRINTABLE_LANGUAGE_NAME                             0x0001 // not referenced
// #define STR_HELLO_WORLD_HELP_INFORMATION                     0x0002 // not referenced
```

要解決這個問題，請在 `UefiLessonsPkg/HIIStringsMan/HIIStringsMan.c` 加入這一行。
```
GLOBAL_REMOVE_IF_UNREFERENCED EFI_STRING_ID mStringHelpTokenId = STRING_TOKEN(STR_HELP);
```

重新建置後，查看 `Build/UefiLessonsPkg/RELEASE_GCC5/X64/UefiLessonsPkg/HIIStringsMan/HIIStringsMan/DEBUG/HIIStringsManStrDefs.h`，就能確認這次字串保留下來了。
```
//
//Unicode String ID
//
// #define $LANGUAGE_NAME                                       0x0000 // not referenced
// #define $PRINTABLE_LANGUAGE_NAME                             0x0001 // not referenced
#define STR_HELP                                             0x0002
```

執行應用程式會得到以下結果。
```
FS0:\> HIIStringsMan.efi -?
HIIStringsMan application.
```

# 擴充說明頁

試著把所有可用的區段都加進說明頁。
```
#langdef en-US "English"

#string STR_HELP        #language en-US ""
".TH HIIStringsMan 0 "Simple application with a manual inside."\r\n"
".SH NAME\r\n"
"HIIStringsMan application.\r\n"
".SH SYNOPSIS\r\n"
"This is the synopsis section.\r\n"
".SH DESCRIPTION\r\n"
"This is the description section.\r\n"
".SH OPTIONS\r\n"
"This is the options section.\r\n"
".SH RETURN VALUES\r\n"
"This is the return values section.\r\n"
".SH ENVIRONMENT VARIABLES\r\n"
"This is the section for used environment variables\r\n"
".SH FILES\r\n"
"This is the section for files associated with the subject.\r\n"
".SH EXAMPLES\r\n"
"This is the section for examples and suggestions.\r\n"
".SH ERRORS\r\n"
"This is the section for errors reported by the command.\r\n"
".SH STANDARDS\r\n"
"This is the section for conformance to applicable standards.\r\n"
".SH BUGS\r\n"
"This is the section for errors and caveats.\r\n"
".SH CATEGORY\r\n"
"This is the section for categories.\r\n"
".SH CUSTOMSECTION\r\n"
"This is an example of a custom section.\r\n"
```

現在建置並執行應用程式，會看到以下結果。
```
FS0:\> HIIStringsMan.efi -?
HIIStringsMan application.
This is the synopsis section.
This is the description section.
This is the options section.
This is the section for examples and suggestions.
```

有些區段沒有印出來。來找找原因。

先看看在指令後面加上 `-?` 時會發生什麼事。從 Shell 原始碼可以看出，如果其中一個參數是 `-?`，Shell 就會將指令及其餘參數轉交給 `help` 指令處理。詳見 [Shell.c](https://github.com/tianocore/edk2/blob/master/ShellPkg/Application/Shell/Shell.c)。
```
/**
  Reprocess the command line to direct all -? to the help command.
  if found, will add "help" as argv[0], and move the rest later.
  @param[in,out] CmdLine        pointer to the command line to update
**/
EFI_STATUS
DoHelpUpdate(
  IN OUT CHAR16 **CmdLine
  )
{
  ...
      if (StrStr(CurrentParameter, L"-?") == CurrentParameter) {
        CurrentParameter[0] = L' ';
        CurrentParameter[1] = L' ';
        NewCmdLineSize = StrSize(L"help ") + StrSize(*CmdLine);
        NewCommandLine = AllocateZeroPool(NewCmdLineSize);
        if (NewCommandLine == NULL) {
          Status = EFI_OUT_OF_RESOURCES;
          break;
        }

        //
        // We know the space is sufficient since we just calculated it.
        //
        StrnCpyS(NewCommandLine, NewCmdLineSize/sizeof(CHAR16), L"help ", 5);
        StrnCatS(NewCommandLine, NewCmdLineSize/sizeof(CHAR16), *CmdLine, StrLen(*CmdLine));
        SHELL_FREE_NON_NULL(*CmdLine);
        *CmdLine = NewCommandLine;
        break;
      }
  ...
}
```

直接用 `help` 指令查詢這支程式，也能驗證結果相同。
```
FS0:\> help HIIStringsMan.efi
HIIStringsMan application.
This is the synopsis section.
This is the description section.
This is the options section.
This is the section for examples and suggestions.
```

接著來看 `help` 指令的原始碼 [Help.c](https://github.com/tianocore/edk2/blob/master/ShellPkg/Library/UefiShellLevel3CommandsLib/Help.c)。
```
SHELL_STATUS
EFIAPI
ShellCommandRunHelp (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
  ...
        //
        // Get the section name for the given command name
        //
        if (ShellCommandLineGetFlag(Package, L"-section")) {
          StrnCatGrow(&SectionToGetHelpOn, NULL, ShellCommandLineGetValue(Package, L"-section"), 0);
        } else if (ShellCommandLineGetFlag(Package, L"-usage")) {
          StrnCatGrow(&SectionToGetHelpOn, NULL, L"NAME,SYNOPSIS", 0);
        } else if (ShellCommandLineGetFlag(Package, L"-verbose") || ShellCommandLineGetFlag(Package, L"-v")) {
        } else {
          //
          // The output of help <command> will display NAME, SYNOPSIS, OPTIONS, DESCRIPTION, and EXAMPLES sections.
          //
          StrnCatGrow (&SectionToGetHelpOn, NULL, L"NAME,SYNOPSIS,OPTIONS,DESCRIPTION,EXAMPLES", 0);
        }
  ...
}
```

從這裡可以看出 `help` 如何解析傳入的參數。
- 預設印出 NAME、SYNOPSIS、OPTIONS、DESCRIPTION 和 EXAMPLES 區段。
- 加上 `-section <SECTION NAME>` 參數，可以指定要印出的區段。
- 加上 `-verbose` 或 `-v` 參數，可以印出所有區段。

可以在 Shell 中實際驗證。
```
FS0:\> help HIIStringsMan.efi -v
HIIStringsMan application.
This is the synopsis section.
This is the description section.
This is the options section.
This is the return values section.
This is the section for used environment variables
This is the section for files associated with the subject.
This is the section for examples and suggestions.
This is the section for errors reported by the command.
This is the section for conformance to applicable standards.
This is the section for errors and caveats.
This is the section for categories.
This is an example of a custom section.
FS0:\> help HIIStringsMan.efi -section BUGS
This is the section for errors and caveats.
```
使用 `-?` 也有相同效果。
```
FS0:\> HIIStringsMan.efi -? -section "RETURN VALUES"
This is the return values section.
FS0:\> HIIStringsMan.efi -? -verbose
HIIStringsMan application.
This is the synopsis section.
This is the description section.
This is the options section.
This is the return values section.
This is the section for used environment variables
This is the section for files associated with the subject.
This is the section for examples and suggestions.
This is the section for errors reported by the command.
This is the section for conformance to applicable standards.
This is the section for errors and caveats.
This is the section for categories.
This is an example of a custom section.
```

# Shell 如何呼叫 ShellManParser

本課一開始就假設 `ShellManParser` 會剖析應用程式中的字串。現在來追蹤 `help` 如何呼叫到這個 Module。


最後，`ShellCommandRunHelp` 會呼叫 `ShellPrintHelp` 函式，詳見 [Help.c](https://github.com/tianocore/edk2/blob/master/ShellPkg/Library/UefiShellLevel3CommandsLib/Help.c)。
```
SHELL_STATUS
EFIAPI
ShellCommandRunHelp (
  IN EFI_HANDLE        ImageHandle,
  IN EFI_SYSTEM_TABLE  *SystemTable
  )
  ...
  Status = ShellPrintHelp(CommandToGetHelpOn, SectionToGetHelpOn, FALSE);
  ...
}
```

這個函式定義在 [UefiShellLib.c](https://github.com/tianocore/edk2/blob/master/ShellPkg/Library/UefiShellLib/UefiShellLib.c)。它主要會呼叫 `GetHelpText` 函式，這是 `EFI_SHELL_PROTOCOL` 提供的服務。
```
EFI_STATUS
EFIAPI
ShellPrintHelp (
  IN CONST CHAR16     *CommandToGetHelpOn,
  IN CONST CHAR16     *SectionToGetHelpOn,
  IN BOOLEAN          PrintCommandText
  )
{
  ...
  Status = gEfiShellProtocol->GetHelpText (CommandToGetHelpOn, SectionToGetHelpOn, &OutText);
  ...
}
```


以下是 UEFI Shell 規格書對這個函式的說明。
```
EFI_SHELL_PROTOCOL.GetHelpText()

Summary:
Return help information about a specific command.

Prototype:
typedef
EFI_STATUS
(EFIAPI *EFI_SHELL_GET_HELP_TEXT) (
 IN CONST CHAR16 *Command,
 IN CONST CHAR16 *Sections,
 OUT CHAR16 **HelpText
 );

Parameters:
Command		Points to the null-terminated UEFI Shell command name.
Sections	Points to the null-terminated comma-delimited section names to return. If NULL, then all sections will be returned.
HelpText	On return, points to a callee-allocated buffer containing all specified help text. 
```

edk2 中的 `EFI_SHELL_PROTOCOL` 結構定義可在 [Shell.h](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Protocol/Shell.h) 找到。
```
typedef struct _EFI_SHELL_PROTOCOL {
  ...
  EFI_SHELL_GET_HELP_TEXT                   GetHelpText;
  ...
} EFI_SHELL_PROTOCOL;
```

這個 Protocol 的初始化程式碼位於 [ShellProtocol.c](https://github.com/tianocore/edk2/blob/master/ShellPkg/Application/Shell/ShellProtocol.c)。
```
EFI_SHELL_PROTOCOL         mShellProtocol = {
  ...
  EfiShellGetHelpText,
  ...
}
```

上述函式也定義在同一個檔案中。查看它的實作，就會看到它呼叫了前面介紹的 `ProcessManFile`。


