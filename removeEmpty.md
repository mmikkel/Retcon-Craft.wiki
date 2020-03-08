**removeEmpty** attempts to remove nodes without any content.  

## Usage/examples

Remove all empty nodes
```twig
{{ entry.body | retconRemoveEmpty }}
```

Remove empty paragraphs
```twig
{{ entry.body | retconRemoveEmpty('p') }}
```

Remove empty paragraphs, including `<br/>` tags
```twig
{{ entry.body | retconRemoveEmpty('p', true) }}
```
```

## Parameters

**@selectors** Mixed  
String value or Array of string values   
Examples: `"p"` `".foo"` `"#bar"` `"div.baz"`

**@removeBr** Boolean (default `false`)  
Remove or retain `<br/>` tags  