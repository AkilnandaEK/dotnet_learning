---
stack: dotnet
runtime_image: mcr.microsoft.com/dotnet/sdk:10.0
setup: dotnet restore CSharpDay1/CSharpDay1.csproj --artifacts-path /tmp/dotnet-artifacts
lint: dotnet format whitespace CSharpDay1 --folder --verify-no-changes
test: dotnet test CSharpDay1/CSharpDay1.csproj --no-restore --artifacts-path /tmp/dotnet-artifacts
build: dotnet build CSharpDay1/CSharpDay1.csproj --no-restore --artifacts-path /tmp/dotnet-artifacts
default_branch: main
protected_paths:
  - .github/
  - CSharpDay1/bin/
  - CSharpDay1/obj/
  - CSharpDay1/CSharpDay1.csproj
related_repos:
  - BalaMurugan2705/task-to-pr-workflows
---

# dotnet_learning

A C# learning repository. It currently contains one console app, `CSharpDay1`, a
menu-driven in-memory employee manager.

## Stack

- C# on .NET, `TargetFramework` `net10.0`, `Nullable` and `ImplicitUsings` enabled.
- SDK-style project with no NuGet package references and no solution file.
- No database, network or other external services. Everything (including tests) runs offline
  once the SDK is installed.

## Architecture

```
CSharpDay1/
  CSharpDay1.csproj      project file (Exe, net10.0)
  Program.cs             entry point: console menu loop (add / list / find / exit)
  EmployeeService.cs     in-memory List<Employee> plus Add/ShowAll/Find operations
  models/Employee.cs     plain data class (public fields)
  bin/, obj/             build output that is committed to git (see "What not to touch")
.github/
  workflows/agent-*.yml  Task-to-PR platform workflows (call BalaMurugan2705/task-to-pr-workflows)
  agent/agent_tools.py   platform helper script (manifest parsing, secret scan, PR body)
```

- All types live in the global namespace (there are no `namespace` declarations).
- `Program.Main` reads from `Console` and calls `EmployeeService`. `EmployeeService.AddEmployee`
  takes a CSV string `ID,Name,Department,Salary` and parses it with `int.Parse` / `double.Parse`.
- State is held only in memory and is lost when the program exits.

## Commands

The header commands write build output to `/tmp/dotnet-artifacts` via `--artifacts-path`.
**Always use them as written.** A plain `dotnet build` / `dotnet restore` / `dotnet test`
rewrites the committed files under `CSharpDay1/bin/` and `CSharpDay1/obj/` and adds untracked
files there, which then show up in the diff.

- Lint uses `dotnet format whitespace --folder`, which needs no restore or build, so it does not
  touch `bin/`/`obj/` either. (`dotnet format` without the `whitespace` subcommand does not accept
  `--artifacts-path`.)
- Run the app: `dotnet run --project CSharpDay1 --artifacts-path /tmp/dotnet-artifacts` (it is
  interactive and blocks on `Console.ReadLine`, so don't use it in CI).
- If you ran a command without `--artifacts-path` by mistake, restore the tracked artifacts with
  `git checkout -- CSharpDay1/bin CSharpDay1/obj && git clean -fd CSharpDay1/bin CSharpDay1/obj`.

Current state (checked when this file was written, .NET SDK 11.0.100):
- setup, build: pass.
- test: exits 0 but runs nothing. There is no test project yet.
- lint: **fails on existing code**. `EmployeeService.cs` lines 3, 18 and 26 are missing spaces
  (`new List<Employee>{}`, `foreach(`). This was already there before CLAUDE.md was added. Fix it
  in its own change (`dotnet format whitespace CSharpDay1 --folder`), not bundled with unrelated work.

## Conventions

- Follow the existing file layout: one public class per file, data classes go in `models/`.
- The existing code uses camelCase public fields on `Employee` (`employeeId`, `employeeName`, …)
  and the method name `ShowAllEmployes` (sic). Renaming them is a breaking change across
  `Program.cs` and `EmployeeService.cs`, so only do it when a task asks for it.
- Nullable reference types are on. Declare possibly-null values as `T?` and keep the build at
  0 warnings.
- Use 4-space indentation and Allman braces, matching `dotnet format` defaults.
- Console I/O stays in `Program.cs`. Keep `EmployeeService` logic testable. New logic should take
  and return values rather than read from `Console` directly (`ShowAllEmployes` already
  writes to `Console`. That is existing behaviour, so don't copy it as the pattern for new code).

## Known issues (existing behaviour, don't fix as a side effect)

- `EmployeeService.FindEmployee` returns `new Employee()` instead of `null` when no match is
  found, so the "Employee not found." branch in `Program.cs` never runs (an unknown ID prints
  an empty employee with ID 0).
- `AddEmployee` throws (`IndexOutOfRangeException` / `FormatException`) on malformed input,
  which crashes the menu loop.

## What not to touch

- `.github/workflows/agent-*.yml` and `.github/agent/agent_tools.py` are managed by the
  Task-to-PR platform. Edits are flagged as drift.
- `CSharpDay1/bin/` and `CSharpDay1/obj/` are committed build output. Don't edit them by hand and
  don't commit regenerated versions. Removing them from git (plus adding a `.gitignore`) is a
  reasonable cleanup, but only as its own explicitly requested task.
- `CSharpDay1/CSharpDay1.csproj`: don't change the target framework or project settings
  unless the task requires it.

## How to write tests

There is no test project yet. When adding tests:

1. Create an xUnit project next to the app, e.g. `CSharpDay1.Tests/CSharpDay1.Tests.csproj`
   targeting `net10.0`, with a `<ProjectReference Include="../CSharpDay1/CSharpDay1.csproj" />`.
   Add a `.gitignore` covering `CSharpDay1.Tests/bin/` and `CSharpDay1.Tests/obj/` so its build
   output is not committed.
2. Point the header `test` command at the test project, keeping `--artifacts-path`, e.g.
   `dotnet test CSharpDay1.Tests/CSharpDay1.Tests.csproj --artifacts-path /tmp/dotnet-artifacts`.
   Adding the project requires a NuGet restore (network) once. After that, tests run offline.
3. Test `EmployeeService` directly (add, find by existing/missing ID, malformed input). Don't drive
   `Program.Main` through stdin. If output needs checking, redirect with `Console.SetOut` to a
   `StringWriter` inside the test.
4. Tests must not need live services, files outside the temp directory, or user input.
