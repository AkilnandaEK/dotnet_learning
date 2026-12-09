---
stack: dotnet
runtime_image: mcr.microsoft.com/dotnet/sdk:10.0
setup: dotnet restore CSharpDay1/CSharpDay1.csproj
lint: dotnet format CSharpDay1/CSharpDay1.csproj --verify-no-changes --no-restore
test: dotnet test CSharpDay1/CSharpDay1.csproj --no-restore
build: dotnet build CSharpDay1/CSharpDay1.csproj --no-restore
default_branch: main
protected_paths:
  - .github/
  - CSharpDay1/bin/
  - CSharpDay1/obj/
  - CSharpDay1/CSharpDay1.csproj
related_repos: []
---

# dotnet_learning

A C# learning repository. It holds one console app, `CSharpDay1`, a menu-driven,
in-memory employee manager (add, list, and find employees by ID).

## Architecture

- `CSharpDay1/CSharpDay1.csproj`: SDK-style project, `net10.0`, `OutputType=Exe`,
  `ImplicitUsings` and `Nullable` enabled. It has no NuGet dependencies.
- `CSharpDay1/Program.cs`: entry point (`Program.Main`). Runs the interactive console
  loop: it reads the menu choice from `Console.ReadLine()` and calls the service.
- `CSharpDay1/EmployeeService.cs`: business logic. Keeps a `List<Employee>` in memory,
  parses `"ID,Name,Department,Salary"` CSV strings in `AddEmployee`, and searches in
  `FindEmployee`.
- `CSharpDay1/models/Employee.cs`: plain data class with public fields.
- No database, network, or file I/O. All state lives in memory and is lost on exit.
- Types live in the global namespace (no `namespace` declarations).
- There is no solution (`.sln`) file. Run commands against the `.csproj` path from the
  repo root.

## Conventions

- Follow the existing style: top-level classes, 4-space indentation, braces on new
  lines (Allman).
- `Nullable` is enabled. Use `string?` for values that can be null (for example, the
  result of `Console.ReadLine()`), and don't add new nullable warnings.
- Keep console I/O in `Program.cs` and logic in `EmployeeService` so the logic can be
  tested without a console.
- The existing code already fails `dotnet format --verify-no-changes`
  (missing spaces in `EmployeeService.cs`). Don't mix reformatting into unrelated
  changes. Fix formatting in a dedicated change (`dotnet format CSharpDay1/CSharpDay1.csproj`).

## What not to touch

- `CSharpDay1/bin/` and `CSharpDay1/obj/` are build output committed by mistake (they
  contain Windows paths). Don't edit them by hand or commit regenerated copies.
  Running `dotnet restore`/`build` in place rewrites them, so run
  `git checkout -- CSharpDay1/bin CSharpDay1/obj` before committing. Removing them and
  adding a `.gitignore` needs its own reviewed change.
- `.github/` (agent workflows and `agent_tools.py`) is platform infrastructure. Don't
  modify it as part of feature work.
- Don't change `TargetFramework` or the project settings unless the task asks for it.

## How to write tests

- There is no test project yet, so the `test` command currently builds the app and
  runs zero tests (exit code 0).
- Add tests in a separate xUnit project, for example `CSharpDay1.Tests/`:
  `dotnet new xunit -o CSharpDay1.Tests -f net10.0` and then
  `dotnet add CSharpDay1.Tests reference CSharpDay1/CSharpDay1.csproj`.
  After that, point the `test` command in the header at `CSharpDay1.Tests/CSharpDay1.Tests.csproj`
  (or add a `.sln` covering both projects).
- Test `EmployeeService` directly: `AddEmployee` parsing, `FindEmployee` hits and
  misses (a miss currently returns a default `Employee` with `employeeId == 0`, not
  `null`). For console output, redirect with `Console.SetOut(new StringWriter())`.
- Tests must be hermetic: no live services, network, files, or real stdin. Don't
  drive `Program.Main` interactively. It loops forever until it reads `"4"`, so feed
  it input with `Console.SetIn(new StringReader(...))` if you have to test it.
