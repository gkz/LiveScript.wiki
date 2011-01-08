## nondeclaring assign `:=`
Assigns to an existing variable without declaring a new one.

    $ coco -bpe 'a = 1; -> a := 1; b = 2'
    var a;
    a = 1;
    (function(){
      var b
      a = 1;
      return b = 1;
    });

    $ coco -bpe 'a := 1'
    SyntaxError: assignment to undeclared variable: a

## conditional assignments `&& +=`
Any assignment operator can be conditional when prefixed with `&&`, `||` or `?`.

    $ coco -bpe 'a.b |||= c.d ?= e'
    var _ref;
    a.b || (a.b |= (_ref = c.d) != null ? _ref : c.d = e);

## destructuring into properties `x[a, b]= y` `x{a, b} = y`

    $ coco -bpe 'x[a, b] = y'
    x[a] = y[0], x[b] = y[1];
    
    $ coco -bpe 'x{a, b} = y'
    x.a = y.a, x.b = y.b;

## modifying access `.=`
Compound assignments for accessor and indexer.

    $ coco -bpe 'location.href.=replace /^http:/, "https:"'
    location.href = location.href.replace(/^http:/, "https:");

    $ coco -bpe 'a[=0]'
    a = a[0];

- Is at same precedence as `.`.
- Consumes all property/call chains to the right.

## binding access `&.`
Retrieves an object's method as _bound_ to that object.

    $ coco -e 'm = "abc"&.toString; console.log m()'
    abc

    $ coco -bpe 'o&.m'
    var _ref, __bind = function(me, fn){ return function(){ return fn.apply(me, arguments) } };
    __bind(o.m, o);

## multi-access `x[a, b]`
Postfix brackets can take multiple arguments, in which case they collect retrieved values into an array.

    $ coco -bpe 'x[a, b]'
    [x[a], x[b]];

## index star `[*]`
An asterisk at the beginning of an indexer represents the length of the indexee.

    $ coco -bpe 'a[*] = b'
    a[a.length] = b;

    $ coco -bpe 'arr()[* - 1]'
    var _ref;
    (_ref = arr())[_ref.length - 1];

    $ coco -bpe '{(* >> 1): mid} = a'
    var mid;
    mid = a[a.length >> 1];

## bracketless indexing `x.0` `y'+'`

    $ coco -bpe 'x.0."1"."#{2}".(3)4;  y'+';  z"<#{@}>"'
    x[0]["1"]["" + 2][3][4];
    y['+'];
    z["<" + this + ">"];

## implicit argument `it`
Represents the first argument of the current function, like in [Groovy](http://groovy.codehaus.org)'s closure.
Available only when the function omits argument declarations.

    $ coco -bpe 'I = -> it'
    var I;
    I = function(it){
      return it;
    };

## arguments shorthand `@@`

    $ coco -bpe '@@0 @@'
    arguments[0](arguments);

## parenless call `do`
A unary operator that calls a function, helping you write less parentheses.

    $ coco -bpe 'do f; do ->'
    f();
    (function(){}());

    $ coco -bpe 'do (a = 1, b) ->'
    (function(a, b){}(1, b));

Can also mark a series of indented lines as arguments when placed right before them.

    $ coco -bsp
    f do
      0
      1
    
    f(0, 1);

## function declaration `function f ->`
Creates a named function using JS's function statement, without touching the nasty [JScript bug](http://kangax.github.com/nfe/).

    $ coco -bpe 'function f -> it'
    function f(it){
      return it;
    }

    $ coco -bpe 'f = function -> it'
    var f;
    f = (function(){
      function f(it){
        return it;
      }
      return f;
    }());

## property importing `import` `import all`
Infix operators that copy properties from left to right and return the right operand.
Optimized to a series of assignments if the right operand of `import` is an object literal.

    $ coco -bpe 'x import y import all z'
    var __importAll = function(obj, src){
      for (var key in src) obj[key] = src[key];
      return obj;
    }, __import = function(obj, src){
      var own = Object.prototype.hasOwnProperty;
      for (var key in src) if (own.call(src, key)) obj[key] = src[key];
      return obj;
    };
    __importAll(__import(x, y), z);

    $ coco -bpe 'w = x import {y, (z)}'
    var w;
    w = (x.y = y, x[z] = z, x);

- `<<<` and `<<<<` are also available as their aliases.

## cloning `o{}`
An object literal placed immediately after a value creates a prototypal child of that value and imports the properties specified in the object into it.

    $ coco -e 'a = [0]; console.log [o = a{1}, o.0, o.concat 2]'
    [ [ 1 ], 0, [ [Circular], 2 ] ]
    
    $ coco -bpe 'child = parent{key: val, +flag}'
    var child, _ref, __clone = function(it){
      function fn(){ if (this.__proto__ !== it) this.__proto__ = it }
      return fn.prototype = it, new fn;
    };
    child = (_ref = __clone(parent), _ref.key = val, _ref.flag = true, _ref);

## simple class
Our `class` defines the constructor as a bare function and properties (prototype members) as bare objects, both on top level under the class block.

In short,
    class C
      -> ### constructor ###
      {\property}
      other code
is a syntax sugar for
    do ->
      function C -> ### constructor ###
      C.displayName = 'C'
      C.prototype import {'property'}
      other(code)
      C

The constructor:
- receives `displayName` property, which is useful for debugging and such.
- can be _bound_ using `=>` to be `new`-free, just like native `Array` which works with or without `new`.

    $ coco -bsp
    class exports.C extends P
      ### constructor ###
      -> super ...

      ### any code ###
      private = 42
      @static = -> private

      ### properties ###
      member: 'U'
      method: -> super @member, B.static()

    Bound = class then =>


    var C, Bound, __extends = function(sub, sup){
      function ctor(){} ctor.prototype = (sub.superclass = sup).prototype;
      return (sub.prototype = new ctor).constructor = sub;
    };
    exports.C = C = (function(_super){
      /* constructor */
      var private, _proto = __extends(C, _super).prototype;
      function C(){
        C.superclass.apply(this, arguments);
      } C.displayName = 'C';
      /* any code */
      private = 42;
      C.static = function(){
        return private;
      };
      /* properties */
      _proto.member = 'U';
      _proto.method = function(){
        return C.superclass.prototype.method(this.member, B.static());
      };
      return C;
    }(P));
    Bound = (function(){
      var _proto = Bound.prototype;
      function _ctor(){} _ctor.prototype = _proto;
      function Bound(){
        var _this = new _ctor;
        return _this;
      } Bound.displayName = 'Bound';
      return Bound;
    }());

## plucking `delete`
If used in an expression, `delete` returns the original value as opposed to the useless
[JS behavior](http://people.mozilla.org/~jorendorff/es5.html#sec-11.4.1).

    $ bin/coco -bpe 'ov = delete o.v; delete x'
    var ov, _ref;
    ov = (_ref = o.v, delete o.v, _ref);
    delete x;

## loop in range `for` `from` `to` `til` `by`
A generic way to loop within certain numeric ranges.

    $ coco -bpe 'for i from x to y then'
    var i, _to;
    for (i = x, _to = y; i <= _to; ++i) {}

    $ coco -bpe 'for i from x til y then'
    var i, _to;
    for (i = x, _to = y; i < _to; ++i) {}

    $ coco -bpe 'for i from x to y by -1 then'
    var i, _to;
    for (i = x, _to = y; i >= _to; --i) {}

    $ coco -bpe 'for i from x to y by z then'
    var i, _step, _to;
    for (i = x, _to = y, _step = z; _step < 0 ? i >= _to : i <= _to; i += _step) {}

    $ coco -bpe 'for i from x then'
    var i, _to;
    for (i = 0, _to = x; i < _to; ++i) {}

- `to` for inclusive, `til` for exclusive.
- `by` optionally specifies the step value.
- `from x` is a shorthand for `from 0 til x`.

## loop away `for ever`
An empty version of `for` that loops forever.

    $ coco -bpe 'continue for ever'
    for (;;) {}

## loopy call
Direct calls (such as `do ->`) within `for` body act like `[].map`, capturing loop variables efficiently.

    $ coco -bpe 'r = for k, [a, b] in o then do => k + a + b'
    var a, b, k, r, _this = this;
    r = (function(){
      var _ref, _ref2, _fn = function(k, _arg){
        var a, b;
        a = _arg[0], b = _arg[1];
        return k + a + b;
      }, _results = [];
      for (k in _ref = o) {
        _ref2 = _ref[k], a = _ref2[0], b = _ref2[1];
        _results.push(_fn(k, _ref2));
      }
      return _results;
    }());

## any-instanceof `instanceof []`
A bare array to the right of `instanceof` is expanded into `or` chains.

    $ coco -bpe 'o instanceof [C, K]'
    o instanceof C || o instanceof K;

## dynakey `{(a+b): c}` `{"#{key}": val}`
Property names within object literals can be dynamically set using parentheses or interpolated strings.

    $ coco -bpe 'o = {(paren): 1, "#{string}": 2, (shorthand = 3)}'
    var shorthand, o, _obj, _ref;
    o = (_obj = {}, _obj[(paren)] = 1, _obj["" + string] = 2, _obj[_ref = shorthand = 3] = _ref, _obj);

## object splat `{...o}`
Mixes an object's own properties into the created object.

    $ coco -bpe 'O = {...o, ...(o.o), o}'
    var O, _obj, __import = function(obj, src){
      var own = Object.prototype.hasOwnProperty;
      for (var key in src) if (own.call(src, key)) obj[key] = src[key];
      return obj;
    };
    O = (_obj = {}, __import(_obj, o), __import(_obj, o.o), _obj.o = o, _obj);

## flagging shorthand `{+x, -y}`

    $ coco -bpe '{+x, -y}'
    ({
      x: true,
      y: false
    });

<https://github.com/jashkenas/coffee-script/issues/885>

## switching `switch` `case` `default`
`switch` (as in JS) with multiple conditions and auto `break` insertions.

    $ coco -bsp
    switch x
    case 1      then 2
    case [3, 4] then 5
    case 6      then 7; fallthrough
    default 8

    switch (x) {
    case 1:
      2;
      break;
    case 3:
    case 4:
      5;
      break;
    case 6:
      7;
      /* fallthrough */
    default:
      8;
    }

Basically the same as switch-when-else in original, except ours:

- requires less indentation:
  `case`/`default` are placed at the same level as `switch`.
- supports falling through:
  If the last expression of `case` block is `fallthrough`,
  inserts `/* fallthrough */` instead of `break`.

## anaphoric if/while/switch-case `that`
Each `that` in those blocks implicitly refers to the condition value.

    $ coco -bsp
    that if a
    
    that while b
    
    switch c case d then that

    switch case e then that


    var that;
    if (that = a) {
      that;
    }
    while (that = b) {
      that;
    }
    switch (that = c) {
    case d:
      that;
    }
    switch (false) {
    case !(that = e):
      that;
    }

## assignment defaults `(o || {}) ->` `[a ? b] = c`
You can specify a default value to each formal argument or destructuring target, using one of logical operators (`?` `||` `&&`).

    $ coco -bpe '(o || {}) -> [@a ? b] = c'
    (function(o){
      var _ref;
      o || (o = {});
      return this.a = (_ref = c[0]) != null ? _ref : b, c;
    });

- `=` can be used for function parameters instead of `?`.

## word literal `\plus` `\+`
Simple strings without whitespace can be written by prefixing a backslash rather than enclosing with single quotes.

    $ coco -bpe '\\ + \" + \word + \"'
    '\' + '"' + 'word' + '"';

Note that some closing symbols (`)` `]` `}` `,` `;`) are disallowed after the first character, so that you can naturally write:

    say \YES, \NO;

## quoted words `<[ q w ]>`
Syntax sugar for a bracketted list of strings, either as an array or indexer.

    $ coco -bpe 'f <[ array of strings ]>'
    f(["array", "of", "strings"]);

    $ coco -bpe 'o<[ property names ]>'
    [o['property'], o['names']];

## thisplat `f(...)`
A shorthand to delegate the current context to a function.

    $ coco -bpe 'f ...'
    f.apply(this, arguments);

## undefined literal `void`
A literal that compiles to an `undefined` value.

## numbers with variable radix `25rCoco`
Borrowing from Smalltalk, numbers can have any base between 2 to 36 in the form RRrXXX.

    $ coco -bpe '[2r101010, 8r52, 36r16]'
    [42, 42, 42];

## primitive sequences `0 1`
Commas between primitive values are optional.

      $ coco -bpe '[null true 1 "2"]'
      [null, true, 1, "2"];

## yada yada yada
    $ coco -e '...'
    Error: stub code executed
