    $ coffee -v
    CoffeeScript version 1.1.0-pre

## unmatched unindentations
    $ coffee -se
    if 0
      if 0
        console.log 1
       console.log  2
      console.log   3

    3

## implicit object quirks
    $ coffee -ne 'f a: b, 2 * c'
    Error: Parse error on line 1: Unexpected 'MATH'

    $ coffee -bsp
    a: b: c
    d: e

    ({
      a: {
        b: c,
        d: e
      }
    });

## global leak
    $ coffee -pe 'a ?= 1'
    (function() {
      typeof a != "undefined" && a !== null ? a : a = 1;
    }).call(this);
