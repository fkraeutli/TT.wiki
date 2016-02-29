# Timeline

## Using the timeline
### Creating a new timeline container
Below is an example of how to create a basic timeline container.  You need to specify the domain of the timeline to create an initial view. These values will be updated once a new layout containing data is added to the timeline.

```
#!javascript
timeline = TT.timeline()
	.domain( [ new Date(1800, 0, 1), new Date() ] );
```

To render the timeline you'll need to assign it to a timeline container. In the example below, there is already a SVG element with the id "timeline" present in the DOM.

```
#!javascript
d3.select( "svg#timeline" )
	.attr( "width", $j(window).width() )
	.attr( "height", $j(window).height() )
	.call( timeline );
```

### Adding children

Layouts are added to the timeline in the following manner:

```
#!javascript
heap = TT.layout.heap().data( dataset );
timeline.add( heap );
```

## Reference

#### timeline**.add(** _TT.layout().*_ **)**

Attach a layout to the timeline.

```
#!javascript

heap = TT.layout.heap().data( dataset );
timeline.add( heap );

```

#### timeline**.apply(** _:SVGElement_ **)**

Creates the necessary DOM elements for the timeline container when called on an SVG element

```
#!javascript
timeline.apply( d3.select( "svg#timeline" ) );
```

#### timeline**.from(** _Date()_ **)

Sets the lower bound of the timeline or returns it if called without an argument.

#### timeline**.domain(** _[from:Date(), to:Date()]_ **)**

Sets or returns the domain of the timeline if called without arguments.


```
#!javascript
var from = new Date( 1900, 0, 1 );
var to = new Date ( 2000, 0, 1);
timeline.domain( [ from, to ] );
```

#### timeline**.height(** _:int_ **)**

Returns the height of the timeline if called without arguments. Otherwise sets the height to the specified value and calls **.refresh()**

#### timeline**.refresh()**

Redraws the timeline and updates scales and axes.

	
#### timeline**.to(** _Date()_ **)

Sets the upper bound of the timeline or returns it if called without an argument.

#### timeline**.view()**

Returns the view object of the timeline which contains the domain as well as the size in pixels. Usually gets called by the children of a timeline.

#### timeline**.width(** _:int_ **)**

Returns the width of the timeline if called without arguments. Otherwise sets the width to the specified value and calls **.refresh()**

#### timeline**.x()**

Returns the horizontal scale used for zooming and panning the the timeline. Usually gets called by the children of a timeline.

#### timeline**.y()**

Returns the vertical scale used for zooming and panning the the timeline. Usually gets called by the children of a timeline.