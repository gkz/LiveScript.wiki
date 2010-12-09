### Size/Speed

      $ git log -1 --format=oneline
      fa53a4c057324a3488e4f2e96d9cf4ed747fed65 CoffeeScript 0.9.6

      $ ls -s extras/coffee-script.js
      168 extras/coffee-script.js

      $ cake loc
      2312

      $ cake bench
      Lex     1471 ms (20838 tokens)
      Rewrite  182 ms (23328 tokens)
      Parse    189 ms
      Compile  158 ms (126167 chars)
      total   2000 ms

      $ cd ../coco

      $ git log -1 --format=oneline
      c8cb785105748e3cf00a46fce54d6c915163b4f9 0.1.3

      $ ls -s extras/coco.js
      112 extras/coco.js

      $ coke loc
      1961

      $ coke bench
      Lex     :  916[ms] (17708 tokens)
      Rewrite :  121[ms] (20115 tokens)
      Parse   :  138[ms]
      Compile :  140[ms] (113997 chars)
      TOTAL   : 1315[ms]

### Temporary Variables
Coco uses them more wisely than Coffee, making generated code cleaner and faster.
      $ coffee -bpe '[i for i in a, j for j in b]'
      var i, j, _i, _j, _len, _len2, _results, _results2;
      [
        function() {
          _results = [];
          for (_i = 0, _len = a.length; _i < _len; _i++) {
            i = a[_i];
            _results.push(i);
          }
          return _results;
        }(), function() {
          _results2 = [];
          for (_j = 0, _len2 = b.length; _j < _len2; _j++) {
            j = b[_j];
            _results2.push(j);
          }
          return _results2;
        }()
      ];

      $ coco -bpe '[i for i of a, j for j of b]'
      var i, j;
      [
        (function(){
          var _i, _len, _ref, _results = [];
          for (_i = 0, _len = (_ref = a).length; _i < _len; ++_i) {
            i = _ref[_i];
            _results.push(i);
          }
          return _results;
        }()), (function(){
          var _i, _len, _ref, _results = [];
          for (_i = 0, _len = (_ref = b).length; _i < _len; ++_i) {
            j = _ref[_i];
            _results.push(j);
          }
          return _results;
        }())
      ];


      $ coffee -bpe 'a < b() < c; d > e() > f'
      var _ref, _ref2;
      (a < (_ref = b()) && _ref < c);
      (d > (_ref2 = e()) && _ref2 > f);

      $ coco -bpe 'a < b() < c; d > e() > f'
      var _ref;
      a < (_ref = b()) && _ref < c;
      d > (_ref = e()) && _ref > f;
