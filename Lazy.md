This filter will swap out the `src` attribute of any `<img>` tags with a 1x1 px, base64 encoded SVG, retaining the original image's aspect ratio. The original source will be put in a data attribute called `original`, and the class `lazy` will be applied. This makes it easy to implement [lazy loading](http://www.appelsiini.net/projects/lazyload), even for images embedded in Redactor fields.

Note that Retcon does _not_ queue up any JavaScript; you're free to use whatever you want for the actual lazy loading.

## Usage

_Without parameters (default options)_
```twig
{{ entry.body | retconLazy }}
```
```twig
{{ entry.body | retcon( 'lazy' ) }}
```
```twig
{{ craft.retconHtml.lazy( entry.body ) }}
```

_With custom class and data attribute names_
```twig
{{ entry.body | retconLazy( 'img', 'myLazyClass', 'orgsrc' ) }}
```

## Parameters

**@selector** string|string[]  
String value or array of string values. _Optional, default_ `"img"`  

**@className** string
_Optional, default_ `"lazy"`

**@attributeName** string  
_Optional, default_ `"original"`

## Tips

Make sure to apply the **lazy** filter _after_ [transform](https://github.com/mmikkel/RetconHTML-Craft/wiki/Transform) if you're using both.

### Resources

<http://www.appelsiini.net/projects/lazyload>