## behavior
- Assigning to a variable with `=` declares it on the _current_ scope. Use `:=` to modify variables declared on upper scopes.
- The roles of `in` and `of` have been swapped to keep the JS semantics.
- The range syntax (_x..y_) is removed.
- `===`/`!==`/`==`/`!=` each compiles as is.
- `...` is prefix.
- `super` represents the direct reference to the parent function rather than being a call. Use `super ...` (just `super` in Coffee) for a simple delegation.
- Nested comprehensions returns flattened results.
- `and`/`or` close implicit calls.

## keyword
- The roles of `in` and `of` have been swapped to keep the JS semantics.
- _yes_/_no_/_on_/_off_ are not reserved. Define your own or just use `true`/`false`.
- _undefined_ is not reserved.
- `switch`-`case`-`default` replaces `switch`-_when_-`else`.
- `for ever` replaces _loop_.
- _when_ is removed. Write `a if b while c` instead of `a while c when b`.
- _isnt_ is removed. Use `is not` instead.

## grammar
- `()` is always a call, thus `a() ->` means `a()(->)` (compile error in Coffee).

## other
- The binaries are named __coco__ and __coke__ (to coexist with _coffee_ and _cake_).
- JavaScriptLint support is removed (for being pointless).
