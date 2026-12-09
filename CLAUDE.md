---
stack: dotnet
runtime_image: mcr.microsoft.com/dotnet/sdk:10.0
setup: dotnet restore CSharpDay1/CSharpDay1.csproj
lint: dotnet format CSharpDay1/CSharpDay1.csproj --verify-no-changes --no-restore
test: dotnet build CSharpDay1/CSharpDay1.csproj --no-restore && dotnet test CSharpDay1/CSharpDay1.csproj --no-restore
build: dotnet build CSharpDay1/CSharpDay1.csproj --no-restore -c Release
default_branch: main
protected_paths:
  - .github/workflows/
  - .github/agent/
  - CSharpDay1/bin/
  - CSharpDay1/obj/
related_repos:
  - BalaMurugan2705/task-to-pr-workflows
---

# dotnet_learning

A C# learning repository. It currently holds one project, `CSharpDay1`: an
interactive console app for managing employees in memory.

## Architecture

- `CSharpDay1/CSharpDay1.csproj`: SDK-style console project (`OutputType=Exe`)
  that targets `net10.0`, with `ImplicitUsings` and `Nullable` enabled. It has
  no NuGet dependencies.
- `CSharpDay1/Program.cs`: entry point (`Program.Main`). Runs a menu loop on
  stdin/stdout (add, list, find, exit) and calls `EmployeeService`.
- `CSharpDay1/EmployeeService.cs`: keeps employees in an in-memory
  `List<Employee>`. `AddEmployee` parses a `ID,Name,Department,Salary` CSV
  string. Nothing is saved: there is no database, file I/O or network.
- `CSharpDay1/models/Employee.cs`: plain data class with public fields.
- No solution (`.sln`) file exists. Always pass the `.csproj` path to `dotnet`
  commands.
- `.github/workflows/agent-*.yml` and `.github/agent/agent_tools.py` belong to
  the external Task-to-PR automation, not to the app.

## Conventions

- Types sit in the global namespace (no `namespace` declarations). Match this
  in new files unless a task asks you to add namespaces.
- `models/` holds data classes. Services sit at the project root.
- Existing members use camelCase public fields (`employeeId`, `employeeName`)
  and one misspelled method (`ShowAllEmployes`). Don't rename them unless the
  task asks, because `Program.cs` depends on these names.
- Nullable reference types are on. Annotate nullable values (`string?`,
  `Employee?`).
- Formatting follows the `dotnet format` defaults. The `lint` command checks
  this. Note: the current `EmployeeService.cs` already fails the check (4
  whitespace errors), so expect `lint` to fail until it is fixed.

## What not to touch

- `.github/workflows/` and `.github/agent/`: owned by the Task-to-PR platform.
  Edits are flagged as drift.
- `CSharpDay1/bin/` and `CSharpDay1/obj/`: build output that was committed by
  mistake. Any local build rewrites these files. Don't include those changes in
  a PR. Revert them with `git checkout -- CSharpDay1/bin CSharpDay1/obj`, or
  build in a scratch copy.
- `.agent-base/`: untracked snapshot created by the automation runner. Leave it
  alone.

## How to write tests

- The repo has no test project yet, so `dotnet test` on the app project runs
  nothing and exits 0. For now the `test` command only proves the code
  compiles.
- To add tests, create a separate xUnit project (for example
  `CSharpDay1.Tests/`, made with `dotnet new xunit`) that targets `net10.0`
  and references `../CSharpDay1/CSharpDay1.csproj`. Then point the `test`
  command at that project.
- Test `EmployeeService` and `Employee` directly. Don't drive `Program.Main`
  through the console. If you need to check console output, redirect it with
  `Console.SetOut` / `Console.SetIn` to a `StringWriter` / `StringReader`.
- Tests must run offline with no live services. The app has no external
  dependencies, so no mocks or containers are needed.
