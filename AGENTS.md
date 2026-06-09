# AGENTS.md

The sole source of truth for what to build is `instructions.md` (technical spec).

## Project structure

```
IisLogViewer.slnx
├── src/IisLogViewer/          — WinForms app (WinExe, net48)
├── src/IisLogViewer.Core/     — class library (net48)
│   ├── Models/                — LogEntry, LogFileInfo
│   ├── Parsing/               — ILogParser, W3CLogParser, NcsaLogParser, LogParserFactory
│   ├── Data/                  — ILogStore, LogStore (in-memory)
│   ├── Querying/              — IQueryEngine, QueryEngine, FilterCriteria, SortCriteria
│   └── SecurityHelper.cs      — input validation, RowFilter/LIKE escaping
└── tests/IisLogViewer.Tests/  — xUnit (78 tests, net48)
    ├── SecurityHelperTests.cs — field/column validation, escaping (32 tests)
    ├── W3CLogParserTests.cs   — parsing + security (9 tests)
    ├── NcsaLogParserTests.cs  — parsing + security (7 tests)
    ├── LogEntryTests.cs       — model tests
    ├── LogParserFactoryTests.cs — format detection
    └── QueryEngineTests.cs    — filter/sort/search
```

## Architecture notes

- **UI**: WinForms (`MainForm`) with `DataTable`-backed `DataGridView` for dynamic columns (fields from `#Fields` header). Filtering uses `DataView.RowFilter` for client-side performance. Toolbar with search box, column filter combos, filter chips, and status bar.
- **Parsing**: W3C parser handles `#Fields` header and quoted values. NCSA parser uses regex for Common and Combined formats. Factory auto-detects format from first content lines. Both parsers enforce max line length (10KB) and field name validation.
- **Query**: `QueryEngine` wraps `ILogStore` and provides filter/search/sort/group over `LogEntry` collections. Filters are case-insensitive.
- **Security**: `SecurityHelper` validates field/column names against allowlist regex `^[a-zA-Z0-9_\-()]+$`, escapes LIKE wildcards (`%`, `_`, `[`) and RowFilter values. Resource limits: 100MB file, 1M rows, 256 fields. Generic error messages prevent info disclosure.
- **Data flow**: File → parser → `LogStore` → `DataTable` → `DataGridView`. No streaming yet — full file loaded into memory.

## What's implemented vs spec

| Spec component | Status |
|---|---|
| Log file loading (dialog, drag-drop) | Partial — dialog only, no drag-drop yet |
| Auto-detect format | Done |
| Merge files (same schema) | Done |
| W3C Extended parsing | Done |
| NCSA Common/Combined parsing | Done |
| Grid/table display | Done |
| Sorting & column management | Done (DataGridView built-in) |
| Full-text search | Done (debounced, all fields) |
| Column filters | Done (equals/contains/starts with) |
| Grouping | Done in query engine, no UI yet |
| Aggregation (count, avg) | Not implemented |
| Multi-file merge with schema check | Done |
| Reload logs | Not implemented |
| Security: RowFilter/LIKE injection prevention | Done (SecurityHelper) |
| Security: Field/column name validation | Done (allowlist regex) |
| Security: Resource limits (file/row/field) | Done |
| Security: Generic error messages | Done |
| Security: Max line length in parsers | Done (10KB) |
| Security: IDisposable cleanup | Not implemented (SEC-009) |
| Security: OpenFileDialog restriction | Not implemented (SEC-008) |

## Portability notes (net48 vs .NET 10)

- Target was changed from **net10.0-windows (WPF)** to **net48 (WinForms)** to eliminate self-contained runtime (~150 KB exe vs ~49 MB)
- All projects use `LangVersion=12` and `Nullable=enable` with SDK-style csproj
- `ImplicitUsings` enabled project-wide — covers `System`, `System.Collections.Generic`, `System.IO`, `System.Linq`, `System.Threading`, `System.Threading.Tasks`
- `System.Runtime.CompilerServices.IsExternalInit` polyfill added to Core project for `init` setter support on net48
- `KeyValuePair<string, string>` deconstruction not available on net48 — replaced with explicit `.Key`/`.Value` access
- `string.Contains(StringComparison)` not available on net48 — replaced with `IndexOf(StringComparison) >= 0`
- `Dictionary.GetValueOrDefault` not available on net48 — replaced with `TryGetValue`
- `[GeneratedRegex]` (source-generated regex) not available on net48 — use `new Regex(..., RegexOptions.Compiled)` instead

## Environment quirks

- `NuGet.config` at repo root clears all private feeds and uses only `nuget.org`. Corporate Azure DevOps feeds are not available in CI.

## Commands

- `dotnet build` — build all projects
- `dotnet test` — run all tests
- `dotnet format` — lint/code style (auto-fix)
- `dotnet publish -c Release src\IisLogViewer\IisLogViewer.csproj` — publish to `src/IisLogViewer/bin/Release/net48/publish/` (~19 KB exe + ~18 KB Core.dll)

## Documentation

- `README.md` — project overview, features, quick start
- `docs/USER_GUIDE.md` — full end-user documentation
- `docs/KEYBOARD_SHORTCUTS.md` — keyboard shortcut reference
- `docs/LOG_FORMATS.md` — supported log formats with examples
