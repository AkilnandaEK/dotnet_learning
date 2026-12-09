---
stack: dotnet
runtime_image: mcr.microsoft.com/dotnet/sdk:10.0
setup: dotnet restore CSharpDay1/CSharpDay1.csproj
lint: dotnet format CSharpDay1/CSharpDay1.csproj --verify-no-changes --no-restore  # exits non-zero today: 4 known whitespace issues
test: dotnet test CSharpDay1/CSharpDay1.csproj --no-restore  # no-op (exit 0) until a test project exists
build: dotnet build CSharpDay1/CSharpDay1.csproj --no-restore
default_branch: main
protected_paths:
  - .github/workflows/
  - .github/agent/
  - CLAUDE.md
  - "*.csproj"
related_repos:
  - BalaMurugan2705/task-to-pr-workflows
---

# dotnet_learning

A C# learning repository. It currently contains one console app, `CSharpDay1`, which is a small
in-memory employee manager (add / list / find by ID) driven by a text menu.

## Architecture

- `CSharpDay1/CSharpDay1.csproj` is an SDK-style console project (`OutputType=Exe`) that targets
  `net10.0`, with `ImplicitUsings` and `Nullable` enabled. It has no NuGet package references.
- `CSharpDay1/Program.cs` is the entry point. `Main` runs a `while (true)` menu loop that reads from
  `Console.ReadLine()` and calls into the service.
- `CSharpDay1/EmployeeService.cs` keeps the data in a private `List<Employee>`. It has no persistence,
  database or network access.
  - `AddEmployee(string)` parses a CSV line of the form `ID,Name,Department,Salary` with
    `int.Parse` / `double.Parse`. Malformed input throws.
  - `FindEmployee(int)` returns a **new empty `Employee`** when nothing matches (not `null`), so
    the "Employee not found." branch in `Program.cs` is never reached.
- `CSharpDay1/models/Employee.cs` is a plain class with public fields (`employeeId`,
  `employeeName`, `department`, `salary`).
- Every type is in the global namespace. There is no solution (`.sln`) file, so run commands
  against the `.csproj` path.

## Conventions

- Match the existing style: file-scoped types in the global namespace, 4-space indentation,
  Allman braces, and `Console` I/O kept in `Program.cs`.
- Existing members use camelCase public fields (`employeeId`). Keep that in existing types so you
  don't rename them across the app. New code can use standard .NET PascalCase properties.
- Nullable reference types are enabled. Don't add new nullable warnings (`dotnet build` currently
  reports 0 warnings).
- `dotnet format --verify-no-changes` is the lint. As of onboarding, it reports 4 pre-existing
  whitespace issues in `EmployeeService.cs` (two on line 3, one each on lines 18 and 26), so it
  exits non-zero; that is expected, not a regression. Fix them on purpose in a separate
  change rather than as a side effect of unrelated work.

## What not to touch

- `.github/workflows/*` and `.github/agent/agent_tools.py` are managed by the Task-to-PR platform
  (`BalaMurugan2705/task-to-pr-workflows`). Edits are flagged as drift.
- `CSharpDay1/bin/` and `CSharpDay1/obj/` are build outputs that were committed by mistake (there
  is no `.gitignore`). Don't hand-edit them, and don't commit regenerated copies. Removing them and
  adding a `.gitignore` should be its own explicit task.
- Don't change `TargetFramework` or the `Nullable` / `ImplicitUsings` settings unless the task asks
  for it.

## How to write tests

- There is **no test project yet**. `dotnet test CSharpDay1/CSharpDay1.csproj` exits 0 without
  running any tests.
- To add tests, create a sibling xUnit project (for example, `CSharpDay1.Tests/` made with
  `dotnet new xunit`) that holds a `ProjectReference` to `../CSharpDay1/CSharpDay1.csproj`. Then
  point the `test` command in the header at that project.
- Test `EmployeeService` directly (`AddEmployee`, `FindEmployee`). Don't drive `Program.Main`,
  because it blocks on `Console.ReadLine()`. If console output must be checked, redirect it with
  `Console.SetOut(new StringWriter())`.
- Tests must run without live services. The app has no external dependencies, so keep tests pure
  and in-memory: no files, network or databases.
