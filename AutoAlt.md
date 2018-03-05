This filter will add the _filename_ (sans extension) as `alt` tag to any images missing an alternative text.

## Usage

_Without parameters (default options)_
```twig
{{ entry.body | retconAutoAlt }}
```
```twig
{{ entry.body | retcon( 'autoAlt' ) }}
```
```twig
{{ craft.retconHtml.autoAlt( entry.body ) }}
```

_With overwrite set to `true`_
```twig
{{ entry.body | retconAutoAlt( true ) }}
```

## Parameters

**@overwrite** Boolean  
If `true`, _all_ alt tags are overwritten  
_Optional, default_ `false`