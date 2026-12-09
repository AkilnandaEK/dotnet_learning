---
stack: dotnet
runtime_image: mcr.microsoft.com/dotnet/sdk:10.0
setup: dotnet restore CSharpDay1/CSharpDay1.csproj
lint: dotnet format CSharpDay1/CSharpDay1.csproj --verify-no-changes --no-restore
test: dotnet test CSharpDay1/CSharpDay1.csproj --no-restore
build: dotnet build CSharpDay1/CSharpDay1.csproj --no-restore -c Release
default_branch: main
protected_paths:
  - .github/
  - CSharpDay1/bin/
  - CSharpDay1/obj/
  - "*.csproj"
related_repos:
  - BalaMurugan2705/task-to-pr-workflows
---

# CLAUDE.md

## Overview

A small C# learning project: one interactive console app, `CSharpDay1`, that manages
employees in memory. It targets **.NET 10** (`net10.0`) with `ImplicitUsings` and
`Nullable` turned on. It has no NuGet dependencies, no database, no network calls and
no solution file.

## Architecture

```
CSharpDay1/
  CSharpDay1.csproj      SDK-style Exe project, net10.0
  Program.cs             Entry point: console menu loop (add / list / find / exit)
  EmployeeService.cs     In-memory store (List<Employee>) and its operations
  models/Employee.cs     Plain data class: employeeId, employeeName, department, salary
.github/
  workflows/agent-*.yml  Task-to-PR platform workflows (managed elsewhere)
  agent/agent_tools.py   Helper script for those workflows
```

- `Program.Main` reads from `Console.ReadLine()` and sends each menu choice to `EmployeeService`.
- `EmployeeService.AddEmployee` parses a comma-separated line, `ID,Name,Department,Salary`,
  with `int.Parse` and `double.Parse`.
- `EmployeeService.FindEmployee` returns `new Employee()` when no match is found, never
  `null`, so the "Employee not found." branch in `Program.cs` currently can't be reached.
  Keep this in mind before you change either side.
- All types are in the global namespace (no `namespace` declarations).
- State lives only in memory and is lost when the app exits.

## Conventions

- Match the existing style: Allman braces, 4-space indentation, one public class per file,
  and model classes in `models/`.
- Employee fields are public camelCase fields (`employeeId`, ...). Don't rename them in
  unrelated changes; a rename is a breaking change across every file.
- Nullable reference types are on. Use `string?` for possibly-null input (for example
  `Console.ReadLine()`) and fix new nullable warnings rather than suppressing them.
- Formatting follows `dotnet format` defaults (there is no `.editorconfig`). Run the lint
  command before you open a PR. Note: on `main`, `EmployeeService.cs` already has four
  whitespace violations (lines 3, 18 and 26), so lint fails until someone fixes them.
  Fix them in a separate, dedicated change.

## What not to touch

- `.github/workflows/` and `.github/agent/` are managed by the Task-to-PR platform. Edits
  are flagged as drift.
- `CSharpDay1/bin/` and `CSharpDay1/obj/` are build outputs that happen to be committed.
  `restore`, `build` and `test` rewrite them. Don't include those changes in a PR; revert
  them with `git checkout -- CSharpDay1/bin CSharpDay1/obj`. Untracking them and adding a
  `.gitignore` is a reasonable future task, but do it only when a task asks for it.
- `CSharpDay1.csproj`: don't change the target framework or add packages unless the task
  asks for it.

## Commands

All commands work offline after `setup` (which needs the NuGet feed only if packages are
ever added). Nothing needs a live service.

| Step  | Command |
|-------|---------|
| setup | `dotnet restore CSharpDay1/CSharpDay1.csproj` |
| lint  | `dotnet format CSharpDay1/CSharpDay1.csproj --verify-no-changes --no-restore` |
| build | `dotnet build CSharpDay1/CSharpDay1.csproj --no-restore -c Release` |
| test  | `dotnet test CSharpDay1/CSharpDay1.csproj --no-restore` |
| run   | `dotnet run --project CSharpDay1` (interactive; reads stdin) |

There is no test project yet. `dotnet test` builds the app, runs zero tests and exits 0.

## How to write tests

When the first tests are added:

1. Create a sibling xUnit project:
   `dotnet new xunit -o CSharpDay1.Tests -f net10.0` and then
   `dotnet add CSharpDay1.Tests reference CSharpDay1/CSharpDay1.csproj`.
2. Add a solution, `dotnet new sln -n dotnet_learning` plus `dotnet sln add CSharpDay1 CSharpDay1.Tests`.
   Then point the header's `setup`, `lint`, `test` and `build` commands at the `.sln`
   instead of the `.csproj`.
3. Test `EmployeeService` directly; it is plain in-memory logic, so no mocks or services are
   needed. Good first cases:
   - `AddEmployee("1,Ann,IT,5000")` followed by `FindEmployee(1)` returns the matching fields.
   - `FindEmployee` with an unknown id returns an empty `Employee` (current behavior).
   - Malformed input (too few fields, a non-numeric id or salary) throws `IndexOutOfRangeException`
     or `FormatException` today. Pin the behavior you intend.
4. For console output (`ShowAllEmployes`), redirect it with `Console.SetOut(new StringWriter())`.
   For `Program.Main`, feed input with `Console.SetIn(new StringReader("4\n"))`.
   Never rely on a real terminal.
5. Tests must be deterministic and offline. Don't use files, the network or the clock.
   `double.Parse` depends on the culture, so set `CultureInfo.CurrentCulture = CultureInfo.InvariantCulture`
   in tests that parse salaries.
