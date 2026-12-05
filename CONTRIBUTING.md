# Contributing to swapadd

Read [AGENTS.md](AGENTS.md), [BUILD.md](BUILD.md) and [ARCHITECTURE.md](ARCHITECTURE.md). swapadd remains in practical use; keep changes focused on its query and explicit live-system creation functions.

Explain the affected native API, output/CLI contract, Windows version, architecture and compiler/runtime. Preserve unit conventions, error/exit behavior and the distinction between live and persistent configuration unless a deliberate change is approved. For native structures and functions, cite applicable documentation or target-specific evidence and distinguish observed behavior from assumptions.

Verify parsing and query changes with independent expected values and controlled malformed inputs. Test creation only in a disposable Windows VM with sufficient storage; it has no removal operation. Verify both allowed and denied privilege paths without weakening security. Report exact commands, tool versions, results and unverified configurations; compile success is not a runtime guarantee.

Follow existing style and warning policy, preserve MIT, and coordinate shared header or library fixes in their repositories. Do not silently modernize historical compiler flags or expand the program into a different system-management tool. Maintainers authorize releases and merges.
