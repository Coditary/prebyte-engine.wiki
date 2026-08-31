# Functions

## Native template functions

```txt
{{ fn greet(name) }}Hello {{ name }}{{ endfn }}
{{ greet("Ada") }}
```

Behavior:

1. definition emits no output
2. return value is rendered text string
3. available only after definition point

## Lua functions

```txt
{{ fn users() lua:block }}
return { { name = "Ada" }, { name = "Grace" } }
{{ endfn }}
```

Behavior:

1. return type can be scalar, list, object, bool, number, or null
2. usable in `if`, `set`, interpolation, and `for`

## Scope rules

1. function defined in file is visible from that point onward
2. later includes from that point can use it
3. function defined inside include stays local to that include

## Errors

1. call before definition fails
2. wrong arity fails
3. unknown function fails
4. native template function cannot act as iterable for `for`
