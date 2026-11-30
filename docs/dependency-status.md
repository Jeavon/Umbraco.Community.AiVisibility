# Dependency status

When you `dotnet add package Umbraco.Community.AiVisibility` and build, you may see vulnerability and obsolete-API warnings. This doc explains what they are, why we ship with them, and when we expect them to be resolved.

## Extraction dependencies

The Markdown pipeline depends on these packages directly (as of v1.4.0). They flow to your site as package dependencies, so an adopter `IMarkdownContentExtractor` or `IContentRegionSelector` that uses them compiles against these versions or newer:

| Package | Version | Used for |
|---|---|---|
| `ReverseMarkdown` | 6.3.0 | HTML → Markdown conversion |
| `AngleSharp` | 1.5.2 | HTML parsing and region selection (ReverseMarkdown 6.3.0 requires 1.5.2 or newer) |
| `SmartReader` | 0.11.0 | Readability-style fallback when no content region matches |

## Vulnerability warnings (NU1902 / NU1903)

As of v1.4.0 the package declares the Umbraco dependency range `[17.3.2, 18.0.0)` and is compiled against Umbraco 17.3.2, so it installs on any 17.x site from 17.3.2. The `< 18.0.0` cap is there because Umbraco 18 removed APIs the package uses (see [Obsolete API warnings](#obsolete-api-warnings-cs0618)); Umbraco 18 support is planned for 1.5.0. Packages 1.3.0 and earlier declare no upper bound but support Umbraco 17 only.

Restoring against the 17.3.2 floor reports the advisories below. All come from packages that Umbraco itself pulls in transitively, not from the package's own direct dependencies (ReverseMarkdown, AngleSharp, SmartReader). **They are suppressed in the package's own build only**, one `NuGetAuditSuppress` entry per advisory in [`AiVisibility.AuditSuppressions.props`](../AiVisibility.AuditSuppressions.props); nothing is suppressed in your site. Your site resolves Umbraco's dependency tree at the Umbraco version you install, and Umbraco 17.8.2 or later carries patched versions, so on a current 17.x site your restore does not report them.

| Severity | Code | Package + version (at Umbraco 17.3.2) | Advisories | Status |
|---|---|---|---|---|
| Moderate | NU1902 | `MailKit` 4.15.1 | [GHSA-9j88-vvj5-vhgr](https://github.com/advisories/GHSA-9j88-vvj5-vhgr) | Pulled in by Umbraco's email infrastructure. Fixed in Umbraco 17.8.2's graph. |
| High + moderate | NU1903 / NU1902 | `MessagePack` 3.1.4 | 13 advisories, e.g. [GHSA-382j-8mxh-c7x2](https://github.com/advisories/GHSA-382j-8mxh-c7x2), [GHSA-2f33-pr97-265q](https://github.com/advisories/GHSA-2f33-pr97-265q) | Pulled in by Umbraco's dependency tree. Fixed in Umbraco 17.8.2's graph. |
| High + moderate | NU1903 / NU1902 | `System.Security.Cryptography.Pkcs` 10.0.0 | [GHSA-846f-f764-76mx](https://github.com/advisories/GHSA-846f-f764-76mx), [GHSA-2fmv-rv2c-59x7](https://github.com/advisories/GHSA-2fmv-rv2c-59x7) | Pulled in by Umbraco's dependency tree. Fixed in Umbraco 17.8.2's graph. |
| High | NU1903 | `System.Security.Cryptography.Xml` 8.0.0 | 12 advisories, e.g. [GHSA-37gx-xxp4-5rgx](https://github.com/advisories/GHSA-37gx-xxp4-5rgx), [GHSA-w3x6-4m5h-cxqf](https://github.com/advisories/GHSA-w3x6-4m5h-cxqf) | Pulled in by Umbraco's security infrastructure. Fixed in Umbraco 17.8.2's graph. |
| High | NU1903 | `Microsoft.OpenApi` 2.4.1 | [GHSA-v5pm-xwqc-g5wc](https://github.com/advisories/GHSA-v5pm-xwqc-g5wc) | Pulled in by Umbraco's dependency tree. Fixed in Umbraco 17.8.2's graph. |

The suppression file also lists `MimeKit` ([GHSA-g7hc-96xr-gvvx](https://github.com/advisories/GHSA-g7hc-96xr-gvvx)) and `Microsoft.Build.Tasks.Core` ([GHSA-h4j7-5rxr-p4wc](https://github.com/advisories/GHSA-h4j7-5rxr-p4wc)). These come from the shared Core project's Umbraco 13 build target, which is not part of the v17 package.

### What you can do

- **Run a current Umbraco 17.x patch.** It is the host site's Umbraco version, not the package's floor, that decides which versions of these packages your site uses. Umbraco 17.8.2 or later clears all of the above.
- **If your site is pinned below 17.8.2** and your security policy requires zero NU1903 warnings, upgrade Umbraco rather than suppressing the warnings; they are surfacing real advisories in the underlying libraries. If you must suppress, use `NuGetAuditSuppress` per advisory rather than a blanket `<NoWarn>NU1902;NU1903</NoWarn>`, so a new advisory still shows.
- **Each release is checked for any NEW NU1902 / NU1903 beyond these.** Releases are cut manually (the package has no CI pipeline), so this is a manual pre-ship check: the suppression list is re-derived from a fresh restore and only the advisories listed above are suppressed.

## Obsolete API warnings (CS0618)

Eleven `CS0618` warning sites appear on a Release build of the package (as of v1.3.0), indicating Umbraco APIs scheduled for removal in v18 (or v19). These are opt-in deprecations on Umbraco's side — the APIs still work fine on 17.x; they'll only become hard errors when the corresponding Umbraco major lands.

The package will migrate these in lockstep with the Umbraco floor bump (a v18 floor bump arrives with a single sweep of all v18-removal sites).

### Sites slated for v18 migration

Paths starting `Core/` are in the shared `Umbraco.Community.AiVisibility.Core` project (compiled into the package DLL); the rest are in the `Umbraco.Community.AiVisibility` project.

| Obsolete API | Where it's used in the package | Replacement we'll move to |
|---|---|---|
| `ILocalizationService` | `Core/LlmsTxt/HostnameRootResolver.cs` (3 sites: two references to the `ILocalizationService` type plus one `GetDefaultLanguageIsoCode()` call) | `ILanguageService` + `IDictionaryItemService` |
| `IDomainService.GetAll(bool)` | `Core/LlmsTxt/HostnameRootResolver.cs`, `Core/LlmsTxt/HreflangVariantsResolver.cs` (CS0618 warning sites). Also pragma-suppressed at `Robots/RobotsAuditHealthCheck.cs`, `Core/Robots/StartupRobotsAuditRunner.cs`, `Telemetry/RobotsAuditRefreshJob.cs` (`#pragma warning disable CS0618` — same v18 migration scope, just absent from the build-warning count). | `IDomainService.GetAllAsync(...)` |
| `IDataTypeService.GetDataType(int)` | `Core/Persistence/Migrations/CreateAiVisibilitySettingsDoctype.cs` (3 sites) | `IDataTypeService.GetAsync(...)` |
| `IContentTypeBaseService<IContentType>.Save(IContentType?, int)` | `Core/Persistence/Migrations/CreateAiVisibilitySettingsDoctype.cs` (2 sites). Also pragma-suppressed at `Core/Persistence/Migrations/MoveExclusionGroupIntoTab_1_3.cs` (1 site — same v18 migration scope, absent from the build-warning count). | The "respective Create or Update" replacement (verified at v18 release time) |

### Sites slated for v19 migration

| Obsolete API | Where it's used in the package | Replacement we'll move to |
|---|---|---|
| `IContentService.GetPagedChildren(int, long, int, out long, IQuery<IContent>?, Ordering?)` | `Backoffice/SettingsManagementApiController.cs` | The all-parameters overload |

### What you can do

- **Nothing required for v17.x adopters** — the warnings are benign on 17.x.
- **If you fork the package** and want to migrate ahead of the upstream cadence, the table above pinpoints every call site. PRs welcome.
- **CS0618 warnings are not treated as build errors** — they're expected, and failing the build on them would block legitimate Umbraco-side deprecation rollouts. They'll escalate to compile errors automatically when the Umbraco floor bumps to v18.

## v13 lite SKU (`Umbraco.Community.AiVisibility.V13`)

The warnings above are the **v17 / .NET 10** set, and only the v17 package is re-checked at each release. The v13 lite package is **frozen at 1.2.x** — it receives no further releases, so its dependency set is not re-checked or updated, and it is unsupported from December 2026 (Umbraco 13 end of support). See [`v13-support.md`](v13-support.md).

As of its last release, the v13 line required **Umbraco 13.15.0+**; because that dependency is a minimum floor, an up-to-date Umbraco 13 site resolves forward to the latest 13.x patch. Its transitive warnings (`MailKit` / `MimeKit` NU1902, a build-time `Microsoft.Build.Tasks.Core` NU1903, and an Umbraco 13.x advisory, [GHSA-54mj-vcvj-q3v5](https://github.com/advisories/GHSA-54mj-vcvj-q3v5), at the 13.15.0 floor) came from Umbraco's own dependency tree and the build tooling.

## See also

- [`README.md`](../README.md) § Compatibility — pinned Umbraco floor + .NET version.
- [`v13-support.md`](v13-support.md) — v13 vs v17 capability matrix + support window.
