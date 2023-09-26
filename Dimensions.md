The **dimensions** filter adds missing `width` and `height` attributes to image nodes (if they are missing).  

Only local source images are supported.  

## Usage/examples

```twig
{{ entry.body | retconDimensions }}
```

```twig
{{ entry.body | retconDimensions('figure img') }}
```

## Parameters

**@selectors** Mixed  
String value or Array of string values   
Examples: `"p"` `".foo"` `"#bar"` `"div.baz"`