## Enable anchor link in WYSIWYG text format

1. `admin/config/content/ckeditor`
2. Edit the WYSIWYG profile
3. Under Editor Appearance, add the flag icon to the current toolbar, preferably with the other link icons.
4. `admin/config/content/formats/wysiwyg`
5. WYSIWYG Filter tab
6. We need to adjust the HTML attributes allowed on `a` elements: allow `a` without an `href`, and allow an `a` to have an `id`.
7. Change `a[!href|target|title],` to `a[href|target|title|id],`

## Make sure the sticky menu doesn't cover the anchor

A snipped of CSS in a custom styling module should handle this. 

```
/* ------------------- */
/* ANCHOR LINK FIX
/* ------------------- */

html {
  scroll-padding-top: 100px;
}
```