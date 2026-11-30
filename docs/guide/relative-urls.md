---
order: 70
summary: A url() is written to the CSS as it is in the Sass, unless rewriteUrls rewrites a relative one from the Sass file.
---
# Relative urls

<!-- navigation -->
[Abstractions Sass Compiler](index.md) › Relative urls
<!-- /navigation -->

By default, a `url()` is written to the CSS as it is in the Sass, as other Sass compilers do. A relative url is then relative to the CSS file, so write it
from where the CSS ends up, or use a path that starts with `/`:

```scss
// Styles/site.scss, compiled to wwwroot/css/site.css
.logo { background: url(../images/logo.png); }   // wwwroot/images/logo.png
.hero { background: url(/images/hero.jpg); }      // from the root of the site
```

## rewriteUrls

Set `rewriteUrls` to `true`, for a file in `sassconfig.json` or for every file in `sassconfig.json.defaults`, to write relative urls from the Sass file
instead. The compiler then rewrites them to be relative to the CSS file:

```json
[
  {
    "inputFile": "wwwroot/styles/site.scss",
    "outputFile": "wwwroot/css/site.css",
    "rewriteUrls": true
  }
]
```

With that, `url(images/logo.png)` in `wwwroot/styles/site.scss` becomes `url(../styles/images/logo.png)` in the CSS. The query and fragment of a url are
kept, and urls that start with `/` or `#`, or have a scheme (`data:`, `https:`), are never changed. The compiled CSS does not say which file a url came
from, so a url in an imported partial is read as relative to the main Sass file, not to the partial.

Libraries such as Font Awesome and Bootstrap Icons write their urls relative to the CSS, so leave `rewriteUrls` off for them.

<!-- navigation -->
---

[‹ Previous: Icon fonts](icon-fonts.md) · [Up: Abstractions Sass Compiler](index.md) · [Next: The agent skill ›](agent-skill.md)
<!-- /navigation -->
