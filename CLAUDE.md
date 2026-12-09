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
  - CLAUDE.md
  - CSharpDay1/CSharpDay1.csproj
  - CSharpDay1/bin/
  - CSharpDay1/obj/
related_repos: []
---

# dotnet_learning

A C# learning repository. It holds one project, `CSharpDay1`: an interactive console app for
managing employees in memory. It targets .NET 10 (`net10.0`) and has `ImplicitUsings` and
`Nullable` turned on. There is no solution file, and no NuGet packages, database, network or
other external services are used.

## Architecture

- `CSharpDay1/Program.cs`: the entry point (`Program.Main`). It runs a menu loop on stdin/stdout:
  1 add, 2 list, 3 find by ID, 4 exit.
- `CSharpDay1/EmployeeService.cs`: `EmployeeService` keeps employees in a `List<Employee>`.
  - `AddEmployee(string)` parses a line in the form `ID,Name,Department,Salary`.
  - `ShowAllEmployes()` prints each employee as `id|name|department|salary`. The method name
    really is misspelled like that.
  - `FindEmployee(int)` searches by ID.
- `CSharpDay1/models/Employee.cs`: `Employee` is a plain class with public fields
  (`employeeId`, `employeeName`, `department`, `salary`).
- All types are in the global namespace.

Known behaviour to keep in mind (do not "fix" these unless a task asks for it):
- `FindEmployee` returns a new, empty `Employee` instead of `null` when no ID matches. Because of
  this, the "Employee not found." branch in `Program.cs` never runs.
- `AddEmployee` uses `int.Parse` and `double.Parse` without validation. Malformed input throws.

## Conventions

- Follow the style already in the file you edit: Allman braces, 4-space indentation, and
  camelCase public fields on the model.
- Keep classes free of console I/O where practical. That makes them testable. New logic belongs
  in services or models, not in `Program.Main`.
- Nullable reference types are enabled. Annotate `?` where a value can be null.
- `dotnet format --verify-no-changes` is the lint gate. Run `dotnet format CSharpDay1/CSharpDay1.csproj`
  to auto-fix formatting. At the time of onboarding, `EmployeeService.cs` already has 4
  whitespace violations, so lint fails on the unchanged code.

## What not to touch

- `.github/` holds the workflows and `agent_tools.py`, which the Task-to-PR platform manages.
  Edits there are flagged as drift.
- `CSharpDay1/bin/` and `CSharpDay1/obj/` are build output. Someone committed them by mistake,
  from a Windows machine. Running `dotnet restore` or `dotnet build` rewrites the tracked files
  there, so never stage or commit those changes. Run `git restore CSharpDay1/bin CSharpDay1/obj`
  before you commit. Removing them from git and adding a `.gitignore` should be its own
  dedicated task.
- `CSharpDay1/CSharpDay1.csproj`: do not change the target framework or project settings unless
  the task requires it.

## How to write tests

- At the time of onboarding there is **no test project**. `dotnet test` on `CSharpDay1.csproj`
  only builds the app and runs zero tests, then exits with code 0.
- To add tests, create an xUnit project next to the app, for example
  `CSharpDay1.Tests/CSharpDay1.Tests.csproj` (`dotnet new xunit -o CSharpDay1.Tests`), and add a
  `ProjectReference` to `../CSharpDay1/CSharpDay1.csproj`. Then point the `test` command in the
  header at the test project, or add a `.sln` that contains both projects.
- Tests must run without live services or an interactive console. Test `EmployeeService` and
  `Employee` directly, not through `Program.Main`. For output, redirect with
  `Console.SetOut(new StringWriter())` and assert on the captured text.
- Keep tests deterministic. `double.Parse` depends on the current culture, so set
  `CultureInfo.CurrentCulture` in tests that parse salaries.
