# swapadd architecture

swapadd is a single native Unicode C++ CLI in swapadd.cpp, with a legacy NMAKE build. It exposes two distinct operations rather than a persistent paging-file management service.

| Area | Responsibility |
| --- | --- |
| wmain, no arguments | Query basic system information, pagefile records and registry-quota/pool information via NtQuerySystemInformation; format results |
| ReadLargeInteger / syntax_help | Parse size arguments and report usage |
| wmain, three arguments | Convert the DOS pathname to an NT pathname, parse sizes, request the privilege and invoke NtCreatePagingFile |
| Startup and linking | Conditional CRT startup, shared WinStructured formatting/error helpers, ntdll and shell32 imports |

The query path traverses variable-length native records via NextEntryOffset and calculates sizes/usage using the system page size. Preserve bounds, units, pointer widths and status/error translation. Native API compatibility depends on the real target DLL and structures, not merely compilation against a header.

The creation path changes the running system, not its persistent registry paging-file settings. The privilege adjustment is an attempt, not a grant. The tool has no remove operation or rollback. The current documented suffixes are bytes and K/M/G; the implementation also has T/E fallthrough cases. Any parser change should account for the existing behavior and explicitly distinguish intended valid inputs from overflow or validation limitations.

Native declarations and helpers come from include and matching support libraries; avoid duplicating them here. The application-specific query/creation behavior belongs in this small utility. There is no daemon, GUI or additional configuration layer.
