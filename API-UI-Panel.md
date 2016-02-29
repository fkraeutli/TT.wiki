# TT.UI.panel()

The UI functions control the interaction with the layouts. 
Usage:

```
#!javascript
ui = TT.ui.panel().heap( heap ).fields( fields ).initialise();
```

## Reference

#### me**.fields(** _[]_ **)**

Accepts an array of objects, which describe the name of the fields in the panel as well as how they are accessed in the dataset. A basic field object looks like this:

```
#!javascript
{
	title: "Type",
	accessor: function(d) {
		return d.type;
	}
}
```

It is also possible to execute more complex operations in the accessor functions:

```
#!javascript
{
	title: "Age (years)",
	accessor: function(d) {
		return new Date( d.to.valueOf() - d.from.valueOf ).getFullYear();
	}
}
```

Here is an example of an accessor which traverses through a tree of properties and returns a flattened array:

```
#!javascript
{
	title: "Subjects",
	accessor: function(d) {
				
		if(!d.subjects) return [];		
				
		var allSubjects = Array();
					
		var getSubjects = function( obj ) {
					
			allSubjects.push( obj );
						
			if( obj.children && obj.children.length) {
							
				obj.children.forEach( function(child) {
								
					getSubjects(child);
	
				} );
							
			}
					
		}
					
		getSubjects(d.subjects);
					
		return allSubjects;
	}
	
}
```

#### me**.heap(** _:TT.layout.heap()_ **)**

Attach the UI element to a heap.

#### me**.initialise()**

Initialises the UI element after it has received a layout and an array of fields. It will then query the data from the layout and extract the unique values for every field.