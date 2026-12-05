# Building and verifying swapadd

The root Makefile is a legacy Microsoft NMAKE build using cl and link. There is no Visual Studio solution or checked-in automated test suite.

Arrange a Windows C++ compiler, SDK/import libraries, and sibling [include](https://github.com/LTRData/include) checkout with ntdll.h and winstrct.h/winstrct.hpp. Configure include and library search paths. The shared headers request winstrct.lib and winstrcp.lib; matching implementations are related to [libsrc](https://github.com/LTRData/libsrc). The makefile lists ../lib/minwcrt.lib as a prerequisite, although the link command does not explicitly name it. The source also requests ntdll.lib and shell32.lib. These dependencies and historical libraries are not bundled. See the shared repository BUILD.md guidance; [props](https://github.com/LTRData/props) describes historical MSVC configurations, not an import required by this NMAKE recipe.

Choose the compiler target before selecting CPU (which controls paths and options). The makefile uses _BUILDARCH when CPU is not supplied, otherwise defaults to i386. It has i386, ARM and fallback options, including historical compiler flags. Example from an x64 compiler command prompt with the appropriate dependencies:

```bat
mkdir amd64
nmake CPU=amd64
```

Output: amd64/swapadd.exe. Create the directory first. The presence of an output-directory case does not establish that the current SDK/compiler or runtime works for that target. The legacy fallback disables buffer security checks; do not copy this into new modern builds merely for convenience.

## Verification

Start with the no-argument query on a representative Windows environment and compare reported values with independent system observations where comparable. For parsing changes, use focused cases for byte and suffix units, invalid input, minimum/maximum ordering, overflow and boundaries without making unintended system changes. Preserve current public syntax; document intentional changes. For native query changes, verify returned lengths/offsets and error paths with a suitable harness or controlled environment.

Creation modifies live paging-file state and has no removal command. Only test it in a disposable isolated Windows VM, with sufficient disk space and a recovery plan, using a deliberately selected test volume. Verify the privilege and status behavior and actual resulting state; do not treat successful elevation or a printed OK as independent verification. Do not use production hosts or modify persistent paging configuration as a side effect of testing.

Report exact commands, revisions, toolchain, Windows version, architecture, outputs and untested cases. A successful build or query does not validate creation or establish support on all Windows versions.
