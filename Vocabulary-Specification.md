# get

**get** string -> string

#### Definition

Get data from an internet resource. The argument is a string containing a URL. The result is a string that contains the information of the response. The purpose of this function is to pass the URLs of JSON objects to the 'data' function.

#### Examples

`get "my.url"`
> `{ "name": "William", "location": "Boulder" }`

`get "foo" "bar"`
> ERROR _Invalid URL._

#### Errors

1. _Invalid URL._
2. _Argument is not a valid string._

---

# data

**data** string | record | list[record] -> object

#### Definition

Takes in a string specifying a JSON object, a record of the form {goal: num, value: num}, or a list thereof to specify the initial numeric data. All functions, unless otherwise stated, take 'data' or another function that acts on 'data' as a parameter. As such, it should typically be at the end of the expression.

#### Examples

`data {goal: 100, value: 50}`
> `{ "goal": [100], "value": [50], "progress": [50], ... }`

`data {"goal": 100, "notvalue": 50}`
> ERROR _Object missing parameters._

`data 2037`
> ERROR _Invalid parameters._

`data [{goal: 100, value: 50}, {goal: 200, value: 30}]`
> `{ "goal": [100, 200], "value": [50, 30], "progress": [50, 15], ... }`

#### Errors

1. _Object missing parameters._
2. _Invalid parameters._
3. _Object at index %i missing parameters._
4. _Object at index %i improperly formatted._

---

# bar

**bar** object -> object

#### Definition

Sets the type of the graph to display as a bar graph or group of bar graphs. This also sets defaults for the graph size and thickness, if they have not been set already.

#### Examples

`bar data {goal: 100, value: 50}`
> [graffiticode example](http://www.graffiticode.com/item?id=14049)

`bar {goal: 100}`
> ERROR _Argument Data invalid._

#### Errors

1. _Argument Data invalid._

---

# radial

**radial** object -> object

#### Definition

Sets the type of the graph to display as a radial graph or group of concentric radial graphs. This also sets defaults for the graph size and thickness, if they have not been set already.

#### Examples

`radial data {goal: 100, value: 50}`
> [graffiticode example](http://www.graffiticode.com/item?id=14051)

#### Errors

1. _Argument Data invalid._

---

# size

**size** number object -> object

#### Definition

Takes in a positive number and sets the size of the graph specified. For bar graphs, this sets the length of the graph. For radial graphs, the size of the graph specifies the radius of the outermost graph, with the concentric graphs inside of that area.

#### Examples

`size 100 radial data {goal: 100, value: 50}`
> [graffiticode example](http://www.graffiticode.com/item?id=14053)

`size "-30" radial data {goal: 100, value: 50}`
> ERROR _Argument must be a positive number._

#### Errors

1. _Argument Data invalid._
2. _Argument must be a positive number._

---

# thickness

**thickness** number object -> object

#### Definition

Takes in a positive number and sets the width of the graph specified. The thickness of each bar is equal, and is determined by this value.

#### Examples

`thickness 20 bar data {goal: 100, value: 50}`
> [graffiticode example](http://www.graffiticode.com/item?id=14054)

`thickness 20 radial data {goal: 100, value: 50}`
> [graffiticode example](http://www.graffiticode.com/item?id=14056)

#### Errors

1. _Argument Data invalid._
2. _Argument must be a positive number._

---

# inner-radius

**inner-radius** number object -> object

#### Definition

Takes in a positive number less than the previously specified graph size, and specifies the radius of the innermost graph in radial graphs. This sets the thickness based on the number of graphs to satisfy the desired value.

#### Examples

`inner-radius 20 radial data [{goal: 100, value: 50}, {goal: 200, value: 30}]`
> [graffiticode example](http://www.graffiticode.com/item?id=14081)

#### Errors

1. _Argument Data invalid._
2. _Argument must be a positive number._

---

# gap

**gap** number object -> object

#### Definition

Takes in a positive number and specifies the distance between graphs in both bar and radial graphs. In bar graphs, this defaults to a five pixel buffer. In radial graphs, this defaults to the thickness of the graph.

#### Examples

`gap 20 radial data [{goal: 100, value: 50}, {goal: 200, value: 30}]`
> [graffiticode example](http://www.graffiticode.com/item?id=14089)

`gap 25 inner-radius 20 radial data [{goal: 100, value: 50}, {goal: 200, value: 30}]`
> [graffiticode example](http://www.graffiticode.com/item?id=14099)

'gap 20 bar data [{goal: 100, value: 50}, {goal: 200, value: 30}]'
> [graffiticode example](http://www.graffiticode.com/item?id=14108)

#### Errors

1. _Argument Data invalid._
2. _Argument must be a positive number._

---

# dividers

**dividers** number object -> object

#### Definition

Takes in a positive number and displays the graph with the specified number of dividers. The last divider is transparent based on the progress remaining.

#### Examples

`dividers 12 radial data {goal: 100, value: 50}`
> [graffiticode example](http://www.graffiticode.com/item?id=14112)

`dividers 12 bar data {goal: 100, value: 50}`
> [graffiticode example](http://www.graffiticode.com/item?id=14115)

#### Errors

1. _Argument Data invalid._
2. _Argument must be a positive number._

---

# divider-width

**divider-width** number object -> object

#### Definition

Takes in a positive number and sets the width of the space between dividers accordingly. This fails if the space is too wide for the dividers themselves to fit.

#### Examples

`divider-width 10 dividers 12 radial data {goal: 100, value: 50}`
> [graffiticode example](http://www.graffiticode.com/item?id=14117)

`divider-width 25 dividers 12 radial data {goal: 100, value: 50}`
> [graffiticode example](http://www.graffiticode.com/item?id=14119)

`divider-width 30 dividers 12 radial data {goal: 100, value: 50}`
> ERROR _Dividers too large to fit._

#### Errors

1. _Argument Data invalid._
2. _Argument must be a positive number._
3. _Dividers too large to fit._

---

# arc

**arc** number object -> object

#### Definition

Takes in a positive number less than 360 and sets the fraction of the specified radial graph, in degrees, to display.

#### Examples

`arc 180 radial data {goal: 100, value: 50}`
> [graffiticode example](http://www.graffiticode.com/item?id=14124)

#### Errors

1. _Argument Data invalid._
2. _Argument must be a positive number._
3. _Argument must be between 0 and 360._

---

# rotate

**rotate** number object -> object

#### Definition

Takes in a number in degrees and rotates the specified graph by the same amount. Unlike arc, this supports any number.

#### Examples

`rotate 90 radial data {goal: 100, value: 50}`
> [graffiticode example](http://www.graffiticode.com/item?id=14126)

`rotate 90 bar data {goal: 100, value: 50}`
> [graffiticode example](http://www.graffiticode.com/item?id=14127)

#### Errors

1. _Argument Data invalid._
2. _Argument must be a number._

---

# animate

**animate** number object -> object

#### Definition

Takes in a positive number and sets the specified graph to fill itself in - that is, increase in value to the specified amount - during the given number of seconds. This defaults to zero, resulting in no animation occurring.

#### Examples

`animate 3 radial data {goal: 100, value: 50}`
> [graffiticode example](http://www.graffiticode.com/item?id=14128)

`animate 3 bar data {goal: 100, value: 50}`
> [graffiticode example](http://www.graffiticode.com/item?id=14129)

`animate 3 dividers 12 bar data {goal: 100, value: 50}`
> [graffiticode example](http://www.graffiticode.com/item?id=14130)

#### Errors

1. _Argument Data invalid._
2. _Argument must be a positive number._

---

# secondary-bar

**secondary-bar** object -> object

#### Definition

Sets the specified radial graph to create a secondary, inner bar that displays the remainder of the value given, provided it is over 100%.

#### Examples

`secondary-bar radial data {goal: 100, value: 120}`
> [graffiticode example](http://www.graffiticode.com/item?id=14131)

#### Errors

1. _Argument Data invalid._

---

# rounding

**rounding** number object -> object

#### Definition

Takes in a positive number and sets the specified bar graph to have edges rounded with the given radius.

#### Examples

`rounding 5 bar data {goal: 100, value: 50}`
> [graffiticode example](http://www.graffiticode.com/item?id=14132)

#### Errors

1. _Argument Data invalid._
2. _Argument must be a positive number._

---

# labels

**labels** string object -> object

#### Definition

Takes in a string and sets the specified graph to have labels numerically displaying progress. In the case of bar graphs, the string need only be set to "on". In radial graphs, the string can specify the position of the labels relative to the graph with strings such as "top left", "middle right", or "bottom center". Labels use the same number of decimal places as the initial values given in 'data', though this caps at 4 decimal places.

#### Examples

`labels "on" bar data {goal: 100, value: 50}`
> [graffiticode example](http://www.graffiticode.com/item?id=14133)

`labels "top right" radial data {goal: 100, value: 50}`
> [graffiticode example](http://www.graffiticode.com/item?id=14136)

`labels "bottom middle" radial data {goal: 200, value: "33.33"}`
> [graffiticode example](http://www.graffiticode.com/item?id=14139)

#### Errors

1. _Argument Data invalid._
2. _Invalid label option. Please try a direction such as 'top left'._

---

# fraction

**fraction** object -> object

#### Definition

Sets the specified, labelled graph to display progress in the form of the fraction of progress over goal rather than a percentage.

#### Examples

`fraction labels "on" bar data {goal: 100, value: 50}`
> [graffiticode example](http://www.graffiticode.com/item?id=14140)

#### Errors

1. _Argument Data invalid._

---

Style - Takes in an object with CSS style parameters and formats the labels of the specified graph accordingly. Use at own risk.

rgb - Takes in three positive numbers below 255 and outputs a color to be used by the color specification functions. This does not require a specified graph, and is typically passed in as a parameter to the aforementioned functions.

rbga - Takes in four positive numbers, the first three below 255, and outputs a color and opacity to be used by the color specification functions. This does not require a specified graph, and is typically passed in as a parameter to the aforementioned functions.

brewer - Takes in a positive number and a string specifying a brewer palette and outputs a list of colors to be used by the color specification functions. The terminology takes a color or set of colors, such as "yellow green" or "orange red". This does not require a specified graph, and is typically passed in as a parameter to the aforementioned functions.

fill - Takes in a color or list of colors and sets the bar color of the specified graph. In the case of a group of graphs, the list of colors is used in order before looping back to the start if there are less colors than graphs.

bar-background - Takes in a color or list of colors and sets the background bar color of the specified graph. In the case of a group of graphs, the list of colors is used in order before looping back to the start if there are less colors than graphs.

opacity - Takes in a positive number and sets the bar opacity of the specified graph. This is used as the default opacity for all graphs that do not have a specified alpha on their colors.

backopacity - Takes in a positive number and sets the background bar opacity of the specified graph. This is used as the default opacity for all graphs that do not have a specified alpha on their background colors.

background - Takes in a single color and sets the background to that color. This is separate from the declaration of the graph itself, unlike most other functions.