This is a community-edited staging ground for changes associated with each release that haven't yet been described on [livescript.net](http://livescript.net#changelog).

# 1.5.0

## Breaking changes

* The LHS of `[a, ..., b, c, d] = [1 2 3]` now behaves the same as `[a, ...m, b, c, d]` (See [#858](/gkz/LiveScript/issues/858).)
* To spread an operator over a list literal, the list must be preceeded with a splat. (See [#863](/gkz/LiveScript/issues/863).)

## Features

* REPL gains a saved history file and autocompletion for globals ([#695](/gkz/LiveScript/issues/695))
* Embedded source maps get generated when `requiring` a `.ls` file ([#786](/gkz/LiveScript/issues/786))
* `.json.ls` files are handled appropriately when `require`d ([#884](/gkz/LiveScript/issues/884))
* Class members are now assigned using the `ClassName.prototype.memberName = ` pattern that permits JS optimization tools to identify them as such ([#853](/gkz/LiveScript/issues/853))
* `[for x by y]` ([#837](/gkz/LiveScript/issues/837))
* `[.. for from i to j by k]` ([#859](/gkz/LiveScript/issues/859))

## Fixes

* Grouping of logical expressions in match cases ([#584](/gkz/LiveScript/issues/584))
* Bound binary operators ([#634](/gkz/LiveScript/issues/634))
* Yield inside for-let ([#749](/gkz/LiveScript/issues/749))
* Yield is callable ([#823](/gkz/LiveScript/issues/823))
* Error evaluating `.ls` files with source maps on ([#830](/gkz/LiveScript/issues/830))
* Windows path bug ([#835](/gkz/LiveScript/issues/835))
* Loop edge cases you are very unlikely to encounter ([#841](/gkz/LiveScript/issues/841))
* Heregexes ([#844](/gkz/LiveScript/issues/844))
* Autovivification with slices ([#847](/gkz/LiveScript/issues/847))
* Parsing error with nested comprehensions ([#854](/gkz/LiveScript/issues/854))
* Performance improvement for splat args ([#857](/gkz/LiveScript/issues/857))

# Post-1.5.0

(Up to date as of 03c6e6a)

## Fixes

* Anaphorization bugs ([#743](/gkz/LiveScript/issues/743), [#957](/gkz/LiveScript/issues/957))
* Report error for labelled and curried functions ([#751](/gkz/LiveScript/issues/751))
* Implicit `it` parameter not defined when used in object shorthand ([#899](/gkz/LiveScript/issues/899))
* Forking bug ([#916](/gkz/LiveScript/issues/916))
* `for in` lexing bug ([#923](/gkz/LiveScript/issues/923))
* `match` bug ([#926](/gkz/LiveScript/issues/926))
* REPL bugs ([#928](/gkz/LiveScript/issues/928), [#929](/gkz/LiveScript/issues/929))
* Binding access and object slices ([#930](/gkz/LiveScript/issues/930))
* Reporting source file line numbers ([#953](/gkz/LiveScript/issues/953))