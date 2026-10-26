## Binaries

### Windows installers from the OpenSSL Corporation

The OpenSSL Corporation provides signed Windows installers for the
**x64**, **x86** and **arm64** architectures. They are published on the
[openssl/installer releases page](https://github.com/openssl/installer/releases).

* Each release comes as an EXE and an MSI package.
* The installers, `openssl.exe` and all installed DLLs are digitally
  signed. Windows shows the publisher as *OpenSSL Software Services
  Czech, s.r.o.*
* x64 and x86 come in two flavours. `VS` bundles the Visual C++
  redistributable. `hybridCRT` has no runtime dependency. arm64 is
  `hybridCRT` only.
* The installers can optionally install the FIPS provider. The `VS`
  flavours offer the FIPS-validated version.
* x64 and x86 run on Windows 7 / Server 2008 R2 and later. arm64 runs on
  Windows 10, Windows 11 and Windows Server.

See the [installer README](https://github.com/openssl/installer/blob/main/windows-installer/README.md)
for the installation options and the command-line arguments.

### Third-party distributions

Some people have offered to provide OpenSSL binary distributions for
selected operating systems. The condition to get a link here is that the
link is stable and can provide continued support for OpenSSL for a
while.

Note: many Linux distributions come with pre-compiled OpenSSL packages.
Those are already well-known among the users of said distributions, and
will therefore not be mentioned here. If you are such a user, we ask you
to get in touch with your distributor first. This service is primarily
for operating systems where there are no pre-compiled OpenSSL packages.

**Important Disclaimer**: *The listing of these third party products
does not imply any endorsement by the OpenSSL project, and these
organizations are not affiliated in any way with OpenSSL other than by
the reference to their independent web sites here.* **In particular any
donations or payments to any of these organizations will not be known
to, seen by, or in any way benefit the OpenSSL project.**

**To make a donation to the project directly go to our [GitHub sponsors
page](https://github.com/sponsors/openssl). Alternatively consider
[other ways to support the OpenSSL Foundation](https://openssl.foundation/donate/ways-to-give).**

Use these OpenSSL derived products at your own risk; these products have
not been evaluated or tested by the OpenSSL project.

### Third Party OpenSSL Related Binary Distributions
| Product | Description | URL |
| ------- | ----------- | --- |
| OpenSSL for Web (using WebAssembly) | OpenSSL 3.0 ported to WebAssembly (in October 2021). Uses Emscripten and xterm.js to emulate a terminal in your browser. WASI binaries are supported too. The Wasm execution happens using WebWorkers if the browser supports them. Originally developed for the cryptology playground "CrypTool-Online". Code is open-source on GitHub. | [OpenSSL-React app](https://github.com/cryptool-org/openssl-webterm)<br />[Basic Wasm terminal](https://github.com/cryptool-org/wasm-webterm)<br /> [Running sample](https://www.cryptool.org/en/cto/openssl)| 
|OpenSSL for Windows | Works with MSVC++, Builder 3/4/5, and MinGW. Comes in form of self-install executables. | https://slproweb.com/products/Win32OpenSSL.html |
| OpenSSL for Solaris | Versions for Solaris 2.5 - 11 SPARC and X86 | http://www.unixpackages.com/ |
| OpenSSL for Windows, Linux, OSX, Android | Pre-compiled packages at conan.io package manager:<br /><em>Windows</em> x86/x86_64 (Visual Studio 10, 12, 14, 15)<br /><em>Linux</em> x86/x86_64 (gcc 4.e6, 4.8, 4.9, 5, 6, 7)<br /><em>OSx</em> (Apple clang).<br />Cross-building ready recipe: Linux ARM, Android. | https://www.conan.io | 
| OpenSSL for Windows | Pre-compiled Win32/64 1.0.2, 1.1.0, 1.1.1 and 3.0 libraries without external dependencies, primarily built for François Piette's Internet Component Suite (ICS) for Embarcadero (Borland) Delphi and C++ development tools, but may be used for any Windows applications. The OpenSSL DLLs and EXE files are digitally code signed 'Open Source Developer, François PIETTE', so applications can self verify them for corruption. |http://wiki.overbyte.eu/wiki/index.php/ICS_Download |
| OpenSSL for Windows | OpenSSL 4.0 FIPS, 3.5 LTS and 3.0 LTS pre-compiled for Microsoft Windows with no external dependencies. The binary distributions can be used standalone or integrated into any Windows application. Installers, EXEs and DLLs are digitally signed with an Extended Validation (EV) code signing certificate. | https://www.firedaemon.com/get-openssl |
| OpenSSL for NonStop | Pre-compiled NonStop ia64/x86 executables and libraries for the HPE NonStop Operating Systems. Threaded versions are included. The SPT version depends on FLOSS, otherwise there are no other dependencies. 32-bit versions are available. The builds are done by the ITUGLIB Technical Committee as part of Connect. | https://ituglib.connect-community.org/apps/Ituglib/SrchOpenSrcLib.xhtml |


## Engines and Providers

**Note**: Engine support will be removed in OpenSSL 4.0. Please use OpenSSL providers instead.

Some third parties provide OpenSSL compatible engines or providers. As for the
binaries above the following disclaimer applies:

**Important Disclaimer**: *The listing of these third party products
does not imply any endorsement by the OpenSSL project, and these
organizations are not affiliated in any way with OpenSSL other than by
the reference to their independent web sites here. In particular any
donations or payments to any of these organizations will not be known
to, seen by, or in any way benefit the OpenSSL project.*

### Third Party OpenSSL compatible engines
| Product                                        | Description                                                                                                                                                                                                                                                                                                                                                                                                                            | URL                                                     |
|------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|
| Intel® QuickAssist Technology engine           | [Intel® QuickAssist Technology](http://www.intel.com/content/www/us/en/embedded/technology/quickassist/overview.html) provides acceleration for a number of cryptographic algorithms. QAT_engine adds support for Intel® QuickAssist Technology to OpenSSL-1.1.0 via the ENGINE framework. The definitive list of algorithms exposed into OpenSSL (a subset of those supported in the device) is defined on the associated github page. | <https://github.com/01org/QAT_Engine>                   |
| ATECCX08 engine                                | [Support for the Atmel ATECC508A](http://www.atmel.com/devices/ATECC508A.aspx) hardware to provide secure key storage, ECC cryptographic calculations for the ECC NIST P-256 curve, and FIPS certified hardware Random Number Generator.                                                                                                                                                                                                | <https://github.com/AtmelCSO/cryptoauth-openssl-engine> |
| GOST engine                                    | A reference implementation of the Russian GOST crypto algorithms for OpenSSL. The presence of this engine also enables the built-in OpenSSL support for GOST TLS ciphersuites. (Note: this engine is for OpenSSL version 1.1.0 and above. Previous versions of OpenSSL used a built-in GOST engine)                                                                                                                                    | <https://github.com/gost-engine/engine>                 |
| ISARA Radiate Solution Suite OpenSSL Connector | Commercially available engine and source code patch for OpenSSL 1.0.2 branch. The ISARA Radiate OpenSSL Connector lets you implement OpenSSL using quantum safe algorithms. [ISARA Radiate](https://www.isara.com/isara-radiate/) gives you the cryptographic building blocks to create applications that will resist attacks by quantum computers.                                                                                     | <https://www.isara.com/openssl/1/>                      |
| BEE2EVP engine                                 | Implements the Belarusian national cryptography: symmetric and public-key encryption, MAC, AEAD, hashing, digital signature. Encapsulates the Bee2 core cryptographic library into OpenSSL using the EVP interface.                                                                                                                                                                                                                    | <https://github.com/bcrypto/bee2evp>                    |
| wolfSSL wolfEngine                             | wolfSSL has an OpenSSL engine, wolfEngine. wolfEngine is structured as a separate standalone library which links against wolfSSL (libwolfssl) and OpenSSL. wolfEngine implements and exposes an OpenSSL engine implementation which wraps the wolfCrypt native API internally. Algorithm support matches that as listed on the wolfCrypt FIPS 140-2 certificate \#3389.                                                                | <https://github.com/wolfSSL/wolfEngine>                 |
| wolfSSL wolfProvider                           | Similar to the wolfEngine above, the wolfSSL team has also created the wolfProvider. The wolfProvider is structured as a separate standalone library which links against wolfSSL (libwolfssl) and OpenSSL 3.0.0 using the new provider API. Algorithm support matches that as listed on the wolfCrypt FIPS 140-2 certificate \#3389.                                                                                                   | <https://github.com/wolfSSL/wolfProvider>               |
|CryptoComply FIPS 140-3 Provider                | SafeLogic produces FIPS validated cryptographic modules that plug in to OpenSSL's 3.x provider framework. You can find SafeLogic's latest certificate [here](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5040)    | <https://www.safelogic.com>
| CryptoComply Entropy Provider                  | SafeLogic also produces a SP 800-90B validated entropy provider. View the certificate and read the Public Use Document [here](https://csrc.nist.gov/projects/cryptographic-module-validation-program/entropy-validations/certificate/241)  | <https://www.safelogic.com>
