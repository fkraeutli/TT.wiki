# TT.layout.heap()
## Using the heap layout
Create a new heap layout by initialising it with a dataset and adding it to an existing timeline

```
#!javascript
heap = TT.layout.heap().data( dataset );
timeline.add( heap );
```

## Reference

#### heap.**data(** _dataset:[]_ **)**

If called with no arguments, returns the dataset. Otherwise replaces current dataset with new data and adjusts the domain of the parent timeline if necessary.

#### heap.**identifier()**

Returns a string which uniquely identifies the current heap and is used to generate id attributes for depending DOM elements.

#### heap.**initialise()**

Is called by the timeline when the layout is added as a child.

#### heap.**scales(** _scales:{}_ **)**

Sets or returns the scales object

#### heap.**styles.events.(** _name, value_ **)**

Set the CSS values for certain attributes of the event element.

- **diameter**: the diameter of the circles

```
#!javascript
heap.styles.events( "diameter", 4) // Sets diameter of heap circles to 4
```

#### heap.**images.(** _name, value_ **)**

Set the CSS values for certain attributes of the image element.

- **factor**: the size of the images in relation to the zoom factor

```
#!javascript
heap.styles.images( "factor", 2) // Sets the size of the images to 2 times the zoom factor
```

#### heap.**threshold.(** _name, value_ **)**

Sets the threshold values which control the display of the heap

- **display**: the maximum number of events which are displayed individually. Below this number, the heap is rendered as an outline

- **images**: the zoom factor at which the images are loaded for the events

```
#!javascript
heap.threshold( "display", 1000) // Sets maximum amount of events displayed to 1000
```
