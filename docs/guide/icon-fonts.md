---
order: 60
summary: Add icon font adds Font Awesome, Material Symbols or Bootstrap Icons, and the build target that copies their fonts to wwwroot/fonts.
---
# Icon fonts

<!-- navigation -->
[Abstractions Sass Compiler](index.md) › Icon fonts
<!-- /navigation -->

Right-click the project or `sassconfig.json` and choose **Sass Compiler** › **Add icon font** › **Font Awesome**, **Material Symbols** or
**Bootstrap Icons** (shown when `sassconfig.json` has a file to compile).

![Add icon font, and its fonts](../marketplace/screenshots/add-icon-font-menu.png)

The font is added to the first file in `sassconfig.json`, in these steps, each only when it is not done already:

- Its Sass and its fonts are downloaded from jsDelivr into `Styles/lib` and added to `libman.json`: Font Awesome 6.7.2 for a file that compiles with
  LibSass, and 7.3.1 for Dart Sass (Font Awesome 7 is written with `@use`); Material Symbols 0.49.0, outlined only (each style is a font of several
  megabytes); Bootstrap Icons 1.13.2.
- The project file gets the target `CopyWebFonts`, which copies the fonts to `wwwroot/fonts` before the build (so that they are in the output of
  `dotnet publish` too), and a `WebFonts` item for the font, in an `ItemGroup` labelled `WebFonts`. The rest of the project file is not changed, and it is
  saved first if it has unsaved changes.
- `Styles/font-awesome.scss`, `Styles/material-symbols.scss` or `Styles/bootstrap-icons.scss` sets the font path to `/fonts` and imports the font, and the
  main Sass file imports it: with `@import` at the end for LibSass, or with `@use` after its other `@use` for Dart Sass.

<!-- navigation -->
**On this page**

- [On a build server](#on-a-build-server)
- [Under a path](#under-a-path)
- [Changing the runtime later](#changing-the-runtime-later)
<!-- /navigation -->

## On a build server

The fonts are copied when the project builds. Commit `Styles/lib`: the `WebFonts` items find the fonts when the project is loaded, so a build server needs
them in the checkout.

## Under a path

The paths are absolute (`/fonts`): change them in the font's Sass file if the site runs under a path, such as `https://server/app/`.

## Changing the runtime later

What Add icon font writes is for the runtime that the main Sass file has when the font is added: the font's Sass file and its import in the main
file use `@import` for LibSass and `@use` for Dart Sass, and Font Awesome is version 6 for LibSass and 7 for Dart Sass. Changing the runtime later does
not change them, and LibSass can not compile what was written for Dart Sass.

To add a font again for the new runtime, change the runtime in `sassconfig.json` first, then remove what Add icon font added for the font, as it
leaves alone what is there already:

- its Sass file (`Styles/font-awesome.scss`, `Styles/material-symbols.scss` or `Styles/bootstrap-icons.scss`);
- the import of that file in the main Sass file;
- its library in `libman.json`, and its folder in `Styles/lib`.

Then choose **Add icon font** again. The `CopyWebFonts` target and the `WebFonts` item stay as they are.

<!-- navigation -->
---

[‹ Previous: sassconfig.json](sassconfig.md) · [Up: Abstractions Sass Compiler](index.md) · [Next: Relative urls ›](relative-urls.md)
<!-- /navigation -->
