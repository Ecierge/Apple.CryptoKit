# Apple.CryptoKit

.NET bindings for [Apple.CryptoKit](https://developer.apple.com/documentation/cryptokit) framework to use RSA keys in [Uno Platform](https://platform.uno) apps targeting **iOS**.  
This package provides a .NET facade (`ACKeychainStorage`) over the native CryptoKit/Keychain APIs.

On macOS an Uno Platform 7 app runs as the `net10.0-desktop` head, because Uno Platform 7 removes Mac Catalyst. The package
has no assembly for that head yet, see [#6](https://github.com/Ecierge/Apple.CryptoKit/issues/6).

## Installation

Add GitHub Packages feed to your `nuget.config`:

```xml
<configuration>
  <packageSources>
    <add key="Ecierge GitHub" value="https://nuget.pkg.github.com/Ecierge/index.json" />
  </packageSources>
</configuration>
```

## Developing

Requirements:

- macOS with [Xcode](https://developer.apple.com/xcode/), because the library and its tests target iOS
- the [.NET SDK](https://dotnet.microsoft.com/download) that `global.json` pins, or a newer patch of its feature band (`10.0.4xx`)
- the `ios` .NET workload of the workload set that `global.json` pins (`workloadVersion`). The SDK needs write access to its
  own folder to install it, so run `sudo dotnet workload restore src/Apple.CryptoKit.csproj` in the repository when the SDK is
  installed system-wide. Until the pinned workload set is installed, the SDK refuses every project of the repository with
  MSB4242. A workload set belongs to one SDK feature band, so `global.json` keeps the SDK in that band (`rollForward`); move
  the SDK and the workload set together and restore the workload again

.NET for iOS accepts only the Xcode whose major and minor version it was built for, and the workload is
published some time after Xcode. `Directory.Build.props` therefore turns the check off (`ValidateXcodeVersion`), so the
workload of Xcode 27.1 builds with a newer Xcode. Pass `-p:ValidateXcodeVersion=true` to bring the check back.

An older Xcode does not work the other way round: the workload set `10.0.405.2` brings .NET for iOS 27.3, which links an app
only with the SDK of Xcode 27.3 (MT0180). `global.json` therefore pins the workload set as well, so that a new one does not
reach the build before its Xcode reaches the runner and the developer machines.

Build with the [FAKE](https://fake.build) script in `build/`:

```shell
./build.sh <optional target>   # build.cmd on Windows
```

Without a target the script packs the solution. The targets are declared in `build/build.fs`, among them `DotnetBuild`,
`DotnetTest`, `DotnetPack`, `FormatCode`, `CheckFormatCode`, `BuildDocs` and `Release <version>`. Any build restores the
local tools in `.config/dotnet-tools.json` first.

`DotnetTest` runs the test app with [XHarness](https://github.com/dotnet/xharness), because `dotnet test` cannot start an
app. It installs the app on each target and writes the results into `TestResults/<target>`. By default it runs the iOS
simulator.

Environment variables:

- `CONFIGURATION` sets the configuration of the dotnet commands. It is `Debug`, and `Release` when the `PublishToNuGet` target runs.
- `XHARNESS_TARGETS` lists the XHarness targets that `DotnetTest` runs, separated by commas. The default is `ios-simulator-64`;
  `ios-simulator-64_27.0` pins the simulator to the iOS 27.0 runtime.

The instructions for AI coding assistants are in [`.github/copilot-instructions.md`](.github/copilot-instructions.md), which
[`AGENTS.md`](AGENTS.md) and [`CLAUDE.md`](CLAUDE.md) point to.
