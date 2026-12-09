---
stack: dotnet
runtime_image: mcr.microsoft.com/dotnet/sdk:10.0
setup: dotnet restore CSharpDay1/CSharpDay1.csproj
lint: dotnet format CSharpDay1/CSharpDay1.csproj --verify-no-changes --no-restore
test: dotnet test CSharpDay1/CSharpDay1.csproj --no-restore
build: dotnet build CSharpDay1/CSharpDay1.csproj --no-restore
default_branch: main
protected_paths:
  - .github/workflows/
  - .github/agent/
  - CSharpDay1/bin/
  - CSharpDay1/obj/
related_repos:
  - BalaMurugan2705/task-to-pr-workflows
---

# CLAUDE.md

## Overview

A small C# learning repository. It holds one .NET console app, `CSharpDay1`.
The app is an interactive, in-memory employee manager driven by a text menu
(add, list, find by ID, exit). It has no database, network calls or external
services, and it pulls in no NuGet packages.

- Target framework: `net10.0` (`ImplicitUsings` and `Nullable` are enabled).
- No solution (`.sln`) file. Point every `dotnet` command at
  `CSharpDay1/CSharpDay1.csproj`.
- No test project yet. Until you add one, `dotnet test` on the app project does
  nothing and exits 0.

## Architecture

```
CSharpDay1/
  CSharpDay1.csproj     SDK-style console project (OutputType Exe)
  Program.cs            Entry point: menu loop that reads from Console.ReadLine
  EmployeeService.cs    In-memory store: AddEmployee (parses "ID,Name,Department,Salary"),
                        ShowAllEmployes, FindEmployee
  models/Employee.cs    Plain data class (public fields)
```

- All types are in the global namespace (no `namespace` declarations).
- `EmployeeService` keeps its state in a private `List<Employee>`, so nothing
  is persisted between runs.
- `Program.Main` is the only place that does console input. `EmployeeService`
  writes to the console only in `ShowAllEmployes`.

## Conventions

- Match the existing style: 4-space indentation, Allman braces, one public type
  per file. Model classes go in `models/`.
- Keep nullable annotations accurate. Nullable warnings should stay at zero
  (the build currently reports 0 warnings).
- Format with `dotnet format CSharpDay1/CSharpDay1.csproj`. Note:
  `EmployeeService.cs` already fails `--verify-no-changes` with whitespace
  issues (lines 3, 18 and 26). Fix these only in a change that is about
  formatting.
- Keep public names exactly as they are (`ShowAllEmployes` and the camelCase
  public fields on `Employee`), unless the task is to rename them.
  `Program.cs` depends on them.

## What not to touch

- `.github/workflows/` and `.github/agent/`: these are managed by the
  Task-to-PR platform (`BalaMurugan2705/task-to-pr-workflows`), and any edit is
  flagged as drift.
- `CSharpDay1/bin/` and `CSharpDay1/obj/`: build output that was committed by
  mistake. Running `dotnet build` or `dotnet restore` in place rewrites these
  tracked files. Do not commit the regenerated output. Restore it with
  `git checkout -- CSharpDay1/bin CSharpDay1/obj`, or build in a copy of the
  repo. Untracking these folders and adding a `.gitignore` is a separate task.

## How to write tests

- Add an xUnit project next to the app, for example
  `CSharpDay1.Tests/CSharpDay1.Tests.csproj`
  (`dotnet new xunit -o CSharpDay1.Tests -f net10.0`), and give it a
  `<ProjectReference Include="../CSharpDay1/CSharpDay1.csproj" />`. When you
  add it, change the `test` command in the header to point at the test
  project, or add a `.sln` that includes both projects.
- Tests must run without live services. Everything here is in-memory, so test
  `EmployeeService` and `Employee` directly. Don't drive `Program.Main`, because
  it blocks on `Console.ReadLine`. If you need to cover console output, redirect
  it with `Console.SetOut(new StringWriter())` and restore it afterwards.
- Behaviours worth pinning down:
  - `AddEmployee` throws `FormatException` or `IndexOutOfRangeException` on
    malformed input.
  - `FindEmployee` returns a default `Employee` (ID 0) instead of `null` when
    nothing matches. Because of that, the "Employee not found." branch in
    `Program.cs` never runs.
