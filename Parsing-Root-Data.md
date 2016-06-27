#Parsing Root Data

##Functions
###ROOT_to_pandas

Path: [CMS_SURF_2016](https://github.com/DannyWeitekamp/CMS_SURF_2016).[utils](https://github.com/DannyWeitekamp/CMS_SURF_2016/tree/master/utils).[data_parse](https://github.com/DannyWeitekamp/CMS_SURF_2016/blob/master/utils/data_parse.py).[ROOT_to_pandas](https://github.com/DannyWeitekamp/CMS_SURF_2016/blob/master/utils/data_parse.py#L73)

Extracts values from a .root file and writes them to a pandas frame. Essentially takes root data out of its tree format and puts it in a table.

    Pandas.dataframe ROOT_to_pandas(
        inputfilepath: The path to the .root file held locally or in a distributed system
        leaves: A list of the names of the leaves that need to be extracted 
        trees: A list of the trees in the .root file that need to be parsed.
        	Reads all trees in the file if not set.
        columns: A list of the column names for the table. Uses the leaf names
        	if not seet
        verbosity: 0:No print output, 1:Some, 2:A lot of the table is printed
    )
