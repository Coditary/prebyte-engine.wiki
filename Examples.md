# Examples

## Greeting

```txt
Hello {{ name }}
```

## Include + conditional

```txt
{{ include "partials/header" }}
{{ if enabled }}Enabled{{ else }}Disabled{{ endif }}
```

## Loop

```txt
{{ for item in items }}{{ loop.index }}={{ item }};{{ else }}empty{{ endfor }}
```

## Native function

```txt
{{ fn greet(name) }}Hello {{ name }}{{ endfn }}
{{ greet("Ada") }}
```

## Lua function

```txt
{{ fn users() lua:block }}
return { { name = "Ada" }, { name = "Grace" } }
{{ endfn }}

{{ for user in users() }}{{ user.name }};{{ endfor }}
```

## Builtins

```txt
{{ __DATE__ }}
{{ __FILENAME__ }}
{{ __UUID__ }}
```
