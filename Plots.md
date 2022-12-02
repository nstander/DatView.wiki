So far, the only plots used have been histograms, but you may have noticed from the Plot menu that there are 4 other types of plots:

<img width="634" alt="image" src="https://user-images.githubusercontent.com/7937320/205356617-3b06ca17-6e50-4dce-9056-036390629905.png">

Each of the other plots has a dialog and opens in its own window.

# Scatter

<img width="634" alt="image" src="https://user-images.githubusercontent.com/7937320/205356702-184be199-3ab2-4e08-af3f-30284fe2130a.png">

The scatter plot dialog allows selecting three fields for the x axis, y axis, and color. You may notice that the fields are initially set to Current Sort Order, Cell Volume, and Diffraction Resolution Limit. These and all other combo boxes for fields (including those in the control pane) have initial values defined in the configuration file. You can edit them there for the plots you use most to save yourself some time. For now, click okay to get the default plot:

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205356760-73067546-4a7b-42b0-bfb1-2f82e64d0121.png">

The good news is, you know that the current sort order (which you set on the Item Viewer page of this tutorial) is working because the coloring of the dots goes from small to large and the first half is empty of dots where the diffraction resolution limit is "-1" because the patterns weren't indexable. But, it doesn't really make sense to have a scatter plot where the x axis is essentially the same as the color-by field. So, try changing the current sort order. Using "Image File" probably corresponds roughly to time order since each image was it's own h5 file (and therefore has a unique name) and the time stamp is part of the name.

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205356850-e10af445-9a50-4152-89db-f31adac956f6.png">

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205356919-fb323bce-6d98-488b-a7c0-7b4107e9e67f.png">

The plot might not have automatically updated for you. If it did not, you should use the right click menu to "Reset" the plot. "Reset" will regenerate the entire graph including refitting the axis to the current data. While you have the right click menu open anyway, it's a good time to look at the "Data" submenu which is available for all plots:

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205356981-d54be4ff-e450-42b9-aa2e-b63776d49924.png">

The default shows the full dataset semi-transparent and the current selection in full color, just like the histograms. Try changing it to draw selection only:

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205357051-72ad7fae-b84d-42f9-931c-496284866fe9.png">

Which didn't change anything because nothing was selected. But now, if you make a selection:

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205357115-c83a5473-b461-4660-a65f-47f65661dd1d.png">

The plot updates keeping only the orange/red dots that corresponded to high resolution patterns. You can bring it back to the default:

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205357185-4e83c953-c50f-452b-b59e-7176c20ab648.png">

And compare that to showing the full dataset regardless of selection:

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205357244-01775e5d-f876-4482-88e5-d300e96407cf.png">

Honestly, though, with colored scatter plots it is pretty difficult to see the differences between full color and semi-transparent, and in fact with too many points all the overlaps make scatter plots inconvenient, which is why 2D histograms exist. But, before getting to those, it's worth noting that you can select directly on the scatter plot as well:

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205357325-fc71a7ff-ad0b-498c-852d-0a9271da5a16.png">

And note that you can control options such as the marker, size, and colormap from the configuration file. But for now, clear the selection the scatter plot selection so there is enough data to show 2D histograms:

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205357450-e32b38fe-9875-40c2-8789-03c43c052569.png">

# 2D Histograms

<img width="634" alt="image" src="https://user-images.githubusercontent.com/7937320/205357513-7ef1ae9e-d22e-4fa0-8c6c-e45b6d10f365.png">

<img width="634" alt="image" src="https://user-images.githubusercontent.com/7937320/205357535-1a68ef4c-057e-439c-8153-7da0e7abd427.png">

Two dimensional histograms are similar to scatter plots except the points are colored by the number of patterns that fall into that bin instead of by an external field. The initial plot, still impacted by the selection on the diffraction resolution limit histogram, looks like this:

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205357612-eace8562-b9e6-4304-a842-0b3fc6c17bad.png">

You can change the data shown, like with the scatter plots, or simply clear the selection on the histogram.

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205357672-b1e67bc3-44e9-4072-ba74-70227963bf50.png">

The tool tips show the x and y bin edges on the first line and the count for that bin on the second line:

<img width="644" alt="image" src="https://user-images.githubusercontent.com/7937320/205357711-d2f79367-a991-479c-b282-9517c365b068.png">

The right click menu has additional options. Note that setting the range is different than zooming/panning because it changes the min and max of the data actually shown on the plot. Also useful to know is that for any 2D plot you can zoom a single axis by scrolling over that axis instead of over the plot.

<img width="640" alt="image" src="https://user-images.githubusercontent.com/7937320/205357800-aac87260-a8df-45a0-87fe-1a158dd00e01.png">

# Pixel Plot


Moving right along, the pixel plot was developed for data collected on a fixed target chip. In that case, each frame has a physical row and column number. The plot colors the pixel at the given row and number by the given field so you can see physical trends in the data. However, the sample data was not collected on a chip. In principle, you can use any two integers that uniquely identify a pattern such as image file (because all strings are mapped to integers) and event number for cxi files. But again, this data doesn't fit that. For a better example of this plot, check out the next page in the tutorial but for now you can see the plot with the image file on the x-axis and the indexed by on the y axis:

<img width="632" alt="image" src="https://user-images.githubusercontent.com/7937320/205357928-16fdb9cb-e898-4689-b251-ecdf434052d4.png">

<img width="644" alt="image" src="https://user-images.githubusercontent.com/7937320/205357996-b1afc15c-1416-491e-84d8-1fc9cef49268.png">

And, because the plot has image axis and one axis is 2000 (for each file name) and the other only 4 (for the possible indexing methods) you can't see anything. To see something in this case, you can histogram the current sort order (histogramming the image file name is not recommended as that results in 2000 overlapping string labels that tend to take a while to draw) since we're currently sorting by image file (from earlier on this page with the scatter plots) and select 200 or so. Then, reset the pixel plot which will fit the axis to the current data:

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205358045-f8a28877-7b50-4e21-82c5-95ad13925471.png">

As mentioned before, this plot really is designed for physical rows and columns that have similar dimensions so this was a pretty fake example. The final plot, aggregated plot, is more universal.

# Aggregated Plot

The point of an aggregated plot is to plot statistics from groups of patterns. The y axis determines the statistic you are calculating over the group. By default, it is the average of the cell volume of the grouped patterns. You can select any field, use other aggregation such as median/min/max/count and optionally show error bars using standard deviation or min/max. The x axis sets the groups/bins. In this case, the indexed by method. You can have a second dimension of grouping with the "Lines" check box at the bottom. This interface is the same as the histogram legends interface (see first page of tutorial) and you can again change labels and colors.

<img width="606" alt="image" src="https://user-images.githubusercontent.com/7937320/205358156-ca946baf-43d2-40f0-a363-790a4026834b.png">

The result is:

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205358218-b5a5bfdf-3250-4b0a-a821-f23ea32e1e1f.png">

Where you can see that the highest diffraction resolution limit line (purple from 2.62-3.08) only has patterns from dirax and mosflm-comb-latt but not mosflm-comb-nolatt, and has a higher average unit cell volume from dirax than from mosflm.

Next Page: Comparison Mode
