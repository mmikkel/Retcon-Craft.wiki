Convert/change tag types/names (e.g. `<p>` to `<span>`), or remove tag(s) completely, retaining content (like an inverse `striptags`!).

## Usage/examples

Convert all `<p>` tags to `<span>`
```twig
{{ entry.body | retconChange( 'p', 'span' ) }}
```

Convert all `<div>` and `<span>` tags to `<p>`
```twig
{{ entry.body | retconChange( [ 'div', 'span' ], 'p' ) }}
```

Change all elements with the classname ".foo" to `<div>`
```twig
{{ entry.body | retconChange( '.foo', 'div' ) }}
```

Remove all `<em>` tags, retaining their content
```twig
{{ entry.body | retconChange( 'em', false ) }}
```

Remove all `<em>` and `<strong>` tags, retaining their content
```twig
{{ entry.body | retconChange( ['em', 'strong'], false ) }}
```

Remove the tag for all elements with a classname `.foo`, retaining their content
```twig
{{ entry.body | retconChange( '.foo', false ) }}
```

## Parameters

**@selectors** Mixed  
String value or Array of string values   
Examples: `"p"` `".foo"` `"#bar"` `"div.baz"`  

**@toTag** Mixed  
String value for the tag type you want to convert to, or `false` (or `null`) to remove tag
Examples: `"p"` `"div"` `"span"`, `false`, `null`