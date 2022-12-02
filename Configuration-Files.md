To keep the software as general as reasonable, data-specific details are kept in an external configuration file. The default configuration file is found in ~/DatView/api/modelcfg.xml which is symbolically linked to crystfelcfg.xml for SFX data analysis. If you are using Windows, the symbolic link will be lost and you will need to either relink modelcfg.xml to the desired configuration file, rename the desired configuration file as modelcfg.xml, or always use the --cfg argument for the datview and datexport (and any other scripts that have the --cfg option) to give the correct configuration file to the programs. The configuration file is written in xml, primarily because filters are already stored as xml and keeping all external files in xml reduces the dependencies of the program.

The main purpose of the configuration file is to keep the GUI agnostic to the type of data being loaded. If you are adapting DatView to your own data, you will need to make a configuration file for your data if it contains any non-numeric fields, as described in the next section. Other configuration options for the item viewer, plots, and GUI are at the end.

# Adapting DatView to a New Input Format

Each parameter (column) in DatView has four pieces of information:

1. The internal name of the field which is the name as it appears in the input file. This name is usually shortened with no spaces, like "reslim"
2. The pretty name of the field (attribute "prettyname") which is how the GUI maps field names like "reslim" to "Diffraction Resolution Limit (nm^-1)" for display. If this value is not provided, then the internal name is used.
3. The dtype of the field. This is the data type as passed to numpy loadtxt, and defaults to "f4" for float, but if you add a custom field that is not a float, you would need to edit this to the appropriate dtype. Note that strings should use "U" for unicode rather than "S" so that they are correctly read in by the program.
4. The fmt determines the output format of the field when a new dat file is written, and is used as the fmt argument to numpy.savetxt. The default is "%f" for a float, but you can use it to limit the number of decimal points, output 0 padded ints, or anything else supported by NumPy.

You can also change the defaults if they are inappropriate for the file you're loading. The field name "default" is reserved and used for the any values that aren't specified. So, for example, part of the default configuration file is:

```
<fields>
  <!-- The defaults when unspecified. -->
  <field nm="default" dtype="f4" fmt="%f" mult="1" />

  <!-- Stream columns possible with datgen --> 
  <field nm="run" prettyname="Run" fmt="%i"/> 
  ...
</fields>
```

Which defines the field "run" with a pretty name "Run", uses the default "f4" for the data type but overrides the output format to "%i" for an int instead of a float.

What about this odd field, "mult"? The configuration file allows you to perform two simple operations when loading the data. You can multiply the column by the value of "mult" and you can invert the value to "1/value" with invert="True". Inversion is done before multiplication. This allows you to change units as necessary. The most common example is that stream files contain unit cell axis in nm, but most programs have them in Angstroms. The default configuration file also makes this change:

```
<field nm="a" prettyname=" A Axis (A)" mult="10" />
```

Note that this only changes the values as they are in the GUI and will not impact the saved output. You can use this to change the diffraction resolution limit to "Angstroms" instead of "nm^-1" but be aware that the scripts use nm^-1 because of cases where the value in nm^-1 is 0, and the program will likely crash with a divide by 0 error if your data happens to contain that.

```
<field nm="reslim" prettyname="Diffraction Resolution Limit (A)" mult="10" invert="True" />
```

## Other Loading Options

By default, the programs assume that the input is a tab separated table-like format. However, you can change that default to allow the program to read comma separated values (.csv files) or an other text format that is separated by a particular character. You control that with the <datsep></datsep> field. The text between those fields is passed as the delimiter to numpy.loadtxt, and is None if the field is empty (which defaults to whitespace). You can also input comment characters with <commentchars># </commentchars> field.

## GUI Column Names

While effort is made to ensure the GUI is agnostic of column names, there are a few columns that are hard coded into the GUI. The path to the HDF5 file containing data to be plotted in the Item Viewer and used for the list file export must be in a column named "ifile" (short for image file), and if the file is multi-event then the column name "event" must store the event numbers. Stream file export and display from the stream file in the item viewer is dependent on the field "sfile" (short for stream file) containing the full path to the stream file and related file offsets (see Built-In Columns for a full list).

# Item Viewer configuration

As mentioned above, the frame viewer portion of the Item Viewer is hard coded to "ifile" for the image file path and "sfile" for the stream file path. However, the paths within the HDF5 image file are configurable in the configuration file. The Item Viewer displays a single 2D image and multiple possible places to look for it are given with:

```
<imageH5paths>/entry_1/data_1/data,/data/data,/data</imageH5paths>
```

Which looks first for /entry_1/data_1/data, then for /data/data, and finally for /data. 1D data can also be plotted with palXSScfg.xml having a good example. For 1D data, all fields must exist and all provided fields are plotted in separate plots with scroll bars appearing as needed.

```
<item1dPlots>/eh1/pd1/waveforms.ch1/block0_values,/eh1/pd1/waveforms.ch2/bloc k0_values</item1dPlots>
```

The best way to view all options associated with the item viewer is to look at crystfelcfg.xml and palXSScfg.xml. Rather than copy the configuration files here, a short list of general things that are changeable is:

* **paths** in the image file for peaks, photon energy and camera length. Also, the path in the provided mask file for the mask, and an option to load the "pytables" library to be able to access the data stored in the H5 files
colors, symbols, sizes, and widths for peaks, reflections, resolution rings and the resolution limit ring.
* **Resolution Ring Locations** with a list of Angstrom values to draw resolution rings at
* **Cxiview** magic numbers controlling the initial range and histogram clipping.
* **Play** interval between frames

# Default Configurations

For processing you perform a lot, it can be tedious to have to reselect the histograms each time the GUI is loaded, and to scroll to the appropriate parameters in all drop down menus for fields. So, these can be given "default" values in the configuration file that will be used if the fields exist. For default histograms, a comma separated list is provided such as:

```
<defaulthistograms names="a,b,c,alpha,beta,gamma"/>
```

Similarly, default values for the drop down menus can be given with fields such as:

```
<legendInitial>cent</legendInitial> <!-- Legend combo box in Control Panel, for histogram stacking -->
<partitionInitial></partitionInitial> <!-- Partition combo box in Control Panel -->
<scatterInitialX>datview_sort_order</scatterInitialX> <!-- Scatter Plot X Axis -->
<scatterInitialY>vol</scatterInitialY> <!-- Scatter Plot Y Axis -->
```

and so on. Color values for particular fields can also be provided:

```
<cent P="#000000" A="#00CCCC" B="#0000CC" C="#664CFF" I="#00CC00" F="#FF4CFF" H="#CC0000" R="#999900" />
```

Where in the example "cent" is the name of the field, and each attribute-value pair is the name of a possible value and the corresponding color.

Fields can be hidden to reduce the size of menus or prevent users plotting non-sensical or time intensive fields:

```
<hidden names="istart,iend,cstart,cend,pstart,pend,rstart,rend"/>
```

Fields can also be treated as categorical variables. A categorical variable has a limited set of possible values. In set filters are only available for categorical variables, and categorical variables use bar charts instead of histograms where the labels are set from the possible values. By default, all fields read in as strings (dtype starts with "U") and all fields defined in the group file are categorical. However, you may have other fields that you know have a limited set of values that you'd like treated as categorical instead of continuous. You can add to the fields treated as categorical by editing this line:

```
<categorical names="subcxi,class,multi,multiid,run"/>
```

Finally, many aspects of plots can be set in the configuration file. Again, the best way to see these is to look at actual configuration files, but a short list of possibilities is:

* **Colors** such as matplotlib color maps for 2D plots and the default order of colors for line plots and histogram stacking
* **Marker, width, and size** for scatter plots
* **Number** of plots in a row in the GUI
* **Number** of tick marks and initial bins
* **Masking** zeros in 2D histograms.