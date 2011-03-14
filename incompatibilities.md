## behavior
- Assigning to a variable with `=` declares it on the _current_ scope. Use `:=` to modify variables declared on upper scopes.
- `===`/`!==`/`==`/`!=` each compiles as is.
- `super` represents the direct reference to the parent function rather than being a call. Use `super ...` (just `super` in Coffee) for full delegation.
- Nested comprehensions return flattened results.
- Within non-triple-quoted strings (`''`/`""`), newlines and indentations that follow them are ignored.

## keyword
- The roles of `in` and `of` have been swapped to keep the JS semantics.
- _yes_/_no_/_on_/_off_ are unreserved. Define your own or just use `true`/`false`.
- `switch`-`case`-`default` replaces `switch`-_when_-`else`.
- `for ever` replaces _loop_.
- `is not` replaces _isnt_.
- `void` replaces _undefined_.
- `~>` replaces _=>_.
- _when_ is removed. Use `a if b while c` instead of _a while c when b_.
- `it`/`that`/`fallthrough` are semi-reserved. They get special meanings depending on context.
- `eval`/`arguments` are keywords as per ES5.

## grammar
- `()` is always a call. `f () ->` means `f()(->)` (compile error in Coffee).
- `...` is prefix as per [harmony:spread](http://wiki.ecmascript.org/doku.php?id=harmony:spread).
- `and`/`or` close implicit calls. `f a or f b` means `f(a) || f(b)`.
- The range syntax (_x..y_) is removed.
- `?[` is removed in favor of the generalized form `?.[` (or `?.(`).
- Block comment is `/* */` rather than _### ###_.

## other
- CLIs are named __coco__ and __coke__ (to coexist with _coffee_ and _cake_).
- JavaScriptLint support is removed (for being pointless).
