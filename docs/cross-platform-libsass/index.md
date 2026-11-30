---
summary: LibSassHost with LibSass for Windows and Linux, side by side, as the Abstractions Sass Compiler uses it.
---
# Cross-platform LibSass

[LibSassHost](https://github.com/Taritsyn/LibSassHost) compiles Sass with LibSass, a native library, which comes in a package for each platform. The
package `Abstractions.Sass.CrossPlatformLibSass` bundles LibSassHost 1.5.0 with LibSass for Windows and Linux (x64), so that one reference compiles on both.

The [Abstractions Sass Compiler](../guide/index.md) uses it for LibSass, its default runtime.

<!-- navigation -->
**On this page**

- [What it contains](#what-it-contains)
- [Installing](#installing)
<!-- /navigation -->

## What it contains

Everything is in `lib/netstandard2.0`, so that it is copied into the output folder together:

- `LibSassHost.dll`, and `AdvancedStringBuilder.dll`, which LibSassHost needs;
- `libsass.dll` for Windows x64, and `libsass.so` for Linux x64.

It has no LibSass for macOS.

## Installing

```xml
<PackageReference Include="Abstractions.Sass.CrossPlatformLibSass" Version="1.0.4" />
```

Then compile with LibSassHost's `SassCompiler`, as its documentation shows.
