S2 views are PHP files that generate HTML for specific page fragments (e.g., a menu or widget).
S2 passes corresponding variables to a view and uses the output to build the final page.

Views can contain arbitrary PHP code, though it is recommended to limit the code
only to what is directly related to HTML generation.

No templating engines are used for views, so when outputting content,
you must manually handle escaping special characters in an HTML context to prevent XSS vulnerabilities.

From the perspective of overriding, views are of two types:
- *Global views* – defined in the `_include` folder and overridden in the [style](Styles) folder.
They cannot be overridden by [extensions](Extensions), because, if such an operation were allowed,
it would be unclear which extension should take precedence
when multiple extensions attempt to override the same global view.
- *Extension-level* views – for their rendering, the directory must be explicitly specified
in an extension code when calling `Viewer::render()`. These can also be overridden in [styles](Styles).