S2’s customizable styles make it easy to change your site’s appearance.

## What is a Style?

From a technical perspective, a style is a directory containing several files.
It must be placed in the `_styles` directory,
after which the style will be available for selection in the [control panel](Control-Panel#configuration).

For example, let’s examine the zeta style included in the S2 distribution.
It consists of the following files:

```
_styles/
├─ zeta/
│  ├─ favicon.ico
│  ├─ script.js
│  ├─ site.css
│  └─ zeta.php  # Asset description
```

The only mandatory file in a style is `_styles/<style_name>/<style_name>.php`—in this case, `zeta.php`.
It contains a style description that must be created via the `AssetPack` object:

```php
<?php

declare(strict_types=1);

use S2\Cms\Asset\AssetPack;

return (new AssetPack(__DIR__))
    ->addMeta('<meta name="viewport" content="width=device-width, initial-scale=1">')
    ->addCss('site.css', [AssetPack::OPTION_MERGE])
// Here is an example how to add Google Analytics code:
//    ->addHeadJs('https://www.googletagmanager.com/gtag/js?id=...', [AssetPack::OPTION_ASYNC])
//    ->addHeadInlineJs("<script>  window.dataLayer = window.dataLayer || [];\n  function gtag(){dataLayer.push(arguments);}\n  gtag('js', new Date());\n  gtag('config', '...');</script>")
    ->addJs('script.js', [AssetPack::OPTION_MERGE, AssetPack::OPTION_DEFER])
    ->setFavIcon('favicon.ico')
;
```

Regular CSS and JS files should be included using `addCss` и `addJs`.
`AssetPack::OPTION_MERGE` means all styles and scripts will be combined into shared files.
The example above also demonstrates how to integrate Google Analytics.

CSS (and JS files added via addHeadJs) are inserted into the `<!-- s2_styles -->` placeholder,
typically located in the `<head>` section of [templates](Templates).
Other JS files are inserted into the `<!-- s2_scripts -->` placeholder,
usually placed at the end of the page body.

If asset paths start with `http://` or `https://`, they are included as-is (considered external resources).
Absolute paths (starting with /) remain unchanged (local domain paths).
For all other cases, the asset path is prefixed with `_styles/<style_name>/` (current style directory),
allowing short filenames for local files.


## HTML Page Generation with Templates and Views

The S2’s simplified workflow regarding templates and views is as follows:
1. **Parse the URL** and determine the page structure (identify its components).
2. **Query the database** to retrieve page components (menus, link lists, etc.).
3. **Generate HTML** for each component.

**Step 1.** Each page has a designated template.
[Templates](Templates) are PHP files that contain global HTML markup and placeholders (e.g., `<!-- s2_menu -->`),
which define where components should appear.
Placeholders resemble HTML comments to prevent them from being visible if unresolved.

**Step 2.** S2 fetches the necessary data for each component.

**Step 3.** [Views](Views) (also PHP files) generate HTML for specific page fragments (e.g., a menu or widget).
S2 passes the retrieved data to the corresponding view and uses the output to build the final page.
Not every placeholder requires a view
(e.g., `<!-- s2_site_title -->` is used for the `<title>` tag and contains no HTML).


## Creating New Styles

New styles are best developed by modifying existing ones.
Copy an existing style directory and modify its CSS to achieve your desired visual appearance.


## Overriding Templates and Views

- Default templates are located in `_include/templates/`.
- Default views are stored in `_include/views/`.

If your design requires different HTML markup:

- Place a modified template in `_styles/<style_name>/templates/` (same filename as the original).
- Override views by placing them in `_styles/<style_name>/views/`.