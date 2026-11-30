---
summary: DartSassHost with the ChakraCore engine for Windows, Linux and macOS, as the Abstractions Sass Compiler uses it.
---
# Cross-platform ChakraCore

[DartSassHost](https://github.com/Taritsyn/DartSassHost) compiles Sass with Dart Sass, which runs in a JavaScript engine. The package
`Abstractions.Sass.CrossPlatformChakraCore` bundles DartSassHost 1.1.1 with [JavaScriptEngineSwitcher.ChakraCore](https://github.com/Taritsyn/JavaScriptEngineSwitcher) 3.27.3 and the native ChakraCore
engine for Windows, Linux and macOS (x64), so that one reference runs Dart Sass on all three.

The [Abstractions Sass Compiler](../guide/index.md) uses it for its Dart Sass runtime (see [choosing the runtime](../guide/runtimes.md)).

<!-- navigation -->
**On this page**

- [What it contains](#what-it-contains)
- [Installing](#installing)
<!-- /navigation -->

## What it contains

Everything is in `lib/netstandard2.0`, so that it is copied into the output folder together:

- `DartSassHost.dll`, `JavaScriptEngineSwitcher.ChakraCore.dll` and `JavaScriptEngineSwitcher.Core.dll`;
- `ChakraCore.dll` for Windows x64, `libChakraCore.so` for Linux x64, and `libChakraCore.dylib` for macOS x64.

## Installing

```xml
<PackageReference Include="Abstractions.Sass.CrossPlatformChakraCore" Version="1.0.4" />
```

Then compile with DartSassHost's `SassCompiler` and the ChakraCore engine, as its documentation shows.
