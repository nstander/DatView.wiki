Datgen.py parses a stream file or CrystFEL list file and saves per-pattern and per crystal statistics into a tab separated table. Each row is a frame or crystal and each column is a statistic. Check out datupdate.py, groupify.py, and datcombine.py on the scripts page for adding to existing dat files and combining dat files.

# Output Columns

The order of the columns in the output is:

1. The builtin columns (defaults to all) in the order given on the command line
2. CXI/H5 columns, in the order given on the command line, followed by integrated CXI/H5 columns in the order given on the command line
3. Static columns, in the order given on the command line
4. Concatenated integer columns
5. Group File columns, in sorted order
6. Numpy file columns, in column order

Columns are calculated in a slightly different order:

1. Built In Columns
2. Static
3. CXI/H5
4. Numpy
5. Concatenated integer columns
6. Group

So, a group file can group on a numpy column, but a numpy file cannot sync on a group column.

# Output Rows

The first row in the output is always the column names. After that, there is at least one row per frame. An unindexed frame is a single row. An indexed frame with a single crystal is a single row. An indexed frame with N indexed crystals will take up N rows. So, the total number of rows in a file will be the number of frames plus the number of extra indexed crystals. You can use the columns multi and multiid to quickly determine how many crystals were indexed on the frame (multi) and which crystal (numbering starts at 1) on the frame the row refers to (multiid). So a multi value of 3 and a multiid value of 1 would be the first crystal indexed on a frame with 3 total crystals.

Any values that could not be found are -1 in the output, so even columns that should always be positive should be read in as signed integers/floats.

The first 3 lines of a .dat file generated from the sample data in the tutorial is (note the text is wrapped):

<img width="1131" alt="image" src="https://user-images.githubusercontent.com/7937320/205364361-8acdf634-3776-4ebe-bf72-98ce95394839.png">

The first line is the column names, beginning with "ifile" and ending with "/LCLS/machineTime". The next two lines were not indexed. You can tell quickly by the number of -1's on the line, for all the values that only exist for indexed patterns. Another way to find them is to look at the second to last number, which is 0 if there are 0 crystals indexed on the frame. Skipping down a ways in the file, a line for an indexed pattern is:

<img width="1239" alt="image" src="https://user-images.githubusercontent.com/7937320/205364470-8d542e02-155f-4134-865f-e24083d38a35.png">

# Adding Additional Columns

1. **CXI/H5 Fields.** Suppose you wanted the field "/LCLS/machineTime" in your output. You could, while indexing, have used the indexamajig switch --copy-hdf5-field=path. But rather then reindexing (or indexing at all if you're directly using a list of h5 files) you can tell datgen.py to include the field with --cxi /LCLS/machineTime. You can include it multiple times for multiple fields (ex: --cxi=/LCLS/machineTime -- cxi=/LCLS/machineTimeNanoSeconds). An output column is created with the name of the path and the corresponding value for each frame output. Note that this option requires the image file paths in the list file or stream file to be accurate as datgen.py must open the file to find the values. A related option is the --cxiintegrate option which reduces multidimensional data to a single value for output.
2. **Static Columns.** If you are going to be combining multiple dat files together, sometimes you may want to add a column like "dataset" that is the same for all values you're currently processing but will help you group things later on. Like the --cxi switch, you can include the static switch multiple times, but it takes two arguments. The name of the column and the value to assign. An example could be --static hitfinding person2 --static
indexing person3.
3. **Group Columns.** Related to static columns, sometimes you want to group multiple items together. However, unlike static columns where you know in advance what the entire output will be, grouped columns can be calculated from other fields. For instance, you could create a group called "sample" that depends on the built-in column run so you know which protein or crystallization batch each pattern belongs to. Groups are defined in group files and explained in more detail here. Related to group files is the option -- concatint. In some cases, you may want to group on two or more parameters instead of just one. For example, you may know that /LCLS/evr41 determines whether a laser was shined on the sample, but the laser scheme is different run to run. So, you need to group on both /LCLS/evr41 and run to determine the laser scheme. The concatint option joins integers with "%i--%i" format into a column titled "%s--%s" with the field names. So, you can create a column "run--/LCLS/evr41" with values like "1--1" and "1--0" to group on. As the name suggests, the option currently assumes integer values for the columns being concatenated, but you can include as many fields as you want.
4. **Numpy Columns.** In some cases, you have external data per frame that is not stored in the cxi/h5 file or in the stream file. In this case, you can format your data as a numpy file (described below) and use the --npfile switch.

# Numpy File Details

An external numpy table allows users to sync information not found in the stream file or cxi files into the .dat output. For example, suppose you had pulse duration information from LCLS for each event. You may have a text file that looks like this:

```
CXIFrame Seconds Nanoseconds Fiducial DurationFs Agreement XTCAVSuccess EventMatch
0 1470601658 865857197 43197 16.6364 0.975714 1 1 
1 1470601658 882521711 43203 16.6364 0.975428 1 1 
2 1470601658 899186607 43209 19.6612 0.824776 1 1 
...
```

To add this information to the dat file with datgen, you need to save the information as a numpy array. (You could also add the information after the fact with datupdate.py leaving the file as a text file). To save as a numpy array, you could use a python script like this:

```
import numpy as np
import sys
d=np.loadtxt(sys.argv[1],skiprows=1,usecols=(1,2,4,5),dtype=[('/LCLS/machineT ime','<i4'),('/LCLS/machineTimeNanoSeconds','<i4'),
('pulseDurFs','f4'),('pulseDurAgree','f4')])
 
np.save(sys.argv[2],d)
```

You've now created a numpy record array with the column names: /LCLS/machineTime, /LCLS/machineTimeNanoSeconds, pulseDurFs, and pulseDurAgree. What happens if you give this file to the --npfile argument of datgen.py with --cxi /LCLS/machineTime and --cxi /LCLS/machineTimeNanoSeconds?

1. The arguments --cxi /LCLS/machineTime and --cxi /LCLS/machineTimeNanoSeconds add /LCLS/machineTime and /LCLS/machineTimeNanoSeconds to the output columns.
2. The --npfile is read in and the columns in it are compared to the current output columns. Because /LCLS/machineTime and /LCLS/machineTimeNanoSeconds are already in the output columns, they are used as lookup columns. The columns not in the output columns, pulseDurFs and pulseDurAgree are added to the output columns.
3. When a pattern is read in, the cxi values are added to the map of current values.
4. Then, the lookup columns of the numpy file are searched for the current values of /LCLS/machineTime and /LCLS/machineTimeNanoSeconds
5. If a single matching row is found, then the pulseDurFs and pulseDurAgree values are added to the map of current values.
6. The current values are output as a row and the next pattern is processed from step 3.

You can use any columns in your numpy file. If you'd rather match on cxi event number instead of /LCLS/machineTime and /LCLS/machineTimeNanoSeconds, you could modify the script like this:

```
import numpy as np
import sys
d=np.loadtxt(sys.argv[1],skiprows=1,usecols=(0,4,5),dtype=[('event','<i4'),(' pulseDurFs','f4'),('pulseDurAgree','f4')])
np.save(sys.argv[2],d)
```

And then you wouldn't need to give any cxi switches to datgen.py. The event column exists in the builtin columns (whether or not it is output) so it would be used as a lookup column and pulseDurFs and pulseDurAgree would be added as output columns.

# Command Line Options

You can access the help with

```
~/DatView/datgen.py -h
```

usage: datgen.py [-h] [--out OUT] [--group GROUP][--streamcols STREAMCOLS [STREAMCOLS ...]] [--cxi CXI][--npfile NPFILE] [--npcols NPCOLS [NPCOLS ...]][-- npsynccols NPSYNCCOLS [NPSYNCCOLS ...]][--npsyncfields NPSYNCFIELDS [NPSYNCFIELDS ...]]files [files ...]

|Argument|Description|
|---|---|
|files|one or more stream files or list files (don't mix the two in one command)|
|-h|show the help message|
|--out OUT , -o OUT|A filename to save the output to. If not provided, the table is written to standard out.|
|--group GROUP|An optional group file, results in the a column being added for each defined group if the match column is available. If the column already exists, the group file column replaces it (this is how string replacement works). Order of columns is the sorted order of group column names.|
|--builtincols COLS|Space separated list of built in columns to include in the output. Defaults to all columns. The order on the command line determines the order of the output columns.|
|--cxi CXI|Include the field from the cxi/h5 file. For multiple fields, include the switch multiple times: --cxi /LCLS/machineTime --cxi /LCLS/machineTimeNanoSeconds. The cxi/h5 file is determined from the Image filename, so those must be valid.|
|--cxiintegrate CXIINTEGRATE|For multi-value cxi field, store the integrated value (calculated with NumPy.trapz) as a column.|
|--static STATIC STATIC|Insert a column with name,value that is the same for all patterns being processed. This can be used for example to specify a dataset so that files can be concatenated together later.|
|--npfile|Filepath to a numpy file. See above for details.|
|--skipcols SKIPCOLS|Remove columns from the output (columns are still calculated). This option is applied last and so can remove any column (builtin, numpy, group, or static) but for group columns the name needs to be the output style name (with "g_" prefix).|
|--concatint|Assuming integer columns (so 0 padding is removed) concatenate values with '--'. So --concatint run class would create a column run--class where a value of 1--3 would be run 1 class 3. This option exists to allow grouping on multiple columns|



