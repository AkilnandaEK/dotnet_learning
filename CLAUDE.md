---
stack: dotnet
runtime_image: mcr.microsoft.com/dotnet/sdk:10.0
setup: dotnet restore CSharpDay1/CSharpDay1.csproj -p:UseArtifactsOutput=true -p:ArtifactsPath=/tmp/dotnet-learning-artifacts
lint: UseArtifactsOutput=true ArtifactsPath=/tmp/dotnet-learning-artifacts dotnet format CSharpDay1/CSharpDay1.csproj --verify-no-changes --no-restore
test: dotnet test CSharpDay1/CSharpDay1.csproj --no-restore -p:UseArtifactsOutput=true -p:ArtifactsPath=/tmp/dotnet-learning-artifacts
build: dotnet build CSharpDay1/CSharpDay1.csproj --no-restore -p:UseArtifactsOutput=true -p:ArtifactsPath=/tmp/dotnet-learning-artifacts
default_branch: main
protected_paths:
  - .github/
  - CSharpDay1/bin/
  - CSharpDay1/obj/
  - CSharpDay1/CSharpDay1.csproj
related_repos: []
---

# dotnet_learning

A C# learning repository. It currently contains one project, `CSharpDay1`: an interactive
console app for managing employees in memory.

## Stack

- C# on .NET, `TargetFramework` `net10.0`, with `ImplicitUsings` and `Nullable` enabled
  (`CSharpDay1/CSharpDay1.csproj`).
- No NuGet package references, no solution file, no test project and no `.editorconfig`.
- Use .NET SDK 10 or later. SDK 11 builds the project too, but running it needs the .NET 10 runtime.

## Architecture

```
CSharpDay1/
  Program.cs          Console menu loop (Main): add / show all / find / exit, reads from stdin
  EmployeeService.cs  In-memory store (List<Employee>) with AddEmployee, ShowAllEmployes, FindEmployee
  models/Employee.cs  Plain data class: employeeId, employeeName, department, salary (public fields)
  bin/, obj/          Build output that was committed to git (see "What not to touch")
```

- Everything is in the global namespace. There is no persistence, DI or configuration.
- `EmployeeService.AddEmployee` parses a CSV string `ID,Name,Department,Salary` using
  `int.Parse`/`double.Parse`. Bad input throws an exception and nothing catches it.
- `EmployeeService.FindEmployee` returns `new Employee()` (never `null`) when no match exists,
  so the "Employee not found." branch in `Program.cs` never runs. This is a known behaviour,
  not something to change as a side effect of another task.

## Conventions

- Match the style of the surrounding code: Allman braces, 4-space indent, one class per file,
  models under `CSharpDay1/models/`.
- Existing members use camelCase public fields (`employeeId`) and one misspelled method name
  (`ShowAllEmployes`). Don't rename them unless the task asks for it, because renames break callers.
- Keep nullable annotations accurate (`string?` for `Console.ReadLine()` results).
- Read input with the `TryParse` methods where you can, as `Program.cs` already does for the ID lookup.

## Commands

All commands send build output to `/tmp/dotnet-learning-artifacts` (`UseArtifactsOutput`), so
they never change the `bin/` and `obj/` folders that are tracked in git. `dotnet format` does
not accept `-p:` properties, so the lint command sets the same two values as environment
variables instead. MSBuild reads environment variables as properties.

- Setup: `dotnet restore ...` (see header). Needs network access to NuGet only when packages are added.
- Lint: `dotnet format ... --verify-no-changes`. **It fails on the current `main`.** There are 4
  whitespace errors in `CSharpDay1/EmployeeService.cs` (`new List<Employee>{}`, `foreach(`).
  Run `dotnet format CSharpDay1/CSharpDay1.csproj whitespace` to fix them in a separate change.
- Build: `dotnet build ...`.
- Test: `dotnet test ...`. There are no tests yet, so this only builds and exits with 0.
- Run the app: `dotnet run --project CSharpDay1` (interactive; reads stdin).

## What not to touch

- `CSharpDay1/bin/` and `CSharpDay1/obj/`: compiled output committed by accident. Do not edit
  them by hand and do not commit rebuilt copies. Use the artifacts-path commands above.
  Removing them from git (and adding a `.gitignore`) should be its own task.
- `.github/`: the agent workflows and `.github/agent/agent_tools.py`. Do not change them unless the task is about CI.
- `CSharpDay1/CSharpDay1.csproj`: don't change the target framework or project settings unless
  the task asks for it.

## How to write tests

There is no test project yet. Add one like this:

1. `dotnet new xunit -o CSharpDay1.Tests` and
   `dotnet add CSharpDay1.Tests reference CSharpDay1/CSharpDay1.csproj`. Set the test project's
   `TargetFramework` to `net10.0` as well.
2. Test `EmployeeService` and `Employee` directly. Don't drive `Program.Main` through the console.
   If you must check console output, redirect it with `Console.SetOut(new StringWriter())` and
   restore it afterwards.
3. Tests must not need live services, network, files outside the temp folder, or interactive stdin.
4. Once the test project exists, change the `test` command in the header to point at
   `CSharpDay1.Tests/CSharpDay1.Tests.csproj` (or a new `.sln` that contains both projects).
   Also run the `setup` command on it, because restoring xunit needs NuGet access.
