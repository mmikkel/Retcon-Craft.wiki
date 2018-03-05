**Attr** is a powerful filter which enables you to add, add to, replace or remove attributes for one or more selectors.

## Usage/examples

Set class for all p tags (will remove any existing classes)
```twig
{{ entry.body | retconAttr( 'p', { 'class' : 'someClass' } ) }}
```

Add a class for all p tags (will not remove any existing classes)
```twig
{{ entry.body | retconAttr( 'p', { 'class' : 'someClass' }, false ) }}
```

Add a class to several selectors at once
```twig
{{ entry.body | retconAttr( [ '.foo', '.bar' ], { 'class' : 'someClass' } ) }}
```

Remove inline styles for all elements
```twig
{{ entry.body | retconAttr( '*', { 'style' : false } ) }}
```

Add multiple attributes
```twig
{{ entry.body | retconAttr( '.foo', { 'class' : 'bar', 'data-baz' : 'qux' } ) }}
```

Add an attribute without a value  
```twig
{{ entry.body | retconAttr( 'script', { 'async' : true } ) }}
```

Remove attributes
```twig
{{ entry.body | retconAttr( 'img', { 'width' : false, 'height' : false } ) }}
```

## Parameters

**@selectors** Mixed  
String value or Array of string values   
Examples: `"p"` `".foo"` `"#bar"` `"div.baz"`

**@attributes** Array  
Associative Array of attributes and attribute values.  
_Tip: Set attribute value to `false` or `null` to remove the attribute._

**@overwrite** Boolean  
_Optional, default_ `true`  
If `true`, any existing attribute values will be replaced. If `false`, attribute values will be added.