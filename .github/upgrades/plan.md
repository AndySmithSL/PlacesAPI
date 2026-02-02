# .github/upgrades/plan.md

Table of Contents

- Executive Summary
- Migration Strategy
- Detailed Dependency Analysis
- Project-by-Project Plans
- Package Update Reference
- Breaking Changes Catalog
- Testing & Validation Strategy
- Risk Management
- Complexity & Effort Assessment
- Source Control Strategy
- Success Criteria

---

## 1. Executive Summary

### Selected Strategy
**All-At-Once Strategy** - All projects upgraded simultaneously in single operation.

**Rationale**:
- 1 project (small solution)
- Current target: netcoreapp2.2
- Proposed target: net10.0
- Limited project dependencies and low complexity
- Assessment indicates a small set of API compatibility issues and one recommended package upgrade

### Scope
- Projects to upgrade: `PlacesAPI\\PlacesAPI.csproj` (entire solution)
- Codebase size: ~4,146 LOC
- Expected code changes: small (approx 11+ LOC)

### Critical Findings
- API compatibility issues: binary & source incompatible APIs identified (see §Breaking Changes Catalog)
- NuGet package updates recommended: `Microsoft.VisualStudio.Web.CodeGeneration.Design` ? `10.0.2`
- Some NuGet packages are now supplied by framework references and should be removed from package references (see §Package Update Reference)

## 2. Migration Strategy

### Chosen Approach
All-At-Once Strategy (atomic upgrade of the entire solution).

**Justification**:
- Single small project; minimal inter-project dependency complexity
- Assessment shows limited API compatibility issues that can be handled in a single coordinated pass
- Test surface is small; team can validate solution after an atomic upgrade

### Key Principles for This Upgrade
- Update all project TargetFramework properties to `net10.0` in a single coordinated change
- Update package references listed in §Package Update Reference at the same time
- Remove package references that are supplied by framework references (e.g., `Microsoft.AspNetCore.App` related packages)
- Restore and build the entire solution; fix compilation errors arising from API and package changes as part of the single atomic operation
- Execute test projects (if present) after build success

### Phases (logical, not sequential tasks)
- Phase 0: Preparation: validate SDK, handle pending changes, switch to upgrade branch
- Phase 1: Atomic Upgrade: update project files + packages, restore, build and fix compile errors
- Phase 2: Test Validation: run unit & integration tests and fix failures
- Phase 3: Clean up: remove obsolete package references and update docs

## 3. Detailed Dependency Analysis

### Summary
- Solution contains a single SDK-style ASP.NET Core project: `PlacesAPI\PlacesAPI.csproj`.
- No internal project-to-project dependencies.
- No circular dependencies.

### Migration Order
Because this is an All-At-Once strategy and the solution contains a single project, all changes are applied atomically to `PlacesAPI\PlacesAPI.csproj`.

## 4. Project-by-Project Plans

### Project: `PlacesAPI\\PlacesAPI.csproj`
**Current State**: `TargetFramework = netcoreapp2.2`
**Target State**: `TargetFramework = net10.0`

**Migration Steps (high level)**:
1. Ensure .NET 10 SDK is installed and `global.json` (if present) is compatible
2. Commit any pending changes, create and switch to branch `upgrade-to-NET10`
3. Update project file `TargetFramework` element to `net10.0`
4. Update package references per §Package Update Reference
5. Remove package references that duplicate framework references (e.g., `Microsoft.AspNetCore.App` packages)
6. Restore packages and build solution to surface compilation errors
7. Fix compilation errors caused by framework or package changes (see §Breaking Changes Catalog)
8. Run tests and address failures
9. Update documentation and CI configuration if required

**Validation**:
- Solution builds with 0 errors
- All tests pass
- No package security vulnerabilities remain (see §Risk Management)

## 5. Package Update Reference

### Common Package Updates (affecting the solution)

- `Microsoft.VisualStudio.Web.CodeGeneration.Design`: 2.2.4 ? 10.0.2 (1 project)
  - Reason: Recommended upgrade for compatibility with `net10.0` code generation and scaffolding tools.

### Packages Supplied by Framework References (remove from project if present)
- `Microsoft.AspNetCore.App` (functionality included in framework refs)
- `Microsoft.AspNetCore.Cors` (functionality included in framework refs)
- `Microsoft.AspNetCore.Razor.Design` (functionality included in framework refs)

### Project-specific exceptions
- None identified.

## 6. Breaking Changes Catalog

From the assessment, the following compatibility issues were identified for `PlacesAPI` project:

### High-impact (Binary Incompatible / Source Incompatible)
- `Microsoft.AspNetCore.Mvc.CompatibilityVersion` and `CompatibilityVersion.Version_2_2`
  - Impact: `SetCompatibilityVersion(CompatibilityVersion.Version_2_2)` and `CompatibilityVersion.Version_2_2` no longer apply; compatibility settings changed in later ASP.NET Core versions.
  - Mitigation: Remove `SetCompatibilityVersion` calls. Adopt endpoint routing and ensure MVC setup follows ASP.NET Core 3.0+ patterns (services.AddControllers / services.AddControllersWithViews).

- `MvcJsonMvcBuilderExtensions.AddJsonOptions` and `MvcJsonOptions.SerializerSettings`
  - Impact: `AddJsonOptions` that accesses `MvcJsonOptions.SerializerSettings` (Newtonsoft.Json settings via `AddJsonOptions`) is binary incompatible.
  - Mitigation: Add `Microsoft.AspNetCore.Mvc.NewtonsoftJson` package and use `AddControllers().AddNewtonsoftJson(options => { options.SerializerSettings.ReferenceLoopHandling = ReferenceLoopHandling.Ignore; });` Replace `services.AddMvc().AddJsonOptions(...)` with `services.AddControllers().AddNewtonsoftJson(...)`.

- `IHostingEnvironment` ? `IWebHostEnvironment`
  - Impact: `IHostingEnvironment` is obsolete; use `IWebHostEnvironment` instead.
  - Mitigation: Update method signatures and DI usage to `IWebHostEnvironment` and related property names.

### Medium-impact (Source Incompatible)
- `WebHost` and hosting-related API changes
  - Mitigation: Update program startup to `CreateHostBuilder` pattern using `Host.CreateDefaultBuilder(args).ConfigureWebHostDefaults(webBuilder => webBuilder.UseStartup<Startup>());` and ensure `Program.Main` is updated if needed.

- `System.Net.WebRequest.Create(string)` suggestions
  - Mitigation: Prefer `HttpClient` for HTTP calls. Replace usages of `WebRequest` with `HttpClient` or `HttpClientFactory`.

### Notes
- Additional breaking changes may surface during build and test. The build step is expected to reveal the exact lines to fix.

## 7. Testing & Validation Strategy

### Scope
- Unit tests (if present)
- Integration tests (if present)
- Build verification: solution builds with 0 errors

### Steps
1. After atomic upgrade, restore packages and build the entire solution
2. Run all discovered test projects (if any) and address failures
3. Validate common runtime scenarios manually if no automated tests exist (documented in validation checklist)

### Validation Checklist
- [ ] Solution builds without errors
- [ ] No package restore errors
- [ ] All unit and integration tests pass
- [ ] No security vulnerabilities reported for NuGet packages

## 8. Risk Management

### Risk Summary
- API compatibility (Medium) — `Startup` uses legacy `SetCompatibilityVersion` and `AddJsonOptions` patterns. Mitigation: Replace with `AddControllers().AddNewtonsoftJson(...)` and remove `SetCompatibilityVersion`.
- Hosting API change (Low) — `IHostingEnvironment` obsolete. Mitigation: Replace with `IWebHostEnvironment`.
- Package changes (Low) — upgrade scaffolding package to `10.0.2` and remove framework-supplied packages.

### Contingency
- If breaking changes are larger than expected, revert branch and open smaller scoped follow-up tasks.
- For unresolved security issues, treat as separate remediation if cannot be solved in the atomic pass.

## 9. Complexity & Effort Assessment

- Overall solution complexity: Low
- Projects: 1 (Low complexity)
- Estimated LOC impact: 11+ (Low)
- Testing surface: small

## 10. Source Control Strategy

- Create branch `upgrade-to-NET10` from `master`
- Commit any pending changes before starting (assessment indicates pending changes exist)
- Perform entire atomic upgrade on `upgrade-to-NET10` as a single logical commit if possible
- Open a Pull Request with description, link to `plan.md`, and request review

## 11. Success Criteria

The upgrade is complete when:
- All projects target `net10.0`
- All package updates from §5 applied
- Solution builds without errors
- Tests pass without failures
- No remaining flagged security vulnerabilities from assessment

---

## Project-by-Project Detailed Plan (finalized)

### `PlacesAPI\\PlacesAPI.csproj` (detailed)

**Prerequisites**:
- .NET 10 SDK installed or container image available
- global.json updated if necessary to reference .NET 10
- Branch `upgrade-to-NET10` created and checked out
- Pending changes committed (or stashed per team policy)

**Project file changes**:
- Update `<TargetFramework>net10.0</TargetFramework>` in `PlacesAPI\\PlacesAPI.csproj`
- Remove PackageReferences that are now supplied by framework references (see §5)
- Update `Microsoft.VisualStudio.Web.CodeGeneration.Design` to `10.0.2`

**Code changes**:
- In `Startup.cs`:
  - Replace `services.AddMvc().SetCompatibilityVersion(CompatibilityVersion.Version_2_2).AddJsonOptions(...)` with:
    ```csharp
    services.AddControllers().AddNewtonsoftJson(options =>
    {
        options.SerializerSettings.ReferenceLoopHandling = Newtonsoft.Json.ReferenceLoopHandling.Ignore;
    });
    ```
  - Replace `IHostingEnvironment` parameter in `Configure` with `IWebHostEnvironment`
  - Remove `[Obsolete]` attribute usage around `Configure` if not needed after updating signatures
  - Replace `app.UseMvc()` with `app.UseRouting()` + `app.UseEndpoints(endpoints => { endpoints.MapControllers(); });` and ensure any middleware ordering is preserved

**Validation**:
- Build solution and fix compile errors
- Run tests and ensure pass
- Validate CORS policy still applies (`app.UseCors("AllowMyOrigin")` should remain before `UseRouting`/`UseEndpoints` where appropriate)

**Notes / TODOs**:
- Verify connection string usage: local absolute path to `.mdf` file may need to be updated for CI/production deployments. Flagged as `?? Requires validation: connection string path`.
- If any scaffolding tools are used, confirm compatibility with `Microsoft.VisualStudio.Web.CodeGeneration.Design` 10.0.2
