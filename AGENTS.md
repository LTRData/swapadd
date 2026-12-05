# swapadd agent instructions

Read [README.md](README.md), [BUILD.md](BUILD.md), [ARCHITECTURE.md](ARCHITECTURE.md) and [CONTRIBUTING.md](CONTRIBUTING.md). This small native Windows CLI remains in practical use.

- Preserve the no-argument query and explicit creation modes, size units, command syntax, output/error and return-code contracts. Creation affects the running system only; do not silently add persistent configuration or removal behavior.
- Verify native API declarations, structure layouts, pointer widths, status handling and target-specific availability against actual Windows interfaces. Coordinate declaration corrections in [include](https://github.com/LTRData/include); do not substitute unrelated SDK structures blindly.
- Review bounds and NextEntryOffset traversal, native query result lengths, page-size/unit calculations and size parsing, including overflow and malformed arguments. Do not describe the current parser as comprehensive validation.
- Pagefile creation requires SeCreatePagefilePrivilege; elevation does not grant a privilege absent from the token. Preserve access controls and honest error reporting; test creation only in a disposable Windows VM with sufficient disk space, not on the host or production server.
- Preserve shared WinStructured dependencies, historical compiler/runtime compatibility, warnings and local style. Report actual build/query/runtime tests, and unverified Windows/architecture paths.
- Preserve MIT. Do not change release/publishing/signing policy or merge PRs without authorization.
