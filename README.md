# Entropic Drift Prototype

A Space Engineers 2 prototype plugin following Keen Software House's PrototypeEngineers project layout. The project currently contains the plugin scaffold; gameplay features have not yet been added.

## Build and run

- Open `SE2EntropicDriftPrototype.slnx` or `SE2EntropicDriftPrototype.csproj` in Visual Studio, or run `dotnet build .\SE2EntropicDriftPrototype.csproj` from this folder.
- The game runs on .NET 9; the project targets `net9.0`. Use .NET SDK 9 or newer.
- `Game2Dir.local.props` stores this machine's game path and is ignored by source control. `tools\find-game.ps1` can discover the retail Steam install if needed.
- Close any running game before deployment. Run `run-game.ps1 -NoLaunch` to build and deploy only, or `run-game.ps1` to build, deploy, and launch through Steam.
- The deployed DLL and Harmony dependency go under `bin\Deploy`. Steam Launch Options can use `-plugins:"C:\full\path\to\SE2EntropicDriftPrototype.dll"` with the deployed DLL path.
- Plugin logs are under `%APPDATA%\SpaceEngineers2\EntropicDriftPrototype\`. To confirm it is active, open the newest log for the game process and find `PROTOTYPE ACTIVE: game-thread tick is running.`; `Plugin loaded; waiting for the game engine.` alone does not confirm the game tick started.

Back up worlds before testing new behavior. To disable the plugin, start the game without its `-plugins:` argument.

## Project layout

- `Game\` is the only area for direct game API access, hooks, and game-state reads or writes. Add feature declarations and the game-thread tick to `Game\Hooks.cs`.
- `SE2Core\` is the shared skill core; do not edit it directly. Refresh it with the skill's `update-core.ps1` workflow.
- Keep prototype logic outside `Game\` on plain data and stable APIs. `PluginKeys.cs` is the skill-provided input helper and belongs at the project root.
- `SE2Core\SE2Core.targets` enforces the game-code boundary during builds. Follow the skill's restrictions on game-code access; do not send restricted code or decompilations to external services.
- `tools\` contains game discovery/launch helpers and the Harmony license. `docs\` contains project design notes.

## .NET and build

The project targets the game's .NET 9 runtime and references installed game assemblies without copying them. `run-game.ps1` builds, deploys a separate copy, and optionally launches; `package.ps1` creates a distributable zip in `dist\`.
