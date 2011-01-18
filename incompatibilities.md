## behavior
- Assigning to a variable with `=` declares it on the _current_ scope. Use `:=` to modify variables declared on upper scopes.
- `===`/`!==`/`==`/`!=` each compiles as is.
- `super` represents the direct reference to the parent function rather than being a call. Use `super ...` (just `super` in Coffee) for a simple delegation.
- Nested comprehensions returns flattened results.

## keyword
- The roles of `in` and `of` have been swapped to keep the JS semantics.
- _yes_/_no_/_on_/_off_ are not reserved. Define your own or just use `true`/`false`.
- _undefined_ is not reserved.
- `switch`-`case`-`default` replaces `switch`-_when_-`else`.
- `for ever` replaces _loop_.
- _when_ is removed. Write `a if b while c` instead of `a while c when b`.
- _isnt_ is removed. Use `is not` instead.
- `it`/`that`/`fallthrough` are semi-reserved. They get special meanings depending on context.

## grammar
- `()` is always a call. `a() ->` means `a()(->)` (compile error in Coffee).
- `...` is prefix as per [harmony:spread](http://wiki.ecmascript.org/doku.php?id=harmony:spread).
- `and`/`or` close implicit calls.
- The range syntax (_x..y_) is removed.

## other
- CLIs are named __coco__ and __coke__ (to coexist with _coffee_ and _cake_).
- JavaScriptLint support is removed (for being pointless).
