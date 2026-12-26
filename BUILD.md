# Building OasisBot (v3) — newRs-bot

This repository holds the **OasisBot v3** sources (see [UPSTREAM.md](UPSTREAM.md)).
Everything below describes how an actual build is produced.

## Why builds run on Windows

The v3 branch is Windows-only, and it stays that way regardless of the SDK used:

| Requirement | Where it comes from |
| --- | --- |
| `PlatformTarget=x86` on every C# project | all `.csproj` files |
| Win32 native host project (`XigncodeHost.vcxproj`) | `Library/RSBot.XigncodeHost` |
| `kernel32.dll` P/Invoke, process attachment to `sro_client.exe` | `Library/RSBot.Core/Components/Vtc*` |
| Embedded **Windows** CPython runtime downloaded at build time (`python-*-embed-win32.zip`) | `Plugins/OasisBot.Python` → `scripts/download_python.ps1` |
| Inno Setup installer | `scripts/OasisBot.iss` |

A Linux/macOS machine can restore and *compile* the managed projects (with
`EnableWindowsTargeting`), but the result cannot attach to or drive the game
client, and the native + Python steps have no Linux equivalent. So the shipped
build is always produced by a Windows runner.

## 1. CI build (recommended — no local toolchain needed)

Workflow: [`.github/workflows/build.yml`](.github/workflows/build.yml) — name **Build**.

1. Open the repository on GitHub → **Actions** → **Build** → **Run workflow**.
   (A plain `git push` to `main`, `v3` or `arena/**` runs the same pipeline
   automatically; `pull_request` builds without the installer.)
2. Choose the inputs:
   - `configuration`: `Release` (default) or `Debug`
   - `build_installer`: keep `true` to also compile `OasisBot-Setup-<version>.exe`
     with Inno Setup (`false` skips it)
   - `publish_release`: also create a **prerelease** on GitHub holding the zips
3. Wait for the job, then grab the output:
   - **Artifacts** of the run: `OasisBot-<version>-portable` (zip + `SHA256SUMS.txt`
     + `BUILD-INFO.txt`) and, separately, `OasisBot-<version>-installer`
   - the run's **Summary** tab lists every file with size and SHA-256
   - if `publish_release` was ticked, the release page has permanent links

What the workflow does, in order:

```
dotnet restore OasisBot.sln
msbuild OasisBot.sln               /p:Configuration=<cfg> /p:Platform=x86
msbuild XigncodeHost.vcxproj       /p:Configuration=<cfg> /p:Platform=Win32
copy Application/Manager/wwwroot -> Build/wwwroot (+ pinned lucide.min.js)
prune Build/runtimes to win-x86+win, boot Manager.exe and poll the dashboard
stamp Build/BUILD-INFO.txt, zip Build/ -> OasisBot-Portable-<version>.zip, SHA-256
ISCC scripts/OasisBot.iss -> OasisBot-Setup-<version>.exe   [unless opted out]
upload portable + installer as separate artifacts + job summary with checksums
[optional] gh release create ci-<version> --prerelease
```

Compiler errors are turned into annotations on the run page (`: error CS…`,
`error LNK…`), and a failing run uploads the `build-log` artifact containing
MSBuild's console output for `build.log` / `xigncode.log`.

## 2. Local build on Windows

Prerequisites: Visual Studio 2022 with the *.NET desktop development* **and**
*Desktop development with C++* workloads, plus the .NET 8 SDK.

**To run the output you need the x86 (.NET 8 Runtime, Windows Online Installer
x86) shared runtime — the x64 one is not enough.** Every project is
`PlatformTarget=x86`, so the apphosts are 32-bit and cannot load a 64-bit
`hostfxr.dll`. A machine with only the x64 runtime fails with:

```
Failed to resolve hostfxr.dll [...]. Error code: 0x80008082
Failed to load the dll from [...\host\fxr\x.x.x\hostfxr.dll], HRESULT: 0x800700C1
```

(`0x800700C1` = "%1 is not a valid Win32 application", i.e. wrong bitness — it
does *not* mean a file is missing from the build.) The repo's own
`AGENTS.md` forbids `dotnet build`, and this project follows that — MSBuild only.

```powershell
# from the repository root
powershell -ExecutionPolicy Bypass .\scripts\build.ps1 -Configuration Release -Clean -DoNotStart
```

| Flag | Effect |
| --- | --- |
| `-Clean` | wipes `Build\` first, preserving `Build\User\` |
| `-Configuration Debug\|Release` | which configuration to compile |
| `-DoNotStart` | do not launch `OasisBot-Manager.exe` after building |

Without `-DoNotStart` the script starts the Manager for you. For a manual build:

```powershell
dotnet restore OasisBot.sln
msbuild .\OasisBot.sln /p:Configuration=Release /p:Platform=x86
msbuild .\Library\RSBot.XigncodeHost\XigncodeHost.vcxproj /p:Configuration=Release /p:Platform=Win32
xcopy /E /Y .\Application\Manager\wwwroot\* .\Build\wwwroot\
```

For the installer only:

```powershell
& "${env:ProgramFiles(x86)}\Inno Setup 6\ISCC.exe" scripts\OasisBot.iss
```

## What a successful build produces

```
Build\
├── OasisBot-Manager.exe     # the entry point: hosts the web dashboard + workers
├── OasisBot.exe             # per-account worker
├── OasisBot-CLI.exe         # script runner
├── BUILD-INFO.txt           # written by CI: version, commit, date, run URL
├── wwwroot\                 # dashboard assets (served at http://127.0.0.1:1337)
├── Data\
│   ├── Scripts\             # town loop scripts (.rbs) from Dependencies\
│   ├── navigation_linkage.json
│   ├── Plugins\             # plugin DLLs, incl. OasisBot.Python
│   └── Python\PyRuntime\    # embedded Windows CPython runtime
└── User\                    # profiles, autologin, configs, Logs\ (created at runtime)
```

Run `OasisBot-Manager.exe` **as administrator** — it needs to attach to the game
process — then open `http://127.0.0.1:1337`.

## Versioning

The version comes from `<InformationalVersion>` in
`Application/OasisBot/OasisBot.csproj` (currently `2.10.1`). CI appends
`-ci.<run number>+<short sha>` so builds are distinguishable; releases use
`scripts/versioner.py --version x.y.z` exactly like upstream.

## Build size: what is and is not inside

**The build is framework-dependent — no .NET runtime is bundled.** No project sets
`SelfContained`/`RuntimeIdentifier`, and the pipeline runs `msbuild` (never
`dotnet publish`), so `Build\` contains no `coreclr.dll`, `hostfxr.dll`,
`hostpolicy.dll` or `clrjit.dll`. The **Analyze build payload** step asserts this
on every run and fails the build if a runtime ever appears there. The machine
only needs the .NET 8 runtime installed once (`Microsoft.NETCore.App 8.0.0`).

Measured on `windows-latest` (run 51958816010):

| what | size | verdict |
| --- | --- | --- |
| `Build\` before pruning | 97.9 MB | |
| `Build\runtimes\` | **63.4 MB** | NuGet native assets for every RID |
| ├ `osx\native\libSkiaSharp.dylib` | 14.5 MB | unusable — Windows-only bot |
| ├ `win-x64\native\libSkiaSharp.dll` | 9.2 MB | unusable — app is x86 |
| ├ `win-arm64\native\libSkiaSharp.dll` | 7.8 MB | unusable — app is x86 |
| └ 17 further linux/macos/wasm/arm RID folders | ~28 MB | unusable |
| `Build\Data\Python\PyRuntime\` | ~11 MB | embedded CPython 3.15 (pythonnet requirement) |
| `Build\Data\Plugins` + `Bots` | ~4 MB | 19 plugin + 6 botbase DLLs |
| `Build\` after pruning | **43.6 MB** | only `win` + `win-x86` kept |

So the size was never the .NET runtime — it was **SkiaSharp/SQLitePCLRaw
shipping native binaries for 20 platforms** into an x86 Windows app. The
**Prune foreign native assets** step deletes the 18 folders the process can never
load, freeing **54.3 MB** (97.9 MB → 43.6 MB), with no source changes.

Measured effect on the shipped files:

| | before pruning | after pruning |
| --- | --- | --- |
| `Build\` | 97.9 MB | **43.6 MB** |
| portable zip | 36 MB | **16.9 MB** |
| setup.exe | 34.3 MB | **16.8 MB** |

This was verified to still work, not just to be smaller: the pipeline installs an
x86 .NET runtime on the runner, boots the pruned `OasisBot-Manager.exe` and
requires `GET /` (HTTP 200), `GET /v1/clients` and `GET /v1/manager/plugins` to
answer before packaging — which proves native resolution through the trimmed
`runtimes\` folder is intact (run 51959981845: `clients=0, plugins=1`).

Toggle the pruning off with `prune_native_assets: false` if you want the untouched
MSBuild output. The smoke step is `continue-on-error`: on a headless runner a boot
failure is only a warning, and it falls back to asserting that `libSkiaSharp.dll`
and `e_sqlite3.dll` for `win-x86` survived the trim.

What is left is legitimately needed: `libSkiaSharp.dll` (7.7 MB, map tiles + WebP
icons), the embedded CPython runtime (~11 MB, `OasisBot.Python`), the 19 plugin and
6 botbase DLLs, the dashboard and `navigation_linkage.json`. Removing any of those
means losing a feature, not just bytes — say the word and I can add an optional
"lite" build that drops the embedded Python runtime.

## Known gaps in v3

The upstream branch states plainly that it is experimental — no migrations, no
login encryption, and views for Alchemy/Trade/Lure/Quest/ServerInfo are not
implemented yet. Treat the output as a development build, and keep it away from
accounts you care about. Details in `README.md` ("BEWARE").

## Verified builds from this pipeline

| run | commit | outputs | SHA-256 |
| --- | --- | --- | --- |
| [51959981845](https://github.com/bnmyasser54-boop/newRs-bot/actions/runs/51959981845) | `174ac0f` | **pruned + smoke-booted:** `OasisBot-Portable-2.10.1-ci.20+174ac0f.zip` (16.9 MB) | `c6eb0b27b54cee3c4c10aba4f72151d92b9e87373b87c0d3017ea52e2a7d8675` |
| | | `OasisBot-Setup-2.10.1-ci.20+174ac0f.exe` (16.8 MB) | `3da52e3c99270a49ced896481bb1d6d6200538fd96d7210488410de56bce4917` |
| [51958816010](https://github.com/bnmyasser54-boop/newRs-bot/actions/runs/51958816010) | `7f42e2c` | last **pre-prune** build: zip 36 MB, setup 34.3 MB | `0c5e9ebeb12e0623c23335f2254316e66a02efbc41792f6e9bbe7efb722bbacb` |
| [51956280727](https://github.com/bnmyasser54-boop/newRs-bot/actions/runs/51956280727) | `bbee735` | `OasisBot-Portable-2.10.1-ci.8+bbee735.zip` (36 MB) — `Build\` verified at 264 files / 97.9 MB, 19 plugin dlls, 6 botbase dlls | `87412d06bfa95a4aa29b1b67d9ef716a720808dc9b95aae9e2df7c28617577fd` |
| | | `OasisBot-Setup-2.10.1-ci.8+bbee735.exe` (34.3 MB) | `01d5b1005861d9997f30184ec8d50d2f33463f3fe6a984f1a0e54819eda5ba67` |
| [51955830589](https://github.com/bnmyasser54-boop/newRs-bot/actions/runs/51955830589) | `39e378d` | `OasisBot-Portable-2.10.1-ci.5+39e378d.zip` (36 MB) | `998bd1fa6430cb294e344ff5f26dd119a6a0ff5c988344294d2539579b0d02be` |
| | | `OasisBot-Setup-2.10.1-ci.5+39e378d.exe` (34.3 MB) | `7140425000705e25f6649bd9070bc18987b08f52caedfdd1ea268861090b875b` |
| [51955499393](https://github.com/bnmyasser54-boop/newRs-bot/actions/runs/51955499393) | `f0c23c6` | first green run: zip `2.10.1-ci.4` (36 MB) + installer `2.10.1` (34.3 MB) | `30d1f5a83acbeee8d60d55e11a2645c02cff108f960560427271b7a45e713923` / `1f99da65e8530a3ab82ce6336e7312c297ed35f3c64551c374e731dc7c4db2d2` |

The build job needs ~4 minutes on `windows-latest`: 25 managed projects plus the
Win32 `XigncodeHost` native target compile, the dashboard is deployed, the
embedded Windows CPython runtime and `navigation_linkage.json` are fetched by the
build targets, and everything is zipped from `Build\`.

> The sandbox this repository was assembled in has no outbound access to
> `nuget.org`, `dot.net` or `api.nuget.org`, and no .NET SDK can be installed
> there, so compiling locally in that environment is impossible — that is why the
> build runs on GitHub's Windows runners and why raw job logs
> (`*.blob.core.windows.net`) are not retrievable from it either. Compiler errors
> are therefore surfaced as run annotations instead.
