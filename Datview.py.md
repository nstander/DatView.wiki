Datview.py is the main GUI program. It allows creating various plots, filtering selected patterns, and exporting the result. The command line equivalent is datexport.py. The most up-to-date documentation is the help, accessed with

```
~/DatView/datview.py -h
```

# Command Line Options

usage: datview.py [-h] [--group GROUP] [--filter FILTER] [--sort SORT [SORT ...]] [--limit LIMIT] [--cfg CFG] file

|Option|Description|
|---|---|
|file|The input .dat file (or .npz file from datview.py / datexport.py)|
|-h|show the help message|
|--group GROUP|An optional group file.|
|--filter FILTER|A filter file. Filters can be saved as xml files from the GUI and reloaded from the command line or from the GUI.|
|--sort SORT SORT ...|A list of fields to sort by. Fields must be the actual column names, not the GUI names.|
|--limit LIMIT|The number to limit the output to.|
|--cfg CFG|Use the given configuration file instead of the default configuration file.|
