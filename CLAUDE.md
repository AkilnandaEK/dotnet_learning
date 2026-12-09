---
stack: dotnet
language: csharp
runtime_image: mcr.microsoft.com/dotnet/sdk:10.0
setup: dotnet restore CSharpDay1/CSharpDay1.csproj --artifacts-path /tmp/dotnet_learning-artifacts
lint: dotnet format whitespace --folder CSharpDay1 --exclude CSharpDay1/bin CSharpDay1/obj --verify-no-changes
test: dotnet test CSharpDay1/CSharpDay1.csproj --artifacts-path /tmp/dotnet_learning-artifacts
build: dotnet build CSharpDay1/CSharpDay1.csproj --artifacts-path /tmp/dotnet_learning-artifacts
default_branch: main
protected_paths:
  - .github/
  - CSharpDay1/bin/
  - CSharpDay1/obj/
  - "*.csproj"
related_repos:
  - BalaMurugan2705/task-to-pr-workflows
---

# dotnet_learning

A small C# learning project: a console "Employee Management" app that keeps
employees in memory. No database, network, or other live services are used.

## Architecture

- `CSharpDay1/CSharpDay1.csproj`: the only project. SDK-style, `OutputType=Exe`,
  `TargetFramework=net10.0`, `ImplicitUsings` and `Nullable` are enabled. There is no
  `.sln` file and no `global.json`, so any installed SDK that supports net10.0 will build it.
- `CSharpDay1/Program.cs`: the entry point (`Program.Main`). It shows a console menu loop
  (add, list, find, exit) and reads its input from `Console.ReadLine()`.
- `CSharpDay1/EmployeeService.cs`: keeps the in-memory `List<Employee>`. `AddEmployee`
  parses a comma-separated `ID,Name,Department,Salary` string. `ShowAllEmployes` writes
  employees to the console. `FindEmployee` returns a matching employee, or a new
  default `Employee` when there is no match. It never returns `null`, so the
  "Employee not found." branch in `Program.cs` never runs.
- `CSharpDay1/models/Employee.cs`: a plain data class with public fields.
- All types are in the global namespace (there are no `namespace` declarations).
- `.github/`: the Task-to-PR platform's agent workflows and `agent/agent_tools.py`. The
  platform manages these files; it is not application code.

## Conventions

- C#, 4-space indentation, Allman braces (as in the existing files).
- The existing code uses camelCase public fields on `Employee` and the method name
  `ShowAllEmployes`, which is misspelled. Don't rename them as a side effect of unrelated work.
- Keep `Nullable` enabled and avoid adding new nullable warnings.
- Run the `build` command with `--artifacts-path` (see the header). Without it, `dotnet`
  writes into the committed `CSharpDay1/bin` and `CSharpDay1/obj` folders and changes
  tracked files. `dotnet format` without `--folder` also runs a design-time build that
  rewrites tracked files in `obj/`.
- Known lint state (as of onboarding): `EmployeeService.cs` has 4 pre-existing
  whitespace issues (lines 3, 18 and 26), so the `lint` command exits non-zero until
  they are fixed.

## What not to touch

- `CSharpDay1/bin/` and `CSharpDay1/obj/` hold build output that was committed by
  mistake. Don't edit or regenerate them in feature work. Removing them (and adding a
  `.gitignore`) should be a separate, deliberate change.
- `.github/workflows/*` and `.github/agent/agent_tools.py` belong to the Task-to-PR
  platform ("Edits are flagged as drift"). Don't modify them.
- `*.csproj`: don't change the target framework or package references unless the task
  asks for it.

## How to write tests

- There is no test project yet. Right now `dotnet test` on the app project restores and
  builds, then exits 0 without running any tests.
- To add tests, create a sibling xUnit project (for example `CSharpDay1.Tests/` with
  `net10.0`) that references `../CSharpDay1/CSharpDay1.csproj`. Then point the `test`
  command in the header at the test project, and keep `--artifacts-path`.
- Test `EmployeeService` directly: `AddEmployee` then `FindEmployee`, and parsing edge
  cases such as malformed input or a non-numeric salary. Avoid driving `Program.Main`
  through `Console`. If console output must be checked, swap it with `Console.SetOut`
  and a `StringWriter`.
- Tests must not need live services, network access, or interactive input. Everything
  here is in-memory.
- Run them with: `dotnet test <test-project> --artifacts-path /tmp/dotnet_learning-artifacts`.
