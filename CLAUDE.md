---
stack: dotnet
runtime_image: mcr.microsoft.com/dotnet/sdk:10.0
# setup restores, then reverts the tracked bin/obj files that restore rewrites
setup: dotnet restore CSharpDay1/CSharpDay1.csproj && git checkout -- CSharpDay1/bin CSharpDay1/obj
# lint is expected to fail (exit non-zero) until the whitespace errors in EmployeeService.cs are fixed
lint: dotnet format CSharpDay1/CSharpDay1.csproj --verify-no-changes
# test finds no tests and exits 0; it gives no coverage until a test project exists
test: dotnet test CSharpDay1/CSharpDay1.csproj
# build and test rewrite tracked bin/obj files; run git checkout -- CSharpDay1/bin CSharpDay1/obj afterwards
build: dotnet build CSharpDay1/CSharpDay1.csproj
default_branch: main
protected_paths:
  - .github/workflows/**
  - .github/agent/**
  - CSharpDay1/bin/**
  - CSharpDay1/obj/**
  - .agent-base/**
related_repos: []
---

# CLAUDE.md

## Overview

A small C# learning project ("Day 1"). It is one console app that manages
employees in memory through a text menu: add, list, find by ID, exit.
It has no database, network calls or other outside services, and nothing is
saved between runs.

- Target framework: `net10.0` (`CSharpDay1/CSharpDay1.csproj`), with
  `ImplicitUsings` and `Nullable` turned on.
- No NuGet package references.
- No solution file. Pass the `.csproj` path to every `dotnet` command.

## Architecture

```
CSharpDay1/
  CSharpDay1.csproj    # SDK-style console app (OutputType Exe)
  Program.cs           # Entry point: interactive menu loop on Console.ReadLine
  EmployeeService.cs   # In-memory List<Employee>: AddEmployee, ShowAllEmployes, FindEmployee
  models/Employee.cs   # Plain data class (public fields)
  bin/, obj/           # Build output that was committed by mistake; see "What not to touch"
```

- `Program.Main` reads the user's choice and calls `EmployeeService`.
- `EmployeeService.AddEmployee` takes one comma-separated string,
  `ID,Name,Department,Salary`, and reads the fields with `int.Parse` and
  `double.Parse`. Bad input throws an exception; it does not return an error.
- `FindEmployee` never returns `null`. When no employee matches, it returns a
  new `Employee()` (ID `0`, empty strings). Because of this, the
  `employee != null` check in `Program.cs` is always true.
- All classes are in the global namespace. Nothing declares a `namespace`.

## Conventions

- Keep the current style: one type per file in the global namespace, Allman
  braces, 4-space indentation.
- `Employee` uses public camelCase fields (`employeeId`, `employeeName`,
  `department`, `salary`), not properties. Don't rename them as a side effect
  of an unrelated change; `Program.cs` and `EmployeeService.cs` both use them.
- The method name `ShowAllEmployes` contains a typo. It is called from
  `Program.cs`. Rename it only as a deliberate change, and update the caller
  too.
- Nullable reference types are on. Use `?` for values that can be null, as
  `Program.cs` already does with `string?` and `Employee?`.
- Lint means `dotnet format --verify-no-changes`. It currently reports
  pre-existing whitespace errors in `EmployeeService.cs` (`new List<Employee>{}`
  and `foreach(`). To fix them, run `dotnet format CSharpDay1/CSharpDay1.csproj`
  as a separate, focused change.

## What not to touch

- `.github/workflows/**` and `.github/agent/**` are managed by the external
  Task-to-PR platform. Any edit to them is flagged as drift.
- `CSharpDay1/bin/**` and `CSharpDay1/obj/**` are build artifacts that were
  committed (the repo has no `.gitignore`). Running `dotnet restore` or
  `dotnet build` in the working tree rewrites these tracked files, including
  machine-specific absolute paths in `obj/project.assets.json` and
  `*.nuget.dgspec.json`. Don't commit those changes. Run
  `git checkout -- CSharpDay1/bin CSharpDay1/obj` after building, or build in a
  scratch copy (`git archive HEAD | tar -x -C "$(mktemp -d)"`). Adding a
  `.gitignore` and removing them from the index has to be its own explicit
  task.
- `.agent-base/` is a local, untracked copy of the base checkout used by the
  agent tooling. Don't edit it or commit it.

## How to write tests

The repo has **no test project yet**. Right now
`dotnet test CSharpDay1/CSharpDay1.csproj` finds no tests and exits 0 without
running anything. To add tests:

1. Create a separate xUnit project next to the app. Don't put test packages
   in the app's `.csproj`:
   ```
   dotnet new xunit -o CSharpDay1.Tests -f net10.0
   dotnet add CSharpDay1.Tests reference CSharpDay1/CSharpDay1.csproj
   ```
   Then change the `test` command in the header above to
   `dotnet test CSharpDay1.Tests/CSharpDay1.Tests.csproj`. Also consider
   adding a `.sln` (`dotnet new sln` + `dotnet sln add ...`) so one command
   restores and tests everything.
2. Test `EmployeeService` and `Employee` directly. They are public, have no
   I/O apart from `Console.WriteLine` in `ShowAllEmployes`, and need no live
   services.
3. To test console output (`ShowAllEmployes`, or `Program.Main`), redirect
   with `Console.SetOut(new StringWriter())` and
   `Console.SetIn(new StringReader("4\n"))`. Restore the original writer and
   reader afterwards. Always end scripted `Program.Main` input with `4` (Exit),
   or the loop never ends.
4. Tests must stay hermetic: no network, files or environment-dependent
   state. `double.Parse` uses the current culture, so set
   `CultureInfo.CurrentCulture = CultureInfo.InvariantCulture` in tests that
   parse salaries with decimals.
5. Cover current behaviour explicitly, including the edge cases: a missing ID
   returns an empty `Employee`, not `null`; malformed input throws
   `FormatException` or `IndexOutOfRangeException`.
