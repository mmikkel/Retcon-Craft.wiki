This filter will remove the parent node for any matching selectors (retaining all child nodes for both parent and affected element)

## Usage/examples

Unwrap all img tags
```twig
{{ entry.body | retconUnwrap( 'img' ) }}
```

Unwrap all img and span tags
```twig
{{ entry.body | retconUnwrap( [ 'img', 'span' ] ) }}
```

Unwrap all elements with the classname ".foo"
```twig
{{ entry.body | retconUnwrap( '.foo' ) }}
```

## Parameters

**@selectors** Mixed  
String value or Array of string values   
Examples: `"p"` `".foo"` `"#bar"` `"div.baz"`