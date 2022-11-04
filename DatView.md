The first step to using DatView is a preprocessing step that creates a table from input files (see datgen.py for more details and options for creating input). For this tutorial, the data come from http://www.cxidb.org/id-40.html and stream files were regenerated with CrystFEL.

<img width="962" alt="image" src="https://user-images.githubusercontent.com/7937320/200009016-52978ecb-32db-45b9-8062-d5c7691fbe9c.png">

This opens up the graphical user interface:

<img width="804" alt="image" src="https://user-images.githubusercontent.com/7937320/200009131-362f0527-f06b-4357-83ba-85bc28607e62.png">

If the graphical user interface fails to open, first check if the file paths to the image or stream files contain spaces. If so, you must use a group file to replace the paths, because the space separation in the file names made an additional column in the output. Basic instructions on group files are here, and you will need to rerun both steps with the --group argument. Another possibility is that the configuration file is incorrect. DatView has not been tested on Windows, but if you are using Windows then the symbolic link to the crystfelcfg.xml file will have been lost and you will need to fix it as described here.

Once you have an open GUI, you can create additional histograms from any parameter present in the dat file:

<img width="614" alt="image" src="https://user-images.githubusercontent.com/7937320/200009335-6585e1f0-f652-4fe5-801d-2b18847313f3.png">

And new histograms appear on new rows, 3 per a row (setting can be changed in configuration files):

<img width="634" alt="image" src="https://user-images.githubusercontent.com/7937320/200009431-021b5360-e188-4342-b949-552c37f73c04.png">

If you look closely, you might notice that the "Run" histogram has two different shades of blue. In fact, you may be wondering, what's with the blue anyway? Under View→Controls, you can access the control panel:

<img width="634" alt="image" src="https://user-images.githubusercontent.com/7937320/200009703-e086ca12-3fc1-4657-a1b7-28fdd9fd5f1a.png">

And you can see the histograms are stacked by the "Centering" and the brighter blue is "C" centered and the darker blue is "-". In this case "-" means not indexed. The colors to use for centering are specified in the configuration files to match cell_explorer coloring, but since "-" isn't specified, it goes to the first available default color (also given in the configuration file and by default is matplotlib's color scheme). To make things more interesting, try stacking the histograms by the indexing method:

<img width="634" alt="image" src="https://user-images.githubusercontent.com/7937320/200009827-e827a6b3-6461-4ae3-a19d-33357790f5c2.png">

While it's convenient with the control panel right there, it's often useful to have the legend actually on the plot. So, right click on the first plot to add a legend:

<img width="634" alt="image" src="https://user-images.githubusercontent.com/7937320/200009979-20ff29d3-fe91-402c-bdcc-b58b9cdc8764.png">

<img width="634" alt="image" src="https://user-images.githubusercontent.com/7937320/200010030-60c3ce0f-4421-4c39-809d-6e595438fd1f.png">

Yikes, that's too big and now the plot is not at all helpful. Well, it would be convenient if you could shorten the legend names. Do this by selecting a name and clicking. This lets the you edit the text (which only changes labeling, not the underlying data):

<img width="630" alt="image" src="https://user-images.githubusercontent.com/7937320/200010214-d75d36f6-919d-42f9-840b-5584964421b1.png">

Cool so far, but it turns out that red just isn't the color you want for the non-indexed patterns. So, let's change the color by double clicking on the entry:

<img width="632" alt="image" src="https://user-images.githubusercontent.com/7937320/200010341-a7de64fb-9f3e-4c0e-bda0-924ffbd7d5be.png">

<img width="632" alt="image" src="https://user-images.githubusercontent.com/7937320/200010437-3873781b-ebc0-4b40-ac2b-dbd417a4ea1c.png">

Awesome! What else can you do with histograms? Well, perhaps you want to know how many are actually in each bin since the y-axis are hidden (to match cell_explorer). You can get lots of helpful information from any plot using the tooltip on hover:

<img width="628" alt="image" src="https://user-images.githubusercontent.com/7937320/200010612-39e1b08d-6607-43c9-b553-930f68f4d3c3.png">

And, you can make selections on any plot with shift+click and drag (shown shaded transparent red) that are synced across all plots:

<img width="634" alt="image" src="https://user-images.githubusercontent.com/7937320/200010767-fcd1ed10-3930-4cd8-b025-9118ba50b734.png">

So far, you've explored features related to CrystFEL's cell_explorer. But DatView also has most of the features of cxiview.

Next Page: Item Viewer