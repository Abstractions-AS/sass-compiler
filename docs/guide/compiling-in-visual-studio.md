---
order: 20
summary: Compile a file, compile on save, the commands of sassconfig.json, compile everything in the solution, and the errors in the Error List.
---
# Compiling in Visual Studio

<!-- navigation -->
[Abstractions Sass Compiler](index.md) › Compiling in Visual Studio
<!-- /navigation -->

<!-- navigation -->
**On this page**

- [Compile a file](#compile-a-file)
- [Compile on save](#compile-on-save)
- [The commands of sassconfig.json](#the-commands-of-sassconfigjson)
- [Compile all](#compile-all)
- [The Error List](#the-error-list)
- [Generated files](#generated-files)
<!-- /navigation -->

## Compile a file

Right-click a `.scss` or `.sass` file in Solution Explorer and choose **Sass Compiler** › **Compile file** (`Shift+Alt+Q`). The file is added to
`sassconfig.json` in the root of the project, which is created the first time, with `sassconfig.json.defaults` next to it, and it is compiled. For a file
that is compiled already, the command is **Re-compile file**, and **Remove from compilation...** takes the file out of `sassconfig.json` again.

## Compile on save

Saving a Sass file compiles it, and saving a partial compiles the files that import it. Saving `sassconfig.json` or `sassconfig.json.defaults` compiles too.

## The commands of sassconfig.json

Right-click `sassconfig.json` or the project for the commands that work on all of its files, in the same **Sass Compiler** menu:

- **Re-compile all files** compiles every file in `sassconfig.json`.
- **Delete all output files...** deletes the CSS files, after asking.
- **Enable compile on build** compiles them when the project builds (see [compiling on build](compiling-on-build.md)).
- **Add icon font** adds an icon font (see [icon fonts](icon-fonts.md)).

![The Sass Compiler menu of sassconfig.json](../marketplace/screenshots/sassconfig-json-menu.png)

## Compile all

**Build** › **Re-compile all files in solution** (`Shift+Alt+Y`), also on the context menu of the solution, compiles the files of every `sassconfig.json`
in the solution.

## The Error List

When a file does not compile, the Error List shows the error with its file, line and column, also when it is in an imported file, with
**Abstractions Sass Compiler** as its source. Double-click it to go to it.

## Generated files

A CSS file that the compiler writes shows a watermark when it is opened in Visual Studio, as a reminder that it is written from its Sass: change the Sass,
not the CSS.

<!-- navigation -->
---

[‹ Previous: Getting started](getting-started.md) · [Up: Abstractions Sass Compiler](index.md) · [Next: Compiling on build ›](compiling-on-build.md)
<!-- /navigation -->
