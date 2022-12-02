DatView has the following components:

datgen.py - generate a .dat file from a stream file or file list

datview.py - graphically view, select, and export from a .dat file 

datexport.py - command line equivalent for datview.py

In addition, there are smaller scripts listed in the “Scripts” section below.

# Scripts

## Scripts for producing / updating dat files

This set of scripts generates a new dat file. With the exception of groupify.py , these scripts do not depend on datview module code.


| Script Name | Type | Description |
| --- | --- | --- |
|datcombine.py|python3|Combines a list of dat files into one file treating columns intelligently. You can specify the exact columns to output, or output the union or intersection of columns across the files. Missing values are padded with -1. You can offset existing columns with --offset switches and add new static columns (optionally different for each input file) with the --static switch. You can also run this with just one input file if all you really wanted was to apply an offset or add a static column. Output goes to standard out unless an output files is specified.|
|datconcat.sh|bash|An early version of datcombine that just uses tail to strip a header line and then concatenates files. Does no checking. In general, use datcombine.py instead.|
|datupdate.py|python3|This script is a text version of the --npfile option of datgen.py. Given an existing datfile (--datfile1 or stdin), add fields from -- datfile2 that don't exist in --datfile1 and output to --outfile (or stdout). Use the fields in common between datfile1 and datfile2 as lookup columns. The second datfile is still converted to a numpy array so --npformats may be needed to load string values.|
|groupify.py|python3|This script applies a group file to an existing dat file. You can use the --concatint switch to combine columns for grouping. The group file can be partial, and you can reassign existing columns. For instance, you can have a group file with "Laser 22 notimportantcol g_Laser 3" that will change all 3s in the g_Laser column to 22.|

### Wrappers

| Script Name | Type | Description |
| --- | --- | --- |
|appendprocesshkl.sh|bash|This script is a wrapper around datupdate.py and groupify.py that will likely need to be updated to be used. It adds the output of process_hkl to a datfile, with hard coded assumptions about the location of the datview software and a group file.|
|listevents.py|python3|Determines the number of events in a cxi file from the provided h5 field and generates a CrystFEL list for input to datgen.py|

## Statistical/Output Scripts

These scripts depend on the datview module, load the data table, and create output.

| Script Name | Type | Description |
| --- | --- | --- |
|datpowder.py|python3|create virtual powders from dat files. Has partition and filter options to control what goes into the powder. You can specify the fields to use in h5fields. The script does not make assumptions about the shape of the data, but does convert the data to floats and all the patterns combined should have the same shape of data relative to each other.|
|datstats.py|python3|Output aggregated statistics. Use a filter to control which data is output and partitions to create rows of output. Then, use available switches such as --average and --count to create columns of output. To get a count of frames, use --count multiid 0 1 to count all the nonindexed and the number indexed at least once. To get a count of indexed frames, use --count multiid 1 for all the frames with at least one crystal. To get a count of crystals, use --countGE multiid 1 to count crystals with any value of multiid greater than one.|
|quickstats.py|python3|Output the min (all data), min (not -1), average, and max for every column in the dat table.|

### Wrappers

| Script Name | Type | Description |
| --- | --- | --- |
|cell_explorer.sh|bash|This script is a wrapper for datplot.py that outputs the 6 histograms of cell explorer (a, b, c, alpha, beta, gamma). It assumes the location of datplot.py|
|indexedByRun.sh|bash|This script is a wrapper for datstats.py that outputs the number of frames, number of indexed frames, number of crystals, average diffraction resolution limit, average cell volume, and standard deviation of cell volume by run. Assumes the location of datstats.py.|

### Non datplot.py Plots

| Script Name | Type | Description |
| --- | --- | --- |
|setheatmap.py|python3|Calculate intersections between datfiles and output results as heat map.|
|venn3.py|python3|Calculate a venn diagram from 3 datfiles.|


## Non-General Scripts

These scripts were written for a particular application and aren't very general, but are good starting points for getting your own scripts.

| Script Name | Type | Description |
| --- | --- | --- |
|chipplot.py|python2|Generates an image where each pixel is a color-mapped value of the specified column. Used for plotting statistics collected on fixed target chips where the row and column of each frame is known.|
|hist2d.py|python2|Generate a 2d histogram from two columns.|
|howmany_indexed.py|python3|Accepts multiple dat files and outputs the number of crystals and frames (percent) and number of indexed frames and frames (percent).|
|maxres.py|python3|Output the highest resolution in nm^-1 and Angstroms for each datfiles.|
|pal_pandas2dat.py|python3|Transforms a PAL XFEL pandas h5 to a dat file.|
|palxss.py|python3|Based on datpowder.py but attempts to add some options relevant to raw processing of XSS data.| 


