---
order: 30
summary: The NuGet package Abstractions.Sass.CIBuild compiles when the project builds, also on Windows and Linux build servers.
---
# Compiling on build

<!-- navigation -->
[Abstractions Sass Compiler](index.md) › Compiling on build
<!-- /navigation -->

You can compile as part of the build, also on a build server: right-click `sassconfig.json` or the project and choose **Sass Compiler** ›
**Enable compile on build**. This adds the NuGet package `Abstractions.Sass.CIBuild` to the project, and **Disable compile on build** removes it again.
The status bar shows the progress, and the **Abstractions Sass Compiler** pane of the Output window says what was done.

The package contains an MSBuild task that runs the same compilers on the `sassconfig.json` file in the root of the project, with `dotnet build` or the
MSBuild of Visual Studio, on Windows and on Linux, and fails the build on a Sass error. It runs before every build, and cleans the output files on `Clean`.

<!-- navigation -->
**On this page**

- [The reference](#the-reference)
- [Skipping it](#skipping-it)
- [The 64-bit MSBuild](#the-64-bit-msbuild)
<!-- /navigation -->

## The reference

The reference is a `PackageReference` with `PrivateAssets="all"`, so that a project that is itself packed as a NuGet package does not pass it on:

```xml
<PackageReference Include="Abstractions.Sass.CIBuild" PrivateAssets="all" />
```

A reference that was added before the package set this does not have it: add `PrivateAssets="all"` to it yourself.

## Skipping it

To skip the compilation, for example in one configuration, set the property `RunSassCompiler` to `False`:

```xml
<PropertyGroup>
  <RunSassCompiler>False</RunSassCompiler>
</PropertyGroup>
```

## The 64-bit MSBuild

The package runs in the 64-bit MSBuild: `dotnet build`, the build in Visual Studio, and `MSBuild\Current\Bin\amd64\MSBuild.exe`. It does not run in the
32-bit `MSBuild\Current\Bin\MSBuild.exe`, as it only has 64-bit native libraries.

<!-- navigation -->
---

[‹ Previous: Compiling in Visual Studio](compiling-in-visual-studio.md) · [Up: Abstractions Sass Compiler](index.md) · [Next: Choosing the runtime ›](runtimes.md)
<!-- /navigation -->
