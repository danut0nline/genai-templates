# Request Template — Project-Agnostic

> Copy this template and fill in the sections for your project.
> The project spec lives in `instructions.md` — that is the sole source of truth for what to build.

---

## 1. Project Overview

```
Project Name:
Target Framework:
UI Framework:
Output Type:        [single exe / multi-file / library]
Key Constraint:     [e.g., minimum exe size, performance, compatibility]
```

### Goal

<!-- One sentence: what does this project do and why? -->

### Constraints & Preferences

- [ ] Constraint 1 (e.g., app size is the main consideration)
- [ ] Constraint 2 (e.g., must target .NET Framework 4.8)
- [ ] Constraint 3 (e.g., single exe output, no DLLs)

---

## 2. Initial Setup

### Steps

1. **Read `instructions.md`** — the technical spec is the sole source of truth
2. **Choose framework** — consider target audience, deployment model, exe size
3. **Set up project structure** — follow this convention:

```
SolutionName.slnx
├── src/ProjectName/           — main app
├── src/ProjectName.Core/     — core library (parsing, models, logic)
│   ├── Models/
│   ├── Parsing/
│   ├── Data/
│   └── Querying/
└── tests/ProjectName.Tests/  — xUnit tests
```

4. **Configure csproj** — SDK-style, modern C# features:

```xml
<PropertyGroup>
  <TargetFramework>net48</TargetFramework>
  <LangVersion>12</LangVersion>
  <Nullable>enable</Nullable>
  <ImplicitUsings>enable</ImplicitUsings>
</PropertyGroup>
```

5. **Verify build** — `dotnet build` with 0 errors, 0 warnings
6. **Verify tests** — `dotnet test` with all tests passing

### Portability Notes (net48 specific)

If targeting .NET Framework 4.8, apply these workarounds:

| Feature | .NET 10 | net48 Replacement |
|---|---|---|
| `[GeneratedRegex]` | Source-generated regex | `new Regex(..., RegexOptions.Compiled)` |
| `KeyValuePair` deconstruction | `var (k, v) = pair` | `pair.Key` / `pair.Value` |
| `string.Contains(StringComparison)` | `s.Contains("x", StringComparison.OrdinalIgnoreCase)` | `s.IndexOf("x", StringComparison.OrdinalIgnoreCase) >= 0` |
| `Dictionary.GetValueOrDefault` | `dict.GetValueOrDefault(key)` | `dict.TryGetValue(key, out var val)` |
| `init` setters | Built-in | Add `IsExternalInit.cs` polyfill |
| `ImplicitUsings` | Automatic | Enable in csproj, covers System, System.IO, System.Linq, etc. |

---

## 3. Security Practices

> Always perform a security review before adding features. Track findings in `SECURITY_REVIEW.md`.

### Security Review Checklist

- [ ] **Input validation** — all user input validated against allowlist regex
- [ ] **Expression injection** — RowFilter, SQL, sort expressions use escaped/validated values
- [ ] **Resource limits** — file size, row count, field count, line length bounded
- [ ] **Information disclosure** — exception messages are generic, no stack traces shown
- [ ] **LIKE/wildcard escaping** — `%`, `_`, `[` escaped in user-provided patterns
- [ ] **Column/field name validation** — regex `^[a-zA-Z0-9_\-()]+$` before use in expressions
- [ ] **IDisposable cleanup** — CancellationTokenSource, StreamReader, etc. disposed on close

### SecurityHelper Pattern

Create a static `SecurityHelper` class in the Core project:

```csharp
public static class SecurityHelper
{
    private static readonly Regex ValidName = new(@"^[a-zA-Z0-9_\-()]+$", RegexOptions.Compiled);

    public static bool IsValidName(string name) =>
        name.Length > 0 && name.Length <= 128 && ValidName.IsMatch(name);

    public static string EscapeRowFilterValue(string value) =>
        value.Replace("'", "''");

    public static string EscapeLikePattern(string value) =>
        value.Replace("[", "[[]").Replace("%", "[%]").Replace("_", "[_]");

    public static string SanitizeField(string fieldName)
    {
        if (!IsValidName(fieldName))
            throw new ArgumentException($"Invalid field name: '{fieldName}'");
        return $"[{EscapeRowFilterValue(fieldName)}]";
    }
}
```

### Error Handling Pattern

```csharp
// BAD — exposes internals
catch (Exception ex)
{
    MessageBox.Show($"Error: {ex.Message}");
}

// GOOD — generic message
catch
{
    MessageBox.Show("Failed to read file. Check file format and permissions.",
        "Error", MessageBoxButtons.OK, MessageBoxIcon.Error);
}
```

### Resource Limits Pattern

```csharp
const long MaxFileSizeBytes = 100 * 1024 * 1024;
const int MaxRows = 1_000_000;
const int MaxFields = 256;
const int MaxLineLength = 10_000;

// Check before processing
var fsInfo = new FileInfo(file);
if (fsInfo.Length > MaxFileSizeBytes) { /* warn and skip */ }

// Check during parsing
if (line.Length > MaxLineLength) continue;
```

### SECURITY_REVIEW.md Template

```markdown
# Security Review — [Project Name]

**Date**:
**Scope**: All source files
**Status**: [Open / N/M fixed]

## Findings

### 1. [Title]
**ID**: SEC-001
**Severity**: Critical/High/Medium/Low
**File**:
**Attack vector**:

**Description**:
**Impact**:
**Fix**:

---

## Fix Tracking

| ID | Title | Severity | Priority | Status |
|----|-------|----------|----------|--------|
| SEC-001 | | | | ☐ Open |
```

---

## 4. Testing Practices

> Tests are mandatory for all security fixes and core logic. Target: every security finding has at least one test.

### Test Structure

```
tests/ProjectName.Tests/
├── SecurityHelperTests.cs     — validation, escaping, sanitization
├── ParserTests.cs             — parsing + security (injection, limits)
├── ModelTests.cs              — model behavior
└── EngineTests.cs             — query/filter/sort logic
```

### Test Patterns

```csharp
// Theory for valid/invalid inputs
[Theory]
[InlineData("date", true)]
[InlineData("field; DROP TABLE", false)]
[InlineData("field] OR 1=1", false)]
public void IsValidName_ReturnsExpected(string name, bool expected)
{
    Assert.Equal(expected, SecurityHelper.IsValidName(name));
}

// Fact for boundary conditions
[Fact]
public void Parse_LongLine_IsSkipped()
{
    var longField = new string('x', 15_000);
    var log = $"#Fields: date\n{longField}";
    var parser = new MyParser();
    var (info, entries) = parser.Parse(new StringReader(log));
    Assert.Empty(entries);
}

// Fact for injection attempts
[Fact]
public void Parse_FieldWithInjection_IsFilteredOut()
{
    var log = "#Fields: date field];DROP sc-status\n2024-01-15 value 200";
    var parser = new MyParser();
    var (info, entries) = parser.Parse(new StringReader(log));
    Assert.DoesNotContain("field];DROP", info.Fields);
}
```

### Test Naming Convention

```
Method_Condition_ExpectedResult
```

Examples:
- `IsValidName_InvalidNames_ReturnsFalse`
- `Parse_LongLine_IsSkipped`
- `EscapeRowFilterValue_EscapesSingleQuotes`

### Verification Commands

```bash
dotnet build          # 0 errors, 0 warnings
dotnet test           # all tests passing
dotnet format         # code style check
```

---

## 5. Documentation Standards

> Create docs after core features are implemented. Keep them updated with each change.

### Required Files

| File | Purpose | When to Create |
|---|---|---|
| `README.md` | Project overview, quick start, build instructions | First |
| `docs/USER_GUIDE.md` | Complete end-user documentation | After core features |
| `docs/KEYBOARD_SHORTCUTS.md` | Quick reference card | If app has keyboard shortcuts |
| `docs/LOG_FORMATS.md` | Supported data formats | If app parses specific formats |
| `SECURITY_REVIEW.md` | Security findings tracking | During security review |
| `AGENTS.md` | Project structure, architecture, commands | First, update with each change |

### README.md Template

```markdown
# Project Name

One-line description.

## Features

- **Feature 1** — description
- **Feature 2** — description

## Quick Start

1. Run the app
2. Do X
3. Do Y

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| Ctrl+F | Open find |

## Documentation

- [User Guide](docs/USER_GUIDE.md)
- [Keyboard Shortcuts](docs/KEYBOARD_SHORTCUTS.md)

## Requirements

- Windows 7+
- .NET Framework 4.8

## Building

dotnet build
dotnet test
dotnet publish -c Release src\App\App.csproj
```

### AGENTS.md Template

```markdown
# AGENTS.md

The sole source of truth for what to build is `instructions.md`.

## Project structure

[tree diagram]

## Architecture notes

- **UI**: [framework, key patterns]
- **Parsing**: [formats supported, detection logic]
- **Query**: [filtering, sorting approach]
- **Security**: [validation, escaping, limits]
- **Data flow**: [pipeline description]

## What's implemented vs spec

| Spec component | Status |
|---|---|
| Feature A | Done |
| Feature B | Not implemented |

## Portability notes (net48 vs .NET 10)

- [workaround 1]
- [workaround 2]

## Commands

- dotnet build
- dotnet test
- dotnet format

## Documentation

- README.md
- docs/USER_GUIDE.md
- docs/KEYBOARD_SHORTCUTS.md
- docs/LOG_FORMATS.md
```

### Documentation Rules

1. **Update AGENTS.md after every code change** — keep structure, test count, and status current
2. **User guide mirrors the UI** — each feature gets a section with screenshots descriptions
3. **Keyboard shortcuts in a table** — shortcut, action, context
4. **Log/data formats include examples** — real-world sample data
5. **No emojis** unless user explicitly requests them

---

## 6. Git Commit Conventions

### Commit Message Format

```
<type>: <short summary>

<optional body — bullet points explaining what changed>
```

### Types

| Type | Use For |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `test` | Adding/fixing tests |
| `docs` | Documentation only |
| `refactor` | Code restructure (no behavior change) |
| `security` | Security fix |
| `chore` | Build, config, tooling |

### Examples

```
feat: single-file exe via Costura.Fody + security review

test: add security test coverage for all fixed vulnerabilities

docs: add end-user documentation

security: fix RowFilter injection and LIKE wildcard escaping
```

### Rules

- Commit after each logical unit of work (feature, fix, test batch, docs)
- Run `dotnet build` and `dotnet test` before committing
- Never commit secrets, API keys, or connection strings
- Keep commits atomic — one concern per commit

---

## 7. Feature Implementation Workflow

### Step-by-Step

1. **Research** — search codebase, understand existing patterns
2. **Plan** — outline approach, present to user for confirmation
3. **Implement** — write code following existing conventions
4. **Test** — add tests for new logic, especially security-related
5. **Verify** — `dotnet build` + `dotnet test` (0 errors, all passing)
6. **Document** — update AGENTS.md, add user-facing docs if needed
7. **Commit** — descriptive message with type prefix

### When Adding a Security Fix

1. Create `SecurityHelper` method or update existing validation
2. Apply fix in the affected file(s)
3. Add tests in the corresponding `*Tests.cs` file
4. Update `SECURITY_REVIEW.md` tracking table
5. Update `AGENTS.md` architecture notes
6. Run full test suite
7. Commit with `security:` or `test:` prefix

### When Updating Documentation

1. Update `AGENTS.md` first (test count, structure, status)
2. Update user-facing docs if feature changed
3. Commit with `docs:` prefix

---

## 8. Common Patterns

### Single Exe Output (net48 + Costura.Fody)

```xml
<!-- In main app .csproj -->
<PackageReference Include="Costura.Fody" Version="5.7.0" />
<DebugType>none</DebugType>
<GenerateRuntimeConfigurationFiles>false</GenerateRuntimeConfigurationFiles>

<Target Name="DeleteConfig" AfterTargets="Build">
  <Delete Files="$(OutputPath)$(OutputType).exe.config" />
</Target>
```

```xml
<!-- FodyWeavers.xml -->
<Weavers>
  <Costura />
</Weavers>
```

### DataGridView Optimization (WinForms)

```csharp
dataGridView.AutoSizeColumnsMode = DataGridViewAutoSizeColumnsMode.Fill;
dataGridView.SelectionMode = DataGridViewSelectionMode.FullRowSelect;
dataGridView.ReadOnly = true;
dataGridView.AllowUserToAddRows = false;
dataGridView.AllowUserToDeleteRows = false;

// Double buffering for smooth scrolling
typeof(DataGridView).InvokeMember(
    "DoubleBuffered",
    BindingFlags.NonPublic | BindingFlags.Instance | BindingFlags.SetProperty,
    null, dataGridView, new object[] { true });
```

### Debounced Search

```csharp
private CancellationTokenSource? _searchCts;

private async void SearchBox_TextChanged(object? sender, EventArgs e)
{
    _searchCts?.Cancel();
    _searchCts = new CancellationTokenSource();
    var token = _searchCts.Token;

    await Task.Delay(200, token);
    if (token.IsCancellationRequested) return;

    ApplyFilters(); // actual filter logic
}
```

### Context Menu Filtering

```csharp
// Build filter from right-clicked cell
var value = dataGridView.CurrentCell.Value?.ToString() ?? "";
var field = dataGridView.Columns[dataGridView.CurrentCell.ColumnIndex].Name;

contextMenu.Items.Add($"Equals \"{value}\"", null, (_, _) =>
    AddFilter(field, FilterOperator.Equals, value));
contextMenu.Items.Add($"Contains \"{value}\"", null, (_, _) =>
    AddFilter(field, FilterOperator.Contains, value));
```

---

## 9. Checklist Template

Copy this for each new project:

```markdown
## Project Setup
- [ ] Read instructions.md
- [ ] Choose target framework
- [ ] Set up project structure
- [ ] Configure csproj (LangVersion, Nullable, ImplicitUsings)
- [ ] Verify build (0 errors, 0 warnings)
- [ ] Verify tests (all passing)
- [ ] Create AGENTS.md
- [ ] Create README.md

## Core Features
- [ ] Feature 1
- [ ] Feature 2
- [ ] Feature 3

## Security
- [ ] Security review completed
- [ ] SECURITY_REVIEW.md created
- [ ] SecurityHelper class created
- [ ] All Critical/High/Medium findings fixed
- [ ] Security tests added (one per finding)
- [ ] All tests passing

## Documentation
- [ ] README.md (overview, quick start)
- [ ] docs/USER_GUIDE.md (full user guide)
- [ ] docs/KEYBOARD_SHORTCUTS.md (if applicable)
- [ ] docs/LOG_FORMATS.md (if applicable)
- [ ] AGENTS.md updated with test count and structure

## Final
- [ ] Build passes
- [ ] All tests pass
- [ ] AGENTS.md reflects current state
- [ ] Commits are atomic and well-described
```

---

## 10. Anti-Patterns to Avoid

| Anti-Pattern | Why It's Bad | Do This Instead |
|---|---|---|
| Swallowed exceptions | Bugs hidden, no diagnostics | Log internally, show generic message to user |
| String interpolation in queries | Expression injection | Use parameterized expressions or escape values |
| Unbounded loops | Memory/CPU DoS | Add resource limits (rows, file size, line length) |
| Skipping tests | Regressions go unnoticed | Every security fix needs at least one test |
| Outdated AGENTS.md | Agent makes wrong assumptions | Update after every code change |
| Committing without building | Broken code in history | Always `dotnet build` + `dotnet test` first |
| Assuming library availability | Build failures on different machines | Check existing packages before adding new ones |
| Using modern C# features on net48 | Build errors | Check net48 compatibility table in Section 2 |
