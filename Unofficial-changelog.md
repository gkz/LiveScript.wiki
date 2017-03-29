This is a community-edited staging ground for changes associated with each release that haven't yet been described on [livescript.net](http://livescript.net#changelog).

# 1.5.0

## Breaking changes

* The LHS of `[a, ..., b, c, d] = [1 2 3]` now behaves the same as `[a, ...m, b, c, d]` (See #858.)
* To spread an operator over a list literal, the list must be preceeded with a splat. (See #863.)

## Features

* REPL gains a saved history file and autocompletion for globals (#695)
* Embedded source maps get generated when `requiring` a `.ls` file (#786)
* `.json.ls` files are handled appropriately when `require`d (#884)
* Class members are now assigned using the `ClassName.prototype.memberName = ` pattern that permits JS optimization tools to identify them as such (#853)
* `[for x by y]` (#837)
* `[.. for from i to j by k]` (#859)

## Fixes

* #584 (grouping of logical expressions in match cases)
* #634 (bound binary operators)
* #749 (yield inside for-let)
* #823 (yield is callable)
* #830 (error evaluating `.ls` files with source maps on)
* #835 (windows path bug)
* #841 (loop edge cases you are very unlikely to encounter)
* #844 (heregexes)
* #847 (autovivification with slices)
* #854 (parsing error with nested comprehensions)
* #857 (performance improvement for splat args)

# Post-1.5.0