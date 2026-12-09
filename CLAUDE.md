---
stack: dotnet
runtime_image: mcr.microsoft.com/dotnet/sdk:10.0
setup: dotnet restore CSharpDay1/CSharpDay1.csproj
# lint currently fails (exit 2): whitespace issues in EmployeeService.cs, to be fixed in a formatting task
lint: dotnet format CSharpDay1/CSharpDay1.csproj --verify-no-changes --no-restore
test: dotnet test CSharpDay1/CSharpDay1.csproj --no-restore
build: dotnet build CSharpDay1/CSharpDay1.csproj --no-restore
default_branch: main
protected_paths:
  - .github/
  - CLAUDE.md
  - "*.csproj"
related_repos: []
---

# dotnet_learning

A C# learning repository. It holds one console app, `CSharpDay1`, which is an
interactive employee-management menu (add, list, find employees in memory).

## Stack

- C# on .NET, `TargetFramework` `net10.0` (`CSharpDay1/CSharpDay1.csproj`).
- `ImplicitUsings` and `Nullable` are enabled.
- No NuGet package references, no database, no network calls. Everything is in memory,
  so builds and tests never need live services.

## Architecture

```
CSharpDay1/
  CSharpDay1.csproj      SDK-style console project (OutputType Exe)
  Program.cs             Main(): menu loop that reads from Console.ReadLine()
  EmployeeService.cs     In-memory List<Employee>; AddEmployee parses "ID,Name,Department,Salary"
  models/Employee.cs     Plain data class with public fields
  bin/, obj/             Build output, committed to git by mistake (see below)
.github/                 Task-to-PR agent platform workflows and helper script
```

- Types live in the global namespace (no `namespace` declarations).
- `Program` handles all console I/O. `EmployeeService` holds the data and the logic.
  Keep that split so the logic can be tested without a console.
- `FindEmployee` returns a new empty `Employee` when the ID is not found, not `null`.
  Because of that, `Program`'s "Employee not found." branch never runs. Know this before
  you change either side.

## Conventions

- Follow the existing style: PascalCase for types and methods, 4-space indentation,
  Allman braces.
- Model fields are public camelCase fields (`employeeId`, `employeeName`, ...). Don't
  rename them as a side effect of an unrelated change.
- Keep `Nullable` enabled. Use `?` annotations instead of suppressing warnings.
- Run `dotnet format` on the files you touch. Today the repo does not pass
  `--verify-no-changes`: `EmployeeService.cs` has whitespace issues. Fix those only in
  a task that is about formatting.

## What not to touch

- `.github/workflows/*` and `.github/agent/agent_tools.py` are managed by the Task-to-PR
  platform. Edits are flagged as drift.
- `CSharpDay1/bin/` and `CSharpDay1/obj/` are build artifacts but are tracked in git.
  Running restore, build or test rewrites them. Don't commit those changes, and don't
  delete them unless the task asks you to (then also add a `.gitignore`).
- `.agent-base/` is a working copy used by the agent runner. It is not part of the project.
- Don't change `TargetFramework` or add package references without a task that asks for it.

## How to write tests

There is no test project yet. `dotnet test` on the app project succeeds but runs zero tests.
To add tests:

1. Create a sibling project, for example `CSharpDay1.Tests/` with xUnit
   (`dotnet new xunit -o CSharpDay1.Tests`), targeting `net10.0`.
2. Reference the app: `dotnet add CSharpDay1.Tests reference CSharpDay1/CSharpDay1.csproj`.
3. Test `EmployeeService` directly: `AddEmployee` parsing, `FindEmployee` hit and miss.
   Don't drive `Program.Main`. It loops on `Console.ReadLine()` and blocks.
4. Keep tests hermetic: no files, network or environment-dependent values. Watch
   culture-sensitive parsing (`double.Parse`) and pin the culture if a test depends on it.
5. When a test project exists, update the `test` command in the header above (for example
   add a solution file and run `dotnet test` on it).
