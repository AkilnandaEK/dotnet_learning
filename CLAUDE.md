---
stack: dotnet
runtime_image: mcr.microsoft.com/dotnet/sdk:10.0
setup: dotnet restore CSharpDay1/CSharpDay1.csproj --artifacts-path /tmp/dotnet-artifacts
lint: dotnet format whitespace CSharpDay1 --folder --verify-no-changes --exclude CSharpDay1/obj CSharpDay1/bin
test: dotnet test CSharpDay1/CSharpDay1.csproj --artifacts-path /tmp/dotnet-artifacts
build: dotnet build CSharpDay1/CSharpDay1.csproj --artifacts-path /tmp/dotnet-artifacts
default_branch: main
protected_paths:
  - .github/
  - CSharpDay1/bin/
  - CSharpDay1/obj/
related_repos:
  - BalaMurugan2705/task-to-pr-workflows
---

# dotnet_learning

A C# learning repository. It holds one .NET console app, `CSharpDay1`: an interactive,
in-memory employee manager driven by a text menu.

## Stack

- C# on .NET, targeting `net10.0` (`CSharpDay1/CSharpDay1.csproj`), SDK-style project.
- `ImplicitUsings` and `Nullable` are enabled.
- No NuGet package references, no solution file, no database, no network calls.
- `.github/` holds the Task-to-PR agent workflows and `agent_tools.py` (Python). Those files
  are managed by the platform and are not part of the app.

## Architecture

```
CSharpDay1/
  Program.cs          entry point: console menu loop (add / show all / find / exit)
  EmployeeService.cs  in-memory List<Employee>; parses "ID,Name,Department,Salary" input
  models/Employee.cs  plain data class (public fields)
```

- Every type is in the global namespace (no `namespace` declarations).
- State lives only in memory for the lifetime of the process. There is no persistence.
- `EmployeeService.FindEmployee` returns `new Employee()` (never `null`) when the ID is not
  found, so the "Employee not found." branch in `Program.cs` currently can't be reached.
- `AddEmployee` uses `int.Parse`/`double.Parse` without validation, so bad input throws.

## Conventions

- Keep the existing style when editing: Allman braces, 4-space indent, a single class per file,
  and models under `models/`.
- The existing code uses public camelCase fields (`employeeId`, `employeeName`). Don't
  rename them unless the task asks for it, because `Program.cs` uses them directly.
- Use nullable annotations (`string?`) for `Console.ReadLine()` results, as `Program.cs` does.
- Use the `lint` command (`dotnet format whitespace ... --verify-no-changes`) to check
  formatting. Run `dotnet format whitespace CSharpDay1 --folder` to fix it.
  Note: `EmployeeService.cs` has existing whitespace violations, so lint currently fails on
  `main`.

## Build artifacts are committed (important)

`CSharpDay1/bin/` and `CSharpDay1/obj/` are tracked in git, and there is no `.gitignore`.
A plain `dotnet build`/`dotnet test`/`dotnet format <csproj>` rewrites those tracked files and
adds untracked ones. To avoid that:

- Always pass `--artifacts-path /tmp/dotnet-artifacts` to restore/build/test (as the header
  commands do). This sends all output outside the repo.
- Lint in `--folder` mode, which does not restore or build.
- If they do get modified, run `git checkout -- CSharpDay1/bin CSharpDay1/obj`
  and delete any new untracked files under those directories.

## What not to touch

- `.github/workflows/*` and `.github/agent/agent_tools.py`: the Task-to-PR platform manages
  these, and it flags any edit as drift.
- `CSharpDay1/bin/` and `CSharpDay1/obj/`: generated output. Never edit them by hand or
  commit rebuilt copies.
- `.agent-base/` (if present locally): a platform-provided base snapshot. It is not tracked
  and is not part of the project.

## Tests

- There is no test project yet. `dotnet test CSharpDay1/CSharpDay1.csproj` builds the app,
  runs 0 tests and exits 0.
- To add tests, create an xUnit project next to the app (for example
  `CSharpDay1.Tests/CSharpDay1.Tests.csproj` targeting `net10.0`) with a
  `<ProjectReference Include="../CSharpDay1/CSharpDay1.csproj" />`. Then point the `test`
  command in the header at the test project, keeping `--artifacts-path /tmp/dotnet-artifacts`.
  Adding packages needs network access during `setup` (NuGet restore). The tests themselves must not.
- Test `EmployeeService` directly: `AddEmployee`, `FindEmployee`. For `ShowAllEmployes`,
  capture output with `Console.SetOut(new StringWriter())`. Don't drive `Program.Main`
  through stdin, because it loops forever until it reads "4".
- Tests must run without live services: no network, no database, no real console input. All
  state is in memory, so nothing needs mocking beyond console I/O.
