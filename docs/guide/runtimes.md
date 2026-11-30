---
order: 40
summary: LibSass, the default, or Dart Sass for modern Sass with @use and the built-in modules, chosen for each file.
---
# Choosing the runtime

<!-- navigation -->
[Abstractions Sass Compiler](index.md) › Choosing the runtime
<!-- /navigation -->

The compiler compiles with [LibSassHost](https://github.com/Taritsyn/LibSassHost), the default, or with [DartSassHost](https://github.com/Taritsyn/DartSassHost).

- **LibSass** is native and fast, and has no `@use`, `@forward` or built-in modules such as `sass:math`: it is deprecated, and stopped at an older version
  of the language. It reports `@use` and `@forward` as an error, on the line of the rule.
- **Dart Sass** is the Sass of today, with `@use` and the built-in modules, and is run in ChakraCore. Use it for a library that is written with `@use`, such
  as Bulma 1.0, Pico CSS or Font Awesome 7.

LibSass stays the default, as changing it would change the CSS of every project that does not choose.

<!-- navigation -->
**On this page**

- [Choosing it](#choosing-it)
- [What differs](#what-differs)
<!-- /navigation -->

## Choosing it

Set `runtime` to `DartSass` or `LibSass`, for one file in `sassconfig.json`:

```json
[
  {
    "outputFile": "wwwroot/site.css",
    "inputFile": "Styles/site.scss",
    "runtime": "LibSass"
  },
  {
    "outputFile": "wwwroot/someotherfile.css",
    "inputFile": "Styles/someotherfile.scss",
    "runtime": "DartSass"
  }
]
```

or for every file in `sassconfig.json.defaults`:

```json
{
  "runtime": "DartSass"
}
```

## What differs

Dart Sass has two output styles, `Expanded` and `Compressed`: a file that asks for `Nested` is written `Expanded`, and one that asks for `Compact` is written
`Compressed` (see [sassconfig.json](sassconfig.md)).

<!-- navigation -->
---

[‹ Previous: Compiling on build](compiling-on-build.md) · [Up: Abstractions Sass Compiler](index.md) · [Next: sassconfig.json ›](sassconfig.md)
<!-- /navigation -->
