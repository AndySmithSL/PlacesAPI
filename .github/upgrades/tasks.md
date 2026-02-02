# PlacesAPI .NET 10 Upgrade Tasks

## Overview

Upgrade the single-project solution `PlacesAPI` from `netcoreapp2.2` to `net10.0` using an atomic all-at-once approach: update project files and packages, restore and build, then run tests and finalize with a single commit. Tasks follow the plan's prerequisites → atomic upgrade → testing → final commit sequence.

**Progress**: 2/4 tasks complete (50%) ![50%](https://progress-bar.xyz/50)

---

## Tasks

### [✓] TASK-001: Verify prerequisites *(Completed: 2026-02-02 11:18)*
**References**: Plan §1 Executive Summary, Plan §2 Migration Strategy, Plan §11 Project-by-Project Detailed Plan (Prerequisites)

- [✓] (1) Verify .NET 10 SDK (dotnet) is installed and accessible per Plan §Prerequisites
- [✓] (2) Runtime/SDK version meets minimum requirements (**Verify**)
- [✓] (3) If `global.json` exists, verify it is compatible with .NET 10 per Plan §Prerequisites
- [✓] (4) Verify required tooling (dotnet CLI, any codegen tools referenced) installed per Plan §Prerequisites (**Verify**)

### [✓] TASK-002: Atomic framework and package upgrade with compilation fixes *(Completed: 2026-02-02 11:28)*
**References**: Plan §2 Migration Strategy, Plan §4 Project-by-Project Plans, Plan §5 Package Update Reference, Plan §6 Breaking Changes Catalog

- [✓] (1) Update `<TargetFramework>` to `net10.0` in `PlacesAPI\PlacesAPI.csproj` per Plan §Project-by-Project Plans
- [✓] (2) Remove package references that are now supplied by framework references and update packages per Plan §Package Update Reference (notably update `Microsoft.VisualStudio.Web.CodeGeneration.Design` → `10.0.2`) 
- [✓] (3) Restore all dependencies (dotnet restore) per Plan §Migration Strategy
- [✓] (4) Build solution and fix all compilation errors identified (apply fixes per Plan §Breaking Changes Catalog: MVC compatibility removal, AddNewtonsoftJson migration, `IWebHostEnvironment` updates, routing changes, replace WebRequest usage where required)
- [✓] (5) Solution builds with 0 errors (**Verify**)

### [ ] TASK-003: Run full test suite and validate upgrade
**References**: Plan §7 Testing & Validation Strategy, Plan §6 Breaking Changes Catalog

- [ ] (1) Run all test projects present in the repository per Plan §Testing & Validation Strategy
- [ ] (2) Fix any test failures (reference Plan §Breaking Changes Catalog for common mitigations)
- [ ] (3) Re-run tests after fixes
- [ ] (4) All tests pass with 0 failures (**Verify**)

### [▶] TASK-004: Final commit
**References**: Plan §10 Source Control Strategy

- [ ] (1) Commit all remaining changes with message: "TASK-004: Complete upgrade to net10.0 and apply package updates"



