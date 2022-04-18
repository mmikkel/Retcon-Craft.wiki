This filter will swap out the `src` attribute of any `<img>` tags with a 1x1 px, base64 encoded SVG, retaining the original image's aspect ratio. The original source will be put in a data attribute called `original`, and the class `lazy` will be applied. This makes it easy to implement [lazy loading](http://www.appelsiini.net/projects/lazyload), even for images embedded in Redactor fields.

Note that Retcon does _not_ queue up any JavaScript; you're free to use whatever you want for the actual lazy loading.  

## Usage

_Without parameters (default options)_
```twig
{{ entry.body | retconLazy }}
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

## Gotchas

Make sure to apply the **lazy** filter _after_ [transform](https://github.com/mmikkel/RetconHTML-Craft/wiki/Transform) if you're using both.  

### Native lazy loading

⚠️ **Don't use the `lazy` filter if you want to implement native lazy loading – for that, all you need is the [`attr`](https://github.com/mmikkel/Retcon-Craft/wiki/Attr) filter; i.e. something like this:**  
```twig
{{ entry.body | retconAttr('img', { loading: 'lazy' }) }}
```

### Resources
<https://github.com/aFarkas/lazysizes>  
<http://www.appelsiini.net/projects/lazyload>