**Replace** is a simple wrapper for ```preg_replace```.

## Usage

```jinja
{{ string|retconReplace('/\s*$/m') }}
```

```jinja
{{ string|retconReplace('/\s*$/m', '<br/>')|raw }}
```

## Parameters

**@pattern** String  
Pattern to search for

**@replace** String  
_Optional, default_ `''`