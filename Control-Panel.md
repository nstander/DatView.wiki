You've already seen 3 of the 6 controls in the Control Panel:

1. Sorting (see Item Viewer page)
2. Histogram Legends (see first page of tutorial)
3. Partitions
4. Flagged Items (see Item Viewer page)
5. Limits
6. Filters

# Partitions

So, let's cover the three you haven't seen yet starting with partitions. Cell_explorer has options to toggle what's shown in the histograms based on the indexing method:

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205354714-4a3e22ad-9ecd-4116-8c6a-475333dc820f.png">

Well, you can do the same thing from DatView and it's called partitions because it breaks the overall dataset down into parts. Try activating partitions with the check box next to Partitions:

<img width="632" alt="image" src="https://user-images.githubusercontent.com/7937320/205354894-d51a55e3-b645-439a-b776-5b2666ab4228.png">

<img width="634" alt="image" src="https://user-images.githubusercontent.com/7937320/205354912-90a2f5ce-e121-48f2-bf96-c3e63ead7acf.png">

You'll notice this view is pretty similar to histogram legends except there is not color option. Looking closer at the list, you may also notice that there is an unchecked partition for anything that didn't have a number for that field or is outside the range you can set with the min and max options. Try changing partitions to match indexed by, since that one is easiest to see updates with given the current histogram legends.

<img width="628" alt="image" src="https://user-images.githubusercontent.com/7937320/205354971-7e57cf51-018f-4364-9828-5d583198771e.png">

Now, you can toggle particular sets of data:

<img width="632" alt="image" src="https://user-images.githubusercontent.com/7937320/205355071-7b78c699-84e5-4d13-afe1-ce993faea727.png">

<img width="634" alt="image" src="https://user-images.githubusercontent.com/7937320/205355096-bcbbe4b2-8cd7-434c-8fa5-3f68a9e12dbf.png">

However, the main use of partitions is related to file export. If partitions are active, then the number of files output when selections are export is equal to the number of partitions. So, if you want to bin a dataset into 3 different unit cells, instead of manipulating selections to save 3 different times, you can create a partition and save your selections once. Check out datexport.py for more information on partitions.

For now, though, let's turn partitions off:

<img width="632" alt="image" src="https://user-images.githubusercontent.com/7937320/205355214-1a51af50-af1f-43ab-86a9-67088cb012f8.png">

# Limits

And look at the next control in the panel. This controls the number of frames/patterns that are exported in each output file. If you have 500 selected but only want 50, you can take a random subset of 50 from the 500 or you can take the top 50 patterns according to the current sort order. This option is also described more in datexport.py.

<img width="634" alt="image" src="https://user-images.githubusercontent.com/7937320/205355324-113f2ab9-abba-46dd-895b-b3524720c77c.png">

# Filters

The final item in the control panel is filters. You've already tried making selections on histograms, and if you've followed the tutorial you currently have a selection on the diffraction resolution limit that is active. Each selection that you make "filters" the data and is therefore a "filter" in the filter panel. Only patterns that match the current active filters are part of the selection. Looking at the panel, you can see that only the Diffraction Resolution Limit filter is checked. There will be a filter for each parameter involved in a plot since each plot can be used for selections.

<img width="634" alt="image" src="https://user-images.githubusercontent.com/7937320/205355428-a55e9ae0-b54a-42fe-afc1-695560dc6eee.png">

Try making the window a little bigger so you can see the whole line of each filter. The top level filter is an AND filter that means all child filters of the AND filter must match for something to be part of the selection. AND filters and OR filters are group filters that have children and control how the children are combined. You can add a filter to a group filter with the '+' button in the far right:

<img width="782" alt="image" src="https://user-images.githubusercontent.com/7937320/205355507-e46047fe-4a20-4a87-97ac-bbd01b8e9c21.png">

All the filters created by default are "Between" filters because a selection on a plot has a minimum and maximum. But what if you want to select a discontinuous region? For instance,suppose you want the low diffracting OR high diffracting but not the middle. First, you need an OR filter as a parent because no pattern is going to be both high AND low. Then you can add a less than and a greater than filter:

<img width="784" alt="image" src="https://user-images.githubusercontent.com/7937320/205355614-a315c099-5869-458e-b5da-0b1f849c98a8.png">

Right now the selection filter is still active so go ahead and uncheck that:

<img width="632" alt="image" src="https://user-images.githubusercontent.com/7937320/205355684-73b81071-1332-499e-b835-92218ee4f69f.png">

Now you can edit the cutoffs on your less than and greater than filter by clicking and typing. The default cutoffs are always min-1 and max+1 for any field (and so don't have any impact until you change them).

<img width="640" alt="image" src="https://user-images.githubusercontent.com/7937320/205355852-3e96c540-5c49-4866-8f2b-1f1c5cc1a5cc.png">

<img width="632" alt="image" src="https://user-images.githubusercontent.com/7937320/205355969-3468e229-16c3-4343-b8ff-21fcf8ac4c34.png">

Now you can see from the plot that you have the high and the low selected, but not the middle region. However, looking at the number of selected and the Run, you realize you have way more patterns than you should. This is because any unknown values are set to "-1" and since the less than filter allows any value less than 1.5 it also allows all the unindexed frames which have a diffraction resolution limit of -1. You could fix this by adding a between filter on any value that only appears for indexed patterns, or adding a greater than -1 filter from the AND parent, but instead of those options try taking a look at the final filter type. From the AND parent, add an IN filter for Indexed By:

<img width="632" alt="image" src="https://user-images.githubusercontent.com/7937320/205356110-99d09ad6-4514-4b4f-bdd0-b89b649064fa.png">

Indexed by is a categorical field so it doesn't always make sense to want continuous regions of the plot. An "IN" filter is only available for categorical fields and let's you select which ones you want to keep individually:

<img width="630" alt="image" src="https://user-images.githubusercontent.com/7937320/205356192-91fd48f1-9a5d-4198-b86b-c4b8c1cc1d68.png">

So, to remove any that have an indexing method of "None" you would uncheck "None" on the IN filter:

<img width="630" alt="image" src="https://user-images.githubusercontent.com/7937320/205356258-8a8f034a-995b-4da1-bc7d-c5d3eabaa929.png">

<img width="632" alt="image" src="https://user-images.githubusercontent.com/7937320/205356299-9f226b99-b70f-4fed-b28a-dce612275ed6.png">

Filters can be saved as xml files and loaded from the two buttons on the control panel, and more details are available here.

That covers the control panel. For now, inactivate the filters to bring back the full selection. You may also need to set flags to ignore.

<img width="632" alt="image" src="https://user-images.githubusercontent.com/7937320/205356422-93f2d3e3-935f-4028-bb09-21c2c3a5fe1d.png">

Next page: Plots



