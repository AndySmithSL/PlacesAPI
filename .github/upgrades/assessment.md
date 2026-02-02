# Projects and dependencies analysis

This document provides a comprehensive overview of the projects and their dependencies in the context of upgrading to .NETCoreApp,Version=v10.0.

## Table of Contents

- [Executive Summary](#executive-Summary)
  - [Highlevel Metrics](#highlevel-metrics)
  - [Projects Compatibility](#projects-compatibility)
  - [Package Compatibility](#package-compatibility)
  - [API Compatibility](#api-compatibility)
- [Aggregate NuGet packages details](#aggregate-nuget-packages-details)
- [Top API Migration Challenges](#top-api-migration-challenges)
  - [Technologies and Features](#technologies-and-features)
  - [Most Frequent API Issues](#most-frequent-api-issues)
- [Projects Relationship Graph](#projects-relationship-graph)
- [Project Details](#project-details)

  - [PlacesAPI\PlacesAPI.csproj](#placesapiplacesapicsproj)


## Executive Summary

### Highlevel Metrics

| Metric | Count | Status |
| :--- | :---: | :--- |
| Total Projects | 1 | All require upgrade |
| Total NuGet Packages | 5 | 1 need upgrade |
| Total Code Files | 87 |  |
| Total Code Files with Incidents | 4 |  |
| Total Lines of Code | 4146 |  |
| Total Number of Issues | 18 |  |
| Estimated LOC to modify | 11+ | at least 0.3% of codebase |

### Projects Compatibility

| Project | Target Framework | Difficulty | Package Issues | API Issues | Est. LOC Impact | Description |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| [PlacesAPI\PlacesAPI.csproj](#placesapiplacesapicsproj) | netcoreapp2.2 | 🟢 Low | 6 | 11 | 11+ | AspNetCore, Sdk Style = True |

### Package Compatibility

| Status | Count | Percentage |
| :--- | :---: | :---: |
| ✅ Compatible | 4 | 80.0% |
| ⚠️ Incompatible | 0 | 0.0% |
| 🔄 Upgrade Recommended | 1 | 20.0% |
| ***Total NuGet Packages*** | ***5*** | ***100%*** |

### API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 3 | High - Require code changes |
| 🟡 Source Incompatible | 8 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 4120 |  |
| ***Total APIs Analyzed*** | ***4131*** |  |

## Aggregate NuGet packages details

| Package | Current Version | Suggested Version | Projects | Description |
| :--- | :---: | :---: | :--- | :--- |
| Microsoft.AspNetCore.App |  |  | [PlacesAPI.csproj](#placesapiplacesapicsproj) | NuGet package functionality is included with framework reference |
| Microsoft.AspNetCore.Cors | 2.2.0 |  | [PlacesAPI.csproj](#placesapiplacesapicsproj) | NuGet package functionality is included with framework reference |
| Microsoft.AspNetCore.Razor.Design | 2.2.0 |  | [PlacesAPI.csproj](#placesapiplacesapicsproj) | NuGet package functionality is included with framework reference |
| Microsoft.NETCore.App |  |  | [PlacesAPI.csproj](#placesapiplacesapicsproj) | ✅Compatible |
| Microsoft.VisualStudio.Web.CodeGeneration.Design | 2.2.4 | 10.0.2 | [PlacesAPI.csproj](#placesapiplacesapicsproj) | NuGet package upgrade is recommended |

## Top API Migration Challenges

### Technologies and Features

| Technology | Issues | Percentage | Migration Path |
| :--- | :---: | :---: | :--- |

### Most Frequent API Issues

| API | Count | Percentage | Category |
| :--- | :---: | :---: | :--- |
| T:Microsoft.AspNetCore.Mvc.CompatibilityVersion | 2 | 18.2% | Source Incompatible |
| M:System.Net.WebRequest.Create(System.String) | 1 | 9.1% | Source Incompatible |
| T:Microsoft.AspNetCore.WebHost | 1 | 9.1% | Source Incompatible |
| T:Microsoft.AspNetCore.Hosting.IWebHost | 1 | 9.1% | Source Incompatible |
| T:Microsoft.AspNetCore.Hosting.IHostingEnvironment | 1 | 9.1% | Source Incompatible |
| P:Microsoft.AspNetCore.Mvc.MvcJsonOptions.SerializerSettings | 1 | 9.1% | Binary Incompatible |
| F:Microsoft.AspNetCore.Mvc.CompatibilityVersion.Version_2_2 | 1 | 9.1% | Source Incompatible |
| M:Microsoft.Extensions.DependencyInjection.MvcCoreMvcBuilderExtensions.SetCompatibilityVersion(Microsoft.Extensions.DependencyInjection.IMvcBuilder,Microsoft.AspNetCore.Mvc.CompatibilityVersion) | 1 | 9.1% | Source Incompatible |
| T:Microsoft.Extensions.DependencyInjection.MvcJsonMvcBuilderExtensions | 1 | 9.1% | Binary Incompatible |
| M:Microsoft.Extensions.DependencyInjection.MvcJsonMvcBuilderExtensions.AddJsonOptions(Microsoft.Extensions.DependencyInjection.IMvcBuilder,System.Action{Microsoft.AspNetCore.Mvc.MvcJsonOptions}) | 1 | 9.1% | Binary Incompatible |

## Projects Relationship Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart LR
    P1["<b>📦&nbsp;PlacesAPI.csproj</b><br/><small>netcoreapp2.2</small>"]
    click P1 "#placesapiplacesapicsproj"

```

## Project Details

<a id="placesapiplacesapicsproj"></a>
### PlacesAPI\PlacesAPI.csproj

#### Project Info

- **Current Target Framework:** netcoreapp2.2
- **Proposed Target Framework:** net10.0
- **SDK-style**: True
- **Project Kind:** AspNetCore
- **Dependencies**: 0
- **Dependants**: 0
- **Number of Files**: 89
- **Number of Files with Incidents**: 4
- **Lines of Code**: 4146
- **Estimated LOC to modify**: 11+ (at least 0.3% of the project)

#### Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph current["PlacesAPI.csproj"]
        MAIN["<b>📦&nbsp;PlacesAPI.csproj</b><br/><small>netcoreapp2.2</small>"]
        click MAIN "#placesapiplacesapicsproj"
    end

```

### API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 3 | High - Require code changes |
| 🟡 Source Incompatible | 8 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 4120 |  |
| ***Total APIs Analyzed*** | ***4131*** |  |

