Datexport.py is the command line equivalent to datview.py for exporting. It allows reading a .dat file, applying filters, sorting, and limits, and outputting the result in any of the three available formats. For getting summary statistics check out datstats.py.

# Selection Export

Only lines in the input file that are part of the current selection are exported. There are three different formats available for exporting:

## Dat File

This saves the selection as a new (and usually smaller) dat table and is always available.

## CrystFEL List

A CrystFEL list file has one file path per line and optionally an event number. ex:

```
/file/path/image.cxi //0 
/file/path/image.cxi //1
```

refers to the first and second events of image.cxi.
Outputting in this format requires the ifile column (image file) to be present in the input.

## Stream File


Stream file export relies on the sfile (stream file), istart (chunk (image) start file offset), iend (chunk (image) end file offset), cstart (crystal start file offset) and cend (crystal end file offset) columns in the input file. The header information (until the first begin chunk) of the first stream file opened is written out, and then the selected crystals/chunks are copied. If a crystal is present, the chunk header and information from crystal start to crystal end is written.If a crystal is not present, the entire chunk from start to end is copied.

Note that the CrystFEL stream file format has all crystals for a particular frame in one chunk, but the export from datview has each crystal in its own chunk to allow for selecting only some crystals from the chunk or sorting.

# Export Options

## Filters

You can pass a saved filter file to the command line with --filter.

## Sorting

The current sorting in the GUI or from the command line determines the order of entries in the output. From the GUI, sort options are available under View→Controls. You can add any number of fields to sort by, and can control the overall ascending or descending order (but not the order for individual fields because Numpy currently doesn't have the functionality). From the command line, use --sort field1 field2 ... to specify the fields to sort by and --reversesort to sort in descending order (by default sort is ascending).

## Limits

You can limit the number of entries output using --limit N on the command line or from the GUI under controls. There are two possible modes for limiting:

* Take a random subset of the data (the default)
* Take the first N entries (following the current sort method).

You can select the mode from the command line with --limitmode.

## Partitions

If you are breaking the dataset up by binning on a particular field or fields, instead of coming up with a separate filter for each output you can use partitions. A partition has a field, a minimum value, a maximum value, and the number of bins. So, to partition by unit cell volume, you could take the range from 10000-12000 with 4 bins to get four output files from [10000-10500), [10500-11000), [11000-11500), and [11500-12000). Note that if the maximum value is not specified, the final bin will be inclusive (ex: [11500-12000] ). If the number of bins is not specified and the field is categorical (such as indexed by) then there will be an output for each possibility present in the input. Empty files are never output. For continuous variables, the number of bins defaults to 10.

From the GUI (under view→Controls) you can see the current non-empty partitions and select the visible ones which also controls which ones are output. You can edit the text which changes the output name but does not change the binning of the data.

From the command line, you have the option of partitioning on multiple fields by passing multiple values to all the partition related switches. So, for example, you can partition by both indexing method and diffraction resolution limit. If you have three bins for each, you would have up to 9 output files (less if some partitions are empty).

Limits and sorting is applied to each output separately.

## Numpy Files

The api has to do a bit of processing whenever it opens a dat file. At minimum, it has to determine data types from the configuration file. The configuration file may also specify changes such as converting nm to angstroms. Any strings in the configuration file are replaced with numbers for the rest of the interface, and another column, the Current Sort Order is added. To skip past these processing, a .dat file can be converted to a .npz file. The npz file export does not apply any other format options (filters, limits, sorting) and numpy files are not combinable, but they do load much faster and can be smaller. You can directly open the numpy files with numpy.load and they contain the following arrays:

* rdata - this is the structured array as initially read in with numpy.loadtxt
* data - this is the converted array the GUI works with and is completely numeric
* digitizedkeys - this is the list of columns that had a dtype of string.
* There will also be an array for each item in digitized keys. This array is a list of strings.
The corresponding column in the data array contains the index into this string array to reconstruct the original value.

# Command Line Options

The most up-to-date documentation is the help, accessed with

```
~/DatView/datexport.py -h
```

usage: datexport.py [-h] [--group GROUP] [--filter FILTER] [--sort SORT [SORT ...]] [-- reversesort] [--limit LIMIT] [--limitmode {random,top}] [--cfg CFG] [--partnum PARTNUM] [- -partmin PARTMIN] [--partmax PARTMAX] [--partition PARTITION] infile outfile

|Option|Description|
|---|---|
|infile|A .dat file to read from (or .npz file from datview.py or datexport.py)|
|outfile|The file to write to. The format is automatically determined from the extension. If the name contains .stream it will be a stream, if .lst a CrystFEL list, and otherwise a dat file. An extension of .npz converts the dat table to a .npz file without applying any other options (see below for more details)|
|--group Group|A group file, necessary if you've replaced strings for image file or stream file columns and are exporting to a CrystFEL list or stream respectively, or if you have filters applying to custom groups.|
|--filter FILTER|A filter file. Filter files can be exported from the GUI.|
|--sort Sort [ Sort ... ]|A list of fields to sort by. Field names must be column names as the appear in they dat file. Since this accepts multiple arguments, be careful not to use right before the infile and outfile positional arguments.|
|--reversesort|Sort descending instead of ascending if switch is present.|
|--limit LIMIT|Limit the output to this number|
|--cfg CFG|A configuration file.|
|--partnum PARTNUM|The number of partitions to create. Note that empty partitions are not output so the total output may be less than this number. This defaults to ten for continuous fields or all possible for categorical fields.|
|--partmin PARTMIN|Set the minimum of the range to be partitioned|
|--partmax PARTMAX|Set the maximum of the range to be partitioned|
|--partition PARTITION|Field name to partition on. Partitioning only occurs if this is provided, otherwise partnum, partmin, and partmax are not used. Partition names appended to outfile as outfile_nm|

