---
order: 50
summary: The files to compile, in sassconfig.json, and their options, for each file or in sassconfig.json.defaults for every file.
---
# sassconfig.json

<!-- navigation -->
[Abstractions Sass Compiler](index.md) › sassconfig.json
<!-- /navigation -->

`sassconfig.json`, in the root of the project, lists the files to compile: each with its input file, its output file, and the options it sets for itself.
The paths are relative to the folder of `sassconfig.json`. The extension writes it when a file is first compiled or a template is applied, and the NuGet
package compiles what it lists.

```json
[
  {
    "outputFile": "wwwroot/site.css",
    "inputFile": "Styles/site.scss"
  },
  {
    "outputFile": "wwwroot/someotherfile.css",
    "inputFile": "Styles/someotherfile.scss",
    "sourceMap": true,
    "style": "Expanded"
  }
]
```

<!-- navigation -->
**On this page**

- [sassconfig.json.defaults](#sassconfigjsondefaults)
- [The options](#the-options)
<!-- /navigation -->

## sassconfig.json.defaults

`sassconfig.json.defaults`, next to it, has the options of every file that does not set them itself. The extension writes it with the defaults below:

```json
{
  "sourceMap": false,
  "loadPaths": [],
  "style": "Compressed",
  "precision": 10,
  "lineFeed": "CrLf",
  "includeInProject": true,
  "runtime": "LibSass",
  "rewriteUrls": false
}
```

## The options

| Option | What it does | Values | Default |
| --- | --- | --- | --- |
| `inputFile` | The Sass or SCSS file to compile, in `sassconfig.json` only | A path | |
| `outputFile` | The CSS file to write, in `sassconfig.json` only | A path | |
| `runtime` | The compiler (see [choosing the runtime](runtimes.md)) | `LibSass`, `DartSass` | `LibSass` |
| `style` | How the CSS is written | `Nested`, `Expanded`, `Compact`, `Compressed` | `Compressed` |
| `sourceMap` | Writes a source map next to the CSS | `true`, `false` | `false` |
| `loadPaths` | More folders to look for imported files in, relative to `sassconfig.json` | A list of paths | none |
| `lineFeed` | The line endings of the CSS | `Cr`, `CrLf`, `Lf`, `LfCr` | `CrLf` |
| `precision` | The number of digits after the decimal point of a number | A number | `10` |
| `includeInProject` | Adds the CSS to the project in Visual Studio | `true`, `false` | `true` |
| `rewriteUrls` | Reads a relative `url()` from the Sass file, and rewrites it for the CSS (see [relative urls](relative-urls.md)) | `true`, `false` | `false` |

Dart Sass writes `Expanded` for `Nested` and `Compressed` for `Compact`, as it has only those two.

<!-- navigation -->
---

[‹ Previous: Choosing the runtime](runtimes.md) · [Up: Abstractions Sass Compiler](index.md) · [Next: Icon fonts ›](icon-fonts.md)
<!-- /navigation -->
