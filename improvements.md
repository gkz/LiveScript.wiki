## Size / Speed
<table><tr><td><pre>
$ git log -1 --oneline
9e4fa02 CoffeeScript 1.1.1

$ ls -sk extras/co*.js
160 extras/coffee-script.js

$ cake loc
2418

$ cake bench
Lex     1597 ms (21836 tokens)
Rewrite  220 ms (24350 tokens)
Parse    293 ms
Compile  193 ms (132096 chars)
total   2303 ms
</pre></td><td><pre>
$ git log -1 --oneline
7e5344b 0.5.3

$ ls -sk extras/co*.js
132 extras/coco.js

$ coke loc
2322

$ coke bench
Lex      421 ms (23770 tokens)
Rewrite  170 ms (27709 tokens)
Parse    187 ms (24085 nodes)
Compile  193 ms (140362 chars)
TOTAL    971 ms
</pre></td></tr></table>

## Temporary Variables
Coco uses them more wisely than Coffee, making generated code cleaner and/or faster.
<table>
<tr><td><pre>
$ coffee -bpe '[i for i in a]'
var i;
[
  (function() {
    var _i, _len, _results;
    _results = [];
    for (_i = 0, _len = a.length; _i &lt; _len; _i++) {
      i = a[_i];
      _results.push(i);
    }
    return _results;
  })()
];
</pre></td><td><pre>
$ coco -bpe '[i for i of a]'
var i;
[
  (function(){
    var _i, _ref, _len, _results = [];
    for (_i = 0, _len = (_ref = a).length; _i &lt; _len; ++_i) {
      i = _ref[_i];
      _results.push(i);
    }
    return _results;
  }())
];
</pre></td></tr>
<tr><td><pre>
$ coffee -bpe 'a &lt; b() &lt; c; d > e() > f'
var _ref, _ref2;
(a &lt; (_ref = b()) && _ref &lt; c);
(d > (_ref2 = e()) && _ref2 > f);
</pre></td><td><pre>
$ coco -bpe 'a &lt; b() &lt; c; d > e() > f'
var _ref;
a &lt; (_ref = b()) && _ref &lt; c;
d > (_ref = e()) && _ref > f;
</pre></td></tr>
<tr><td><pre>
$ coffee -bpe '=> this'
var __bind = function(fn, me){ ... };
__bind(function() {
  return this;
}, this);
</pre></td><td><pre>
$ coco -bpe '~> this'
var _this = this;
(function(){
  return _this;
});
</pre></td></tr>
<tr><td><pre>
$ coffee -bpe 'r = for k of o then arguments'
var k, r;
r = (function() {
  var _results;
  _results = [];
  for (k in o) {
    _results.push(arguments);
  }
  return _results;
}).apply(this, arguments);
</pre></td><td><pre>
$ coco -bpe 'r = for k in o then arguments'
var k, r;
r = (function(_args){
  var _results = [];
  for (k in o) {
    _results.push(_args);
  }
  return _results;
}(arguments));
</pre></td></tr>
</table>

## Compile Errors

### variable safety

    $ coffee -bpe 'Math += 1'
    Math += 1;

    $ coco -bpe 'Math += 1'
    SyntaxError: assignment to undeclared variable "Math" on line 1

### duplicate name

    $ coffee -bpe 'a:1, a:2'
    ({
      a: 1,
      a: 2
    });

    $ coco -bpe 'a:1, a:2'
    SyntaxError: duplicate property name "a" on line 1

### line number

    $ coffee -bpe 'x = (return)'
    SyntaxError: cannot use a pure statement in an expression.
    ...

    $ coco -bpe 'x = (return)'
    SyntaxError: inconvertible statement on line 1
    ...

### space/tab contamination

    $ cat space_tab.coffee
    if 0
            console.log 1
            console.log 2

    $ coffee space_tab.coffee
    2

    $ coco space_tab.coffee
    Failed at: space_tab.coffee

    SyntaxError: contaminated indent %09 on line 2

### misdentation

    $ cat misdent.coffee
    if 0
        console.log 1
      console.log 2

    $ coffee misdent.coffee
    2

    $ coco misdent.coffee
    Failed at: misdent.coffee

    SyntaxError: unmatched dedent (2 for 4) on line 3

### invalid call

    $ coffee -bpe '[]()'
    []();

    $ coco -bpe '[]()'
    SyntaxError: invalid callee on line 1

### invalid regex
    $ coffee -bpe '/+/'
    /+/;

    $ coco -bpe '/+/'
    SyntaxError: Invalid regular expression: /+/: Nothing to repeat on line 1

### invalid identifier

    $ coffee -bpe '＄= 1'
    var ＄;
    ＄ = 1;

    $ coco -bpe '＄= 1'
    Error: Parse error on line 1: Unexpected '＄'

    $ node -e '＄= 1'

    undefined:1

    ^
    SyntaxError: Unexpected token ILLEGAL

### invalid operand

    $ coffee -bpe '0 instanceof 1'
    0 instanceof 1;

    $ coco -bpe '0 instanceof 1'
    SyntaxError: invalid instanceof operand on line 1

    $ node -e '0 instanceof 1'

    undefined:1

    ^
    TypeError: Expecting a function in instanceof check, but got 0


## Syntax Consistency

### `@foo` ⇔ `this.foo`
<table>
<tr><td><pre>
$ coffee -bpe '{@foo}'
({
  foo: this.foo
});

$ coffee -bpe '{this.foo}'
Error: Parse error on line 1: Unexpected 'THIS'
...

</pre></td><td><pre>
$ coco -bpe '{@foo}'
({
  foo: this.foo
});

$ coco -bpe '{this.foo}'
({
  foo: this.foo
});
</pre></td></tr>
</table>

### implicit call/object interaction
<table>
<tr><td><pre>
$ coffee -bpe 'f k: v, a + b'
Error: Parse error on line 1: Unexpected '+'
...


$ coffee -bpe 'k: f a, ->'
Error: Parse error on line 1: Unexpected ','
...

</pre></td><td><pre>
$ coco -bpe 'f k: v, a + b'
f({
  k: v
}, a + b);

$ coco -bpe 'k: f a, ->'
({
  k: f(a, function(){})
});
</pre></td></tr>
<tr><td><pre>
$ coffee -bps
f
  k: v
  a

f({
  k: v
}, a);

$ coffee -bps
f
  a
  k: v

Error: Parse error on line 2: Unexpected 'INDENT'
...

</pre></td><td><pre>
$ coco -bps
f do
  k: v
  a

f({
  k: v
}, a);

$ coco -bps
f do
  a
  k: v

f(a, {
  k: v
});
</pre></td></tr>
</table>

### line continuation
<table>
<tr><td><pre>
$ coffee -bps
  if a then b
       else c

Error: Parse error on line 1: Unexpected 'INDENT'
...
</pre></td><td><pre>
$ coco -bps
  if a then b
       else c

if (a) {
  b;
} else {
  c;
}
</pre></td></tr>
</table>
