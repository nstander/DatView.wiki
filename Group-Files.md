A group file enumerates a list of strings (text). You will need to use group files if you have file paths with spaces in them. Group files are also useful for quickly defining custom fields that depend on other fields. To use a group file, you must pass it as at the --group argument to datgen.py and datview.py and any other scripts with the --group command. Without the group file, the numeric values will be used and features that rely on file paths that have been enumerated will not be available (such as stream export and display of frames in the item viewer).

A group file has five, tab-separated columns. As an example:

```
group id value matchcol matchvals
sample 0 lysozyme run 1,2,3,4,5
sample 1 protein_a run 39,40,41,42,50,51,52 
sample 2 protein_b run 44,45,100,101
```

The first column is the name of the column as it appears in a .dat table. The second column is the enumerated value and the third column is the associated text. So, you would read the above as defining a column called "sample" in the input file with three possible values: 0, 1, or 2. The GUI will then display "0" as "lysozyme", "1" as "protein_a" and 2 as "protein_b." While this is convenient for display, it is also necessary for fields that the GUI uses directly. In particular, if file paths to image or stream files contain spaces, then they must be stored in the group file.

The last two columns define the rule for the datgen.py script to assign a value for that field. The matchcol is the column to use and the matchvals is a comma separated list of values for that column. Datgen.py would use read the first line as runs 1-5 belonging to the sample 'lysozyme' and therefore having a value of 0 in the output table.

# Groupgen.py

Group files do not need to be manually edited. A script, "groupgen.py" exists. For the common use of replacing file paths, the command:

```
~/groupgen.py --idir 'path to/image/files' --sdir 'path to/stream/files'
```

Will generate a file called "groupcfg.txt" with appropriate values, searching each directory recursively. This group file must be passed as the "–group" argument to datgen.py, datview.py, and most other parts of the software. If the image files are not "cxi" (the 2019 tutorial uses h5), then the --iglob '*.h5" would also be necessary. Similarly, --sglob can be used to change the stream file search which defaults to '*.stream*'.

For custom fields such as the sample field in the example, the -g argument takes the group name, value, matchcol, and then space separated list of match values. To generate the sample group file, the command would be:

```
~/groupgen.py -g sample lysozyme run 1 2 3 4 5 \
              -g sample protein_a run 39 40 41 42 50 51 52 \
              -g sample protein_b run 44 45 100 101
```

The GUI determines if a column has enumerated values from a group file if the column name begins with 'g_'. Datgen.py automatically adds the prefix, but users defining their own columns should avoid beginning their column names with 'g_'.

# Command Line Options

usage: groupgen.py [-h] [--sdir SDIR] [--sglob SGLOB] [--idir IDIR][--iglob IGLOB] [--group GROUP [GROUP ...]][--update UPDATE UPDATE UPDATE] [-v] [--file FILE]

|Option|Description|
|---|---|
|-h|Show the help message|
|--sdir SDIR|A directory to recursively search for stream files, using --sglob as the pattern.|
|--sglob SGLOB|The pattern used to find files in --sdir. Defaults to "*.stream*"|
|--idir IDIR|A directory to recursively search for image files, using --iglob as the pattern.|
|--glob IGLOB|The pattern used to find files in --idir. Defaults to "*.cxi"|
|--group, -g|Create a group. Provide 4+ arguments: group name, value, match column, and match value[s] where match values is a space separated list.|
|--update, -u|Add a match value to an existing entry. Provide the group name, value, and match value to add.|
|-v|Verbose. Outputs information about --sdir and --idir search progress.|
|--file FILE|The output file. Defaults to groupcfg.txt in the current working directory. If the file already exists, then it is updated. Adding something that already exists in the group file will only overwrite the match column and match value.|