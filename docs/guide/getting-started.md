---
order: 10
summary: Clean up what the project templates put in wwwroot, and start a project with Initialize with - an empty Sass file, Bulma, Bootstrap or Pico CSS.
---
# Getting started

<!-- navigation -->
[Abstractions Sass Compiler](index.md) › Getting started
<!-- /navigation -->

Right-click a web project in Solution Explorer for the **Sass Compiler** menu, below Manage NuGet Packages and Manage Client-Side Libraries. Its commands
depend on what the project has already: a project without `sassconfig.json` can be cleaned up and initialized.

![The Sass Compiler menu of a web project without sassconfig.json](../marketplace/screenshots/project-level-menu.png)

<!-- navigation -->
**On this page**

- [Cleanup VS template](#cleanup-vs-template)
- [Initialize with](#initialize-with)
- [Commit the libraries](#commit-the-libraries)
<!-- /navigation -->

## Cleanup VS template

**Sass Compiler** › **Cleanup VS template...** removes what the ASP.NET Core project templates put in `wwwroot`, so that the project starts with only its own
Sass. After asking, it moves `wwwroot/lib` (Bootstrap, jQuery and jQuery Validation, with their licenses) and every `.css`, `.js` and `.map` file in the rest
of `wwwroot` (`css/site.css`, `js/site.js`, or `app.css` in Blazor) to the Recycle Bin, and removes the folders that are left empty. Images and
`favicon.ico` are kept, and the layout is not changed: change its links to the files that were removed. It is shown for web projects that have `wwwroot`
and no `sassconfig.json`.

## Initialize with

**Sass Compiler** › **Initialize with** starts a project from a template. The menu is shown for ASP.NET Core projects, Razor class libraries and Blazor
projects, while the project has no `sassconfig.json`. Each template writes the Sass files, a `sassconfig.json` that compiles `Styles/style.scss` to
`wwwroot/style.css`, with `sassconfig.json.defaults` next to it, compiles it, opens the Sass file, and turns on [compiling on build](compiling-on-build.md),
which adds the NuGet package `Abstractions.Sass.CIBuild`. A file that is there already is left as it is.

![Initialize with, and its templates](../marketplace/screenshots/initialize-with-menu.png)

### An empty template

**Empty template (libsass)** writes `Styles/style.scss` with an empty rule (`body { }`), and **Empty template (dart-sass)** the same with
`"runtime": "DartSass"` in `sassconfig.json` (see [choosing the runtime](runtimes.md)).

### Bulma

**Bulma 0.9.4 (recommended)** starts the project with [Bulma](https://bulma.io). It downloads the Sass sources of Bulma 0.9.4 from jsDelivr into
`Styles/lib/bulma`, and adds them to `libman.json` (which is created if the project has none), so that Manage Client-Side Libraries can restore or update
them. `libman.json` is written as version 3.0, the version of LibMan in Visual Studio 2022 and 2026; one of a lower version, or without a version, is set
to 3.0. It writes `Styles/theme.scss`, where you set Bulma's variables (it has examples), and `Styles/style.scss`, which imports the theme and Bulma. Bulma 0.9
compiles with LibSass, the default runtime. If `libman.json` has Bulma already, in any version, it is left as it is and nothing is downloaded.

**Bulma 1.0.4 (Dart Sass)** does the same with Bulma 1.0.4, which is written with `@use` and can only be compiled with Dart Sass, so its `sassconfig.json`
sets `"runtime": "DartSass"`. It writes only `Styles/style.scss`, which uses Bulma; to set Bulma's variables, configure it with
`@use "lib/bulma/sass" as bulma with (...)`, as the example in the file shows. 0.9.4 is recommended, as it compiles with LibSass, the default, and its CSS is
about a third of the size.

Both Bulma templates also write `Styles/validation.scss`, which `style.scss` imports after Bulma: it styles the validation of ASP.NET Core with Bulma (a red
or green border on fields that are invalid or valid, a red `*` after the label of a required field, the messages as help text, and the list of errors as a
danger notification). For 1.0 it uses the custom properties of Bulma (`var(--bulma-danger)`), so it follows its themes and the dark mode.

![The files of the Bulma 0.9.4 template in a Blazor project](../marketplace/screenshots/bulma-094-template-files.png)

### Bootstrap

**Bootstrap 5.3.9** downloads the Sass sources of [Bootstrap](https://getbootstrap.com) into `Styles/lib/bootstrap`, writes `Styles/theme.scss`, where
you set Bootstrap's variables, and `Styles/style.scss`, which imports the theme and Bootstrap, and compiles with LibSass. It also downloads Bootstrap's
JavaScript, `bootstrap.bundle.min.js`, into `wwwroot/js/lib`. Both are added to `libman.json`.

The ASP.NET Core project templates come with a compiled Bootstrap of their own, in `wwwroot/lib/bootstrap`, which their layout links (`App.razor` in
Blazor). `wwwroot/style.css` replaces it, as it has all of Bootstrap, so change the links:

- The stylesheet `~/lib/bootstrap/dist/css/bootstrap.min.css` becomes `~/style.css`.
- The script `~/lib/bootstrap/dist/js/bootstrap.bundle.min.js` becomes `~/js/lib/bootstrap.bundle.min.js`.

The copy in `wwwroot/lib` is then not used. [Cleanup VS template](#cleanup-vs-template), run before Initialize with, removes it.

### Pico CSS

**Pico CSS 2.1.1 (Dart Sass)** sets up the project with [Pico CSS](https://picocss.com), which styles the HTML elements with few classes: its Sass sources
go in `Styles/lib/pico` (and in `libman.json`), and `Styles/style.scss` uses it and is compiled with Dart Sass, as Pico is written with `@use`. Its settings,
such as `$theme-color` and `$enable-classes` (to style the elements only), are set with `@use "lib/pico/scss" as pico with (...)`, as the example in the
file shows.

### In a Blazor project

In a Blazor project (one with `.razor` files: a Blazor Web App, Blazor WebAssembly or a Razor class library with components), every template also writes
`Styles/blazor.scss`, with the default error and loading styles of the Blazor templates (`#blazor-error-ui`, `.blazor-error-boundary`, `.loading-progress`),
and imports it in `Styles/style.scss` after the framework, so that it comes after the framework's styles, as `app.css` does in the Blazor templates. Remove
those styles from `wwwroot/app.css`, or let Cleanup VS template remove `app.css`, and link `style.css` in `App.razor` instead.

## Commit the libraries

Commit `Styles/lib` with the project: the build compiles the Sass, and a build server that checks out the project needs the files of the framework.

<!-- navigation -->
---

[Up: Abstractions Sass Compiler](index.md) · [Next: Compiling in Visual Studio ›](compiling-in-visual-studio.md)
<!-- /navigation -->
