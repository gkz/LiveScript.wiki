<table><tr>
<th><big><center>CoffeeScript</center></big></th>
<th><big><center>Coco        </center></big></th></tr><tr><td><pre>
square = (x) -> x * x
equals = -> `arguments[0] == arguments[1]`
`function cube(x){
  return x * square(x)
}`
</pre></td><td><pre>
square = -> it * it
equals = -> @@0 == @@1
function cube x
  x * square x

</pre></td></tr><tr><td><pre>
$('.account').slice(1, -1)
  .addClass('active')
  .show 'slow'
</pre></td><td><pre>
$ \.account .slice 1, -1
  .addClass \active
  .show \slow
</pre></td></tr><tr><td><pre>
pythagorases = []
for a in [9..1]
  for b in [a...99]
    h = Math.sqrt a*a + b*b
    pythagorases.push [a, b, h] unless h % 1
</pre></td><td><pre>
pythagorases =
  for a from 9 to 1 by -1
    for b from a til 99
      h = Math.sqrt a*a + b*b
      [a, b, h] unless h % 1
</pre></td></tr><tr><td><pre>
mixin = (objects...) ->
  for obj in objects
    @[key] = val for own key, val of obj      
  this
</pre></td><td><pre>
mixin = (...objects) ->
  import obj for obj of objects  
  this
</pre></td></tr><tr><td><pre>
for filename, index in ['head', 'body', 'tail']
  do (filename, index) =>
    fs.readFile filename, (err, contents) =>
      @compile filename, index, contents.toString()
</pre></td><td><pre>
for filename, index of &lt;[ head body tail ]>
  let
    err, contents &lt;~ fs.readFile filename
    @compile filename, index, contents.toString()
</pre></td></tr><tr><td><pre>
loop
  node = node.parentNode
  break unless node instanceof Element or
               node instanceof Elephant
</pre></td><td><pre>
do
  node.=parentNode
while node instanceof [Element, Elephant]
</pre></td></tr><tr><td><pre>
alert(
  try
    nonexistent / undefined
  catch error
    "And the error is ... " + error
)
</pre></td><td><pre>
alert do
  try
    nonexistent / void
  catch
    "And the error is ... " + e

</pre></td></tr><tr><td><pre>
exports.Cat = class Cat extends Animal
  constructor: (@name) ->
    super
    @meowed = 0
  meow: => ++@meowed
  bark: -> throw Error 'unimplemented'
  play: -> setInterval @meow, 5000
</pre></td><td><pre>
class exports.Cat extends Animal
  (@name) ->
    super ...
    @meowed = 0
    @meow   = ~> ++@meowed
  bark: -> ...
  play: -> setInterval @meow, 5000ms
</pre></td></tr><tr><td><pre>
switch day
  when "Fri", "Sat"
    if day isnt rainy
      go bingo
      go dancing
  when "Sun" then go church
  else go work
</pre></td><td><pre>
switch day
case \Fri \Sat
  if day is not rainy
    go bingo
    go dancing
case \Sun then go church
default go work
</pre></td></tr><tr><td><pre>
###
 * Released under the MIT License
 ###
</pre></td><td><pre>
/*
 * Released under the MIT License
 */
</pre></td></tr><tr><td><pre>
RegExp /// he (re){1,2} gex ///.source, flag
</pre></td><td><pre>
// he (re){1,2} gex #flag //?
</pre></td></tr><tr><td><pre>
dicts = [
  I2: [
    [1, 0]
    [0, 1]
  ]
,
  'baz qux': 2
]
assert dicts[1]['baz qux'] is 2
</pre></td><td><pre>
dicts =
  * I2:
    * 1 0
    * 0 1
  * 'baz qux': 2
assert dicts.1.'baz qux' is 2
</pre></td></tr><tr><td><pre>
child = new class extends prototype: parent
child.x = 6
child.y = 9
</pre></td><td><pre>
child = ^parent &lt;&lt;&lt; x: 6, y: 9
</pre></td></tr><tr><td><pre>
options = {}
options[k] = v for own k, v of defaults
options[key] = value
run options
</pre></td><td><pre>
run {...defaults, (key): value}
</pre></td></tr><tr><td><pre>
Array(-~num).join(str).replace /\D+/g, ''
</pre></td><td><pre>
"#str" * num - /\D+/g
</pre></td></tr><tr><td><pre>
bigger = if a > b then a else b
</pre></td><td><pre>
bigger = a >? b
</pre></td></tr><tr><td><pre>
pages = ((root.com ||= {}).github ||= {}).satyr ||= []
</pre></td><td><pre>
pages = root@com@github@@satyr
</pre></td></tr></table>
