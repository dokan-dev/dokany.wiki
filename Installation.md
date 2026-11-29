## Choose a version

Recommended version is the [**latest release**](https://github.com/dokan-dev/dokany/releases/latest).

**Starting with version 3.0.0 (upcoming)**, Dokan supports **64-bit Windows 10 (version 1507 or later), Windows 11, and Windows Server 2016 or later** only (`x64` and `ARM64`). `Dokan_x86.msi` and the 32-bit Windows (`x86`) / `ARM32` drivers are no longer provided, while **32-bit applications running on 64-bit Windows (`WOW64`) keep working** (the `Win32` user-mode libraries are included in `Dokan_x64.msi`).

For older Windows versions or 32-bit Windows systems, please use these versions:
 - **2.3.x** (e.g., [2.3.1.1000](https://github.com/dokan-dev/dokany/releases/tag/v2.3.1.1000)) for Windows 7, Windows 8, Windows 8.1, 32-bit Windows (`Dokan_x86.msi`), or ARM32

Be aware that versions >= 0.8.0 are incompatible with previous ones. Concretely, it means that if you attempt to use latest releases with an user file system driver that it is not aware of it, it will fail. For those oldies, please use these versions:
 - [0.7.4](https://github.com/dokan-dev/dokany/releases/tag/v0.7.4) for Windows 10, Windows 8.1, Windows 8 and Windows 7
 - [0.6.0](https://github.com/dokan-dev/dokany/releases/tag/v0.6.0) for Windows Vista and Windows XP

## Updating from Dokany 2.x to 3.0

Dokany 3.0.0 *(upcoming)* bumps the major binary/driver version (`dokan2` -> `dokan3`), raises the minimum OS floor to 64-bit Windows 10+ / Server 2016+, and introduces a unified NT-native userland C API/ABI (see [`CHANGELOG.md`](https://github.com/dokan-dev/dokany/blob/master/CHANGELOG.md) for the full list of breaking changes):
 * **Update callbacks and structs for the v3.0 C API/ABI**: include the standalone public header `dokan/dokan.h` (`fileinfo.h` and `public.h` are no longer part of the public SDK), migrate `DOKAN_OPERATIONS` callbacks to the NT-native v3.0 signatures (`DOKAN_FILE_INFORMATION`, `DOKAN_FIND_DATA`, `DOKAN_STREAM_DATA`, `DOKAN_BASIC_INFORMATION`, `SetFileBasicInformation`, `SetFileDisposition`, `MoveFile` with `RenameFlags`, optional `SetValidDataLength`, and `STATUS_MORE_ENTRIES` chunked directory enumeration), and recompile/relink against `dokan3.lib` (or dynamically load `dokan3.dll` instead of `dokan2.dll`) with `DOKAN_VERSION` / `DOKAN_MINIMUM_COMPATIBLE_VERSION` = `300`.
 * Update any build or script references from `DokanLibrary2*` environment variables (`DokanLibrary2`, `DokanLibrary2_LibraryPath_x64`, `DokanLibrary2_LibraryPath_x86`, `DokanLibrary2_LibraryPath_ARM64`) to `DokanLibrary3*`.
 * Minimum supported OS is now **64-bit Windows 10 (1507+) / Windows 11 / Windows Server 2016+** (`x64` incl. `WOW64` 32-bit user-mode libraries, and `ARM64`).
 * Dokany 2.x and 3.0 use separate driver, service, and library names (`dokan2.*` vs `dokan3.*`) and can be installed **side by side** on the same system.

## Different installer

Starting with version **3.0.0** *(upcoming)*, each release provides the following installers (64-bit Windows 10 1507+ / Server 2016+ only):

Name | Type | x64 (incl. WOW64 x86 libs) | ARM64
--- | --- | --- | ---
`DokanSetup.exe` | Release | X | X
`DokanSetupDbg.exe` | Debug | X | X
`Dokan_x64.msi` | Release | X | -
`Dokan_ARM64.msi` | Release | - | X

*For older releases (2.3.x and earlier)*, `Dokan_x86.msi` is also provided for 32-bit Windows (and earlier releases additionally included `DokanSetup_redist.exe` / `DokanSetupDbg_redist.exe` bundles with Visual C++ redistributables).

The debug version are not fully signed and might need to [configure](https://github.com/dokan-dev/dokany/wiki/How-to-Debug-Dokan#self-sign-build) your Windows to be able to run.

MSI packages are made to be integrated to third part install. See [MSI files and WiX](https://github.com/dokan-dev/dokany/wiki/How-to-package-your-application-with-Dokan#msi-files-and-wix)

## Components of the Library

> **Note:** The file and environment variable names below reflect **Dokany 3.0.0 (upcoming)** (`dokan3.*`, `DokanLibrary3*`). For the current **2.3.x** releases, replace `3` with `2` (`dokan2.*`, `DokanLibrary2*`).

When the installer executes, it will install Dokan file system driver
(dokan3.sys) and several libraries. The detailed list of files installed is as follows:

### System global
 * **SystemFolder\dokan3.dll**
   Dokan user mode library (on `x64` Windows, the 32-bit `dokan3.dll` is also installed in `SysWOW64` so 32-bit applications keep working)
 * **SystemFolder\dokannp3.dll**
   Dokan Network Provider (also installed in `SysWOW64` on `x64` Windows)
 * **SystemFolder\drivers\dokan3.sys**
   Dokan File System Driver

### Program Files x86 / x64
 * **ProgramFilesFolder\Dokan\DokanLibrary\dokanctl.exe**
   Dokan control program
 * **ProgramFilesFolder\Dokan\DokanLibrary\dokan3.lib**
   Dokan import library
 * **ProgramFilesFolder\Dokan\DokanLibrary\dokan.h**
   Dokan library header
 * **ProgramFilesFolder\Dokan\DokanLibrary\dokanfuse3.lib**
   Dokan Fuse static library
 * **ProgramFilesFolder\Dokan\DokanLibrary\README.url**
   Dokan documentation link

The installer also sets the system environment variables `DokanLibrary3` and `DokanLibrary3_LibraryPath_x64` / `DokanLibrary3_LibraryPath_x86` (on `x64`) or `DokanLibrary3_LibraryPath_ARM64` (on `ARM64`).

You can use Add/Remove programs in Control Panel to uninstall Dokan.
It is required to restart your computer after uninstallation.

## Manual installation
After [build](Build), resulting binaries files are located in the *x64*, *ARM64*, and *Win32* (WOW64 user-mode libraries) folders.
 * First, copy the driver file *dokan3.sys* to `%WINDIR%\system32\drivers` that can be found in `x64\Release\Driver\dokan3.sys` for x64 Windows systems (or `ARM64\Release\Driver\dokan3.sys` for ARM64).
 * Then copy Dokan Library *dokan3.dll* and Dokan Network Provider *dokannp3.dll* from `x64\Release` (or `ARM64\Release`) to `%WINDIR%\system32` so it can be called globally by any application (otherwise you will have to put it side-by-side to your application). On x64 Windows, if you run 32-bit applications, also copy `Win32\Release\dokan3.dll` and `Win32\Release\dokannp3.dll` to `%WINDIR%\SysWOW64` (or side-by-side).
 * No Visual C++ Redistributable is needed: the Dokan binaries link the C runtime statically (`/MT`).
 * Move to `x64\Release` (or `ARM64\Release`), then install Dokan driver with `dokanctl.exe /i d` and Dokan network provider with `dokanctl.exe /i n` if you want to mount network drive.
 * Develop your file system and [mount it](https://dokan-dev.github.io/dokany-doc/html/).
