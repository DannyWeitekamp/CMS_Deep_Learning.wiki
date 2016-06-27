#Parsing Root Data

## Table of contents:
1. [Functions](https://github.com/DannyWeitekamp/CMS_SURF_2016/wiki/Parsing-Root-Data#functions)
1. [Classes](https://github.com/DannyWeitekamp/CMS_SURF_2016/wiki/Parsing-Root-Data#classes)
1. [Examples](https://github.com/DannyWeitekamp/CMS_SURF_2016/wiki/Parsing-Root-Data#examples)


##Functions
###ROOT_to_pandas

Path: [CMS_SURF_2016](https://github.com/DannyWeitekamp/CMS_SURF_2016).[utils](https://github.com/DannyWeitekamp/CMS_SURF_2016/tree/master/utils).[data_parse](https://github.com/DannyWeitekamp/CMS_SURF_2016/blob/master/utils/data_parse.py).[ROOT_to_pandas](https://github.com/DannyWeitekamp/CMS_SURF_2016/blob/master/utils/data_parse.py#L73)

Extracts values from a .root file and writes them to a pandas frame. Essentially takes root data out of its tree format and puts it in a table.  
***Arguments:***  
* `inputfilepath`- The path to the .root file held locally or in a distributed system
* `leaves`- A list of the names of the leaves that need to be extracted 
* `trees`- A list of the trees in the .root file that need to be parsed. Reads all trees in the file if not set.
* `columns` - A list of the column names for the table. Uses the leaf names if not set
* `verbosity` - 0:No print output, 1:Some, 2:A lot of the table is printed  

***Returns:***  
* `frame` - A Pandas data frame

###leaves_from_obj

Path: [CMS_SURF_2016](https://github.com/DannyWeitekamp/CMS_SURF_2016).[utils](https://github.com/DannyWeitekamp/CMS_SURF_2016/tree/master/utils).[data_parse](https://github.com/DannyWeitekamp/CMS_SURF_2016/blob/master/utils/data_parse.py).[leaves_from_obj](https://github.com/DannyWeitekamp/CMS_SURF_2016/blob/master/utils/data_parse.py#L44)

Takes the name of an object and a list of properties (Columns). Expands like So 
		leaves_from_obj("ObjectName", ["Prop1, "Prop2", "Prop3"]) ->
		 ["ObjectName.Prop1, "ObjectName.Prop2", "ObjectName.Prop3"] , ["Prop1, "Prop2", "Prop3"]
		Can also take in DataProcessingProcedures which it will properly expand in the column output  
***Arguments:***  
* `objname`- The name of the object.
* `input_leaves`-  The name of its properties.  

***Returns:***  
* `(leaves, columns)`  
`leaves`- The a list of fully qualified leaf names  
`columns`- The a list of column names. Expanded if a DataProcessingProcedure was given.  

##Classes
###DataProcessingProcedure
```python
class DataProcessingProcedure():
   '''An object that can be passed as a leaf in ROOT_to_pandas. Instead of simply grabbing a
   leaf, it takes in data and applies a function to it. The outputs of that function are
   written instead of the leaf to the pandas frame.'''

   def __init__(self, func, input_leaves, output_names):
   '''func: a function that maps the inputs (a list or tuple) to the outputs (a list or tuple).
     input_leaves: The fully qualifed names of the leaves whose values func will take as inputs
     output_names: The names of the column headers for the outputs'''
```
##Examples
We can extract the data directly
```python
particle_frame = ROOT_to_pandas("../data/ttbar_13TeV_80.root",
                              ["Particle.E","Particle.Px", "Particle.Py", "Particle.Pz",
                               "Particle.PID", "Particle.Charge"],
                              columns=["E", "Px", "Py", "Pz", "PID", "Charge"],
                              verbosity=1)

```