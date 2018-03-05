This filter will remove any elements matching the given selector(s).

## Usage/examples

Remove all img tags
```twig
{{ entry.body | retconRemove( 'img' ) }}
```

Remove all img and span tags
```twig
{{ entry.body | retconRemove( [ 'img', 'span' ] ) }}
```

Remove all elements with the classname ".foo"
```twig
{{ entry.body | retconRemove( '.foo' ) }}
```

## Parameters

**@selectors** Mixed  
String value or Array of string values   
Examples: `"p"` `".foo"` `"#bar"` `"div.baz"`