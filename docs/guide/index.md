---
summary: Compile Sass and SCSS to CSS in Visual Studio and on your build server, without Node.js.
---
# Abstractions Sass Compiler

Compile Sass and SCSS to CSS in Visual Studio and on your build server, without Node.js. Start a web project with Bulma, Bootstrap or Pico CSS in one
click, compile on save while you work, and compile on build everywhere else, with the same settings.

It comes in two parts, which read the same `sassconfig.json`:

- **The Visual Studio extension**, for Visual Studio 2022 and 2026: [Abstractions Sass Compiler](https://marketplace.visualstudio.com/items?itemName=abstractionsas.AbstractionsSassVisualStudioExtension)
  on the Visual Studio Marketplace, or in Visual Studio under Extensions › Manage Extensions. It sets up a project, compiles a file when you save it,
  and shows the errors in the Error List.
- **The NuGet package `Abstractions.Sass.CIBuild`**, which compiles when the project builds, with `dotnet build` or the MSBuild of Visual Studio, also on
  Windows and Linux build servers, and fails the build on a Sass error. The extension adds it to a project with one click.

What it does:

- **Start in one click.** Initialize with sets up an ASP.NET Core or Blazor project with an empty Sass file, or with Bulma, Bootstrap or Pico CSS, which it
  downloads with LibMan, Visual Studio's own library manager.
- **Icon fonts in one click.** Add icon font adds Font Awesome, Material Symbols or Bootstrap Icons, and the build target that copies their fonts.
- **No magic files.** Everything it adds is an ordinary file of your project that you can read and change: the Sass, `sassconfig.json`, `libman.json` and a
  short target in the project file.
- **Two compilers.** LibSass, the default, or Dart Sass for modern Sass with `@use` and the built-in modules, chosen for each file.
- **No Node.js, no npm.** What the compiler needs, its native libraries included, comes with the extension and the NuGet package.

It started as a fork of the [WebCompiler by Mads Kristensen](https://github.com/madskristensen/WebCompiler), cut down to Sass only: it only compiles Sass
and SCSS, its configuration is simpler for that, it compiles on Linux build servers as well as Windows, and an error points to the file it is in, also when
that file is imported.

What changed in each version is in the changelog, on [GitHub](https://github.com/Abstractions-AS/sass-compiler), with a release for each version.

<!-- overview -->

<!-- navigation -->
1. [Getting started](getting-started.md): Clean up what the project templates put in wwwroot, and start a project with Initialize with - an empty Sass file, Bulma, Bootstrap or Pico CSS.
2. [Compiling in Visual Studio](compiling-in-visual-studio.md): Compile a file, compile on save, the commands of sassconfig.json, compile everything in the solution, and the errors in the Error List.
3. [Compiling on build](compiling-on-build.md): The NuGet package Abstractions.Sass.CIBuild compiles when the project builds, also on Windows and Linux build servers.
4. [Choosing the runtime](runtimes.md): LibSass, the default, or Dart Sass for modern Sass with @use and the built-in modules, chosen for each file.
5. [sassconfig.json](sassconfig.md): The files to compile, in sassconfig.json, and their options, for each file or in sassconfig.json.defaults for every file.
6. [Icon fonts](icon-fonts.md): Add icon font adds Font Awesome, Material Symbols or Bootstrap Icons, and the build target that copies their fonts to wwwroot/fonts.
7. [Relative urls](relative-urls.md): A url() is written to the CSS as it is in the Sass, unless rewriteUrls rewrites a relative one from the Sass file.
8. [The agent skill](agent-skill.md): The NuGet package brings a skill for AI coding agents, such as Claude Code and GitHub Copilot, that tells them how the compiler works.
<!-- /navigation -->
