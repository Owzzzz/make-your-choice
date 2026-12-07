# AGENTS.md

## Project

Make Your Choice is a Windows-only Dead by Daylight server-region selector (`net10.0-windows` WPF app) that edits the Windows hosts file, optionally enforces rules via Windows Firewall, and displays region status, latency, and Killer/Survivor queue times.

## Repository layout

- `win/` — Windows app (C# and XAML).
  - `MainWindow.xaml` / `MainWindow.xaml.cs` — main UI, region list, settings, apply/revert orchestration.
  - `MainWindow.Tray.cs` — tray icon, DBQ status polling, queue refresh, notifications.
  - `HostsFile.cs` — read/write/backup of the Make Your Choice section in the Windows hosts file.
  - `RegionCatalog.cs` — single source of truth for selectable and always-blocked regions/endpoints.
  - `DbqClient.cs` — Dead by Queue client (status + queue) and Kaery queue fallback.
  - `AwsIpRanges.cs`, `FirewallManager.cs`, `TrafficSniffer.cs`, `GameInstalls.cs` — supporting services.
  - `MakeYourChoice.csproj` — WPF + WinForms, `net10.0-windows`, self-contained single-file publish.
- `tests/MakeYourChoice.Tests/` — xUnit tests for `DbqClient`, `HostsFile`, `TrafficSniffer`, and `RegionCatalog`.
- `shared/` — files shared by build scripts.
- `VERSINF.yml` — embedded version metadata used in the UI and update checks.
- `QUEUE_SPEC.md` — full specification for the queue-times feature.

## Build and test

```powershell
dotnet build win/MakeYourChoice.csproj --nologo -v quiet
dotnet test tests/MakeYourChoice.Tests/MakeYourChoice.Tests.csproj --nologo -v quiet
```

- Requires the .NET 10 SDK (`net10.0-windows`); do not change `<TargetFramework>`.
- Running the app requires administrator rights; `dotnet build` and `dotnet test` do not.
- CI (`.github/workflows/ci.yml`) builds and tests on every PR.

## Guardrails

- Do not modify hosts-file, firewall, apply/revert, traffic-sniffer, or server-blocking behavior unless explicitly requested.
- Do not change `<TargetFramework>` in `win/MakeYourChoice.csproj`.
- Keep the fixed window size unless a UI change explicitly calls for resizing.
- Do not add secrets, tokens, or machine-specific paths to the repository.
- Prefer targeted edits matching existing code style; avoid broad refactors during feature work.

## Queue-times behavior

- Read `QUEUE_SPEC.md` before modifying DBQ/Kaery queue logic.
- Key invariants: `/regions` tries `api2` then `api`, while `/queuetime` tries `api` then `api2`; offline/unknown regions always display `—`; the tray reads the preferred row's summary without making extra requests.

## Code conventions

- Use block namespaces, `_camelCase` private fields, and `PascalCase` properties/methods.
- Dispatch UI updates to the WPF dispatcher; use `async`/`await` for background network work.
- Show user-facing dialogs via the themed `Dialogs` helper (aliased as `MessageBox` in `MainWindow`).
- Settings live in `%APPDATA%\MakeYourChoice\config.yaml`; preserve `IgnoreUnmatchedProperties` so older configs load cleanly.

## Efficiency rules

- Always use `--nologo -v quiet` on `dotnet build` and `dotnet test` so verbose logs do not fill context.
- Read specific line ranges of large files instead of reading entire 1,000+ line files when locating a single method.
- Keep responses concise; summarize diffs in brief bullet points.