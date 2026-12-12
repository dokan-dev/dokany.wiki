# Compiling Dokany

## User Snapshot

Compiling Dokany is only necessary when doing your own changes to the source code. At each commit on `master` and for every pull request, the GitHub Actions [Build and Test](https://github.com/dokan-dev/dokany/actions/workflows/build-and-test.yml) workflow builds a test-signed Dokan installer (`DokanSetup-<version>.exe`) and archive (`dokan-<version>.zip`) that can be downloaded from the run's **Artifacts** section for testing.

The installer is self signed with certificates that you can find in cert folder.
To run correctly the installer, you will need to install the Dokan self signed certificates and configure Windows to accept testsigned drivers. The following script will do these steps automatically:
```
cd dokany
Powershell.exe -executionpolicy remotesigned -File .\cert\dokan-import.ps1
//reboot computer before running dokan installer
```

## Installing dependencies

In order to compile Dokan, the following software needs to be installed.

* Git (to download the code, including submodules)
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) with the following components:
  - **Desktop development with C++** workload
  - Spectre-mitigated libraries (MSVC v145)
  - [Windows SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/)
  - **Windows Driver Kit** (`Component.Microsoft.Windows.DriverKit`) Visual Studio component (required to build the kernel driver `sys`)
  - *Note:* Visual Studio 2022 can still be used to build the user-mode projects (`dokan`, `dokan_control`, `dokan_np`, `dokan_fuse`, `samples`).
* WDK NuGet packages (for the kernel driver `sys`, declared in `sys\packages.config`):
  - Restored automatically by `.\scripts\build.ps1` when `nuget` is available on `PATH`, or manually via `nuget restore .\sys\packages.config -PackagesDirectory .\packages`.
  - Alternatively, install the matching standalone [WDK](https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk).

And optionally:
* [WiX Toolset v5](https://wixtoolset.org/) (for the installer): `dokan_wix\*.wixproj` use the `WixToolset.Sdk` NuGet package, so no separate WiX installation is required — restoring NuGet packages for `dokan_wix` is sufficient. Version stamping uses PowerShell (`scripts\set_assembly_version.ps1`).
* [Cygwin](https://cygwin.org/) 64-bit (for compiling the 64-bit Cygwin version of dokanfuse)
  - Additional packages: `cmake` `make` `gcc-core` `gcc-g++` `pkg-config`
* [MSYS2](https://www.msys2.org/) (for compiling the MinGW versions of dokanfuse: `UCRT64` for 64-bit, `MINGW32` for 32-bit)
  - Additional packages (run in MSYS2 bash): `pacman -S mingw-w64-ucrt-x86_64-gcc mingw-w64-i686-gcc make`
  - *Note:* `dokan_fuse\build.ps1` automatically uses a native Windows `cmake.exe` (standalone or from Visual Studio) if `mingw-w64-*-cmake` is not installed. If you only need 64-bit MSYS2, install `mingw-w64-ucrt-x86_64-gcc make` and pass `-Msys2Envs UCRT64`.
* [Doxygen](https://www.doxygen.nl/download.html) (for generating documentation from source code)

## Directory Structure

* documentations: Doxygen documentation
* dokan: dokan3.dll userspace library
* dokan_control: userspace program dokanctl.exe, used for unmounting, listing mountpoints etc.
* dokan_fuse: userspace wrapper library dokanfuse3.dll implementing the FUSE API known from POSIX-OSes (Linux, MacOS, BSD...)
* dokan_np: userspace network provider dokannp3.dll, needed for mounting as network share or network drive
* dokan_vsix: Visual Studio template
* dokan_wix: Installer
* samples: Mirror / Memfs example programs
* scripts: useful scripts used for testing, continuous integration, environment setup
* sys: dokan3.sys Windows Kernel driver
* tests: standalone C++20/GoogleTest NTFS conformance test suite (tests/fstest)

## Compiling

### Getting the code
* Clone git repository (with submodules, e.g. `spdlog` for `dokan_memfs`) with `git clone --recursive https://github.com/dokan-dev/dokany.git`

### Build the driver, libraries and tools
* **From PowerShell (recommended):** Navigate to the *dokany* root folder and run `.\scripts\build.ps1`. It automatically restores the WDK NuGet packages (`nuget restore .\sys\packages.config -PackagesDirectory .\packages`), builds `Win32`, `x64`, and `ARM64` (`Release` and `Debug`), and independently builds the Cygwin (`C:\cygwin64` or `$env:CYGWIN_INST_DIR`) and MSYS2 (`C:\msys64` or `$env:MSYS2_INST_DIR`) FUSE libraries when those toolchains are installed.
  - You can scope the build with parameters, e.g. `.\scripts\build.ps1 -BuildPart win -Platforms x64 -Configurations Release` (valid `-BuildPart` values: `win`, `cygwin`, `msys2`).
  - To build only specific FUSE toolchains or MSYS2 environments directly, run `.\dokan_fuse\build.ps1 -Targets cygwin` or `.\dokan_fuse\build.ps1 -Targets msys2 -Msys2Envs UCRT64` (valid `-Msys2Envs` values: `MINGW32`, `UCRT64`, `MINGW64`).
* **From Visual Studio:** First restore the WDK NuGet packages (`nuget restore .\sys\packages.config -PackagesDirectory .\packages`), then open `dokan.sln` in Visual Studio 2026 and build the desired platform/configuration (`x64`, `ARM64`, or `Win32` for user-mode libraries).
* All drivers, libraries and tools will be compiled. You can [install them](Installation#manual-installation).

### Build the installer

* Optional: add the environment variables for signing Release binaries, MSIs, and the WiX v5 bundle (used by `scripts\sign.ps1`, `DokanMSI_{x64,ARM64}.wixproj`, and `dokan_wix\Bootstrapper\Bootstrapper.wixproj`; if left unset, Release/Debug installer builds succeed unsigned):
  * `SIGNTOOL` - `signtool.exe` path (ex: `C:\Program Files (x86)\Windows Kits\10\bin\10.0.28000.0\x64\signtool.exe`)
  * `SHA1_CERTTHUMBPRINT` - optional legacy SHA-1 signing certificate thumbprint (used by `scripts\sign.ps1` and `Bootstrapper.wixproj` for dual-signing; SHA-256 only when unset)
  * `SHA2_CERTTHUMBPRINT` - SHA-256 signing certificate thumbprint (required by `scripts\sign.ps1`, `DokanMSI_{x64,ARM64}.wixproj`, and `Bootstrapper.wixproj`)
  * `EV_CERTTHUMBPRINT` - EV certificate thumbprint (optional; used by `scripts\build_and_release.ps1` to sign `Dokan.cab` for Microsoft Hardware Dev Center submission and by `scripts\sign.ps1` to strip test signatures from `.sys` files)
  * *Note:* For local test signing using the repository's self-signed certificates (after running `.\cert\dokan-import.ps1`), `.\cert\dokan-sign.ps1` sets `SHA2_CERTTHUMBPRINT` to the test certificate thumbprint and runs `.\scripts\sign.ps1`.
* Navigate to the *dokany* root folder and run `.\scripts\build_and_release.ps1` in a PowerShell console (requires `SIGNTOOL`, `SHA2_CERTTHUMBPRINT`, `nuget.exe` on `PATH`, 7-Zip, and both Cygwin and MSYS2 `MINGW32`/`UCRT64` toolchains by default; pass `-AllowMissingFuse` for partial local builds without FUSE, or restore NuGet packages for `dokan_wix\` and build `dokan_wix\Dokan_WiX.sln` for `Release` / `Debug` with platform `Mixed Platforms`). For official EV/WHQL releases (which are always built and signed locally outside GitHub Actions), see [`RELEASING.md`](https://github.com/dokan-dev/dokany/blob/master/RELEASING.md).

The following installers are generated under `dokan_wix\`:

| Version | Name |
| --- | --- |
| Release bundle | `DokanSetup.exe` |
| Debug bundle | `DokanSetupDbg.exe` |
| Release MSIs | `Dokan_x64.msi`, `Dokan_ARM64.msi` |

## Signing
Signing of user mode files is optional and can be done by any code-signing certificate. It is still recommended as few antivirus programs and company security policies will not allow unsigned file deployment.

Signing of kernel mode files (.sys driver files) became mandatory on recent Windows systems and must be done by a kernel code-signing certificate. On development machine, you can enable test-signed drivers by following [this procedure](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/the-testsigning-boot-configuration-option).
Or use the self signed test certificate generated by Visual Studio during the build.
```
certutil.exe -addstore root x64\Debug\Driver\dokan3.cer
certutil.exe -addstore trustedpublisher x64\Debug\Driver\dokan3.cer

Bcdedit.exe -set TESTSIGNING ON
//Reboot computer to enable the changes
```
If you don't want to purchase a kernel code-signing certificate, you can [download](https://github.com/dokan-dev/dokany/releases) and use released signed binaries version of Dokan.

