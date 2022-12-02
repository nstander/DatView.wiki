The normal view works great for looking at a dataset, but what if you want to see the effect of different parameters on the dataset. You could generate a table containing entries from both results and even include a column for which result a particular frame comes from. But it would be convenient if you could compare, frame by frame, the two results. That's what comparison mode does. To explore it, you'll first need some additional "results" to compare to each other.

Let's start by showing off file export. If you were optimizing the indexing for this dataset, you might take a subset of the pattern, say just the highest diffracting resolution ones, to optimize parameters. Try changing the sorting back to diffraction resolution limit and uncheck the ascending check mark (because the ascending check mark starts with the smallest diffraction resolution limits and you want the highest).

<img width="672" alt="image" src="https://user-images.githubusercontent.com/7937320/205358572-eceadca5-20b1-4527-9b58-689a686555d2.png">

Next, scroll down to the limits, activate it, and set it to take 200 patterns sorting by top:

<img width="446" alt="image" src="https://user-images.githubusercontent.com/7937320/205358588-b1023135-bb87-4314-9e66-8bc4c59d2d05.png">

Now, you can export a dat file containing just the 200 frames with highest diffraction resolution limits:

<img width="666" alt="image" src="https://user-images.githubusercontent.com/7937320/205358685-514de31f-0ec0-4df7-8eec-f590f7298b77.png">

That would look like this:

<img width="961" alt="image" src="https://user-images.githubusercontent.com/7937320/205358761-cca3f38f-f8db-4926-b110-21ddaa078264.png">

But, to index, you actually need a list file, so go ahead and save that out too:

<img width="670" alt="image" src="https://user-images.githubusercontent.com/7937320/205358807-dab1717a-6abb-46c3-8805-65dfd9360399.png">

<img width="670" alt="image" src="https://user-images.githubusercontent.com/7937320/205358855-9251e85d-f886-4d01-a6eb-c5d3d0f94477.png">

And you'll notice the file names line up like they should:

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205358939-c4973cd7-4cb3-4b23-b0b5-e5b9c0a255bd.png">

Now, the original stream file used an integration radius of 345:

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205358984-36205f5b-ae28-4d0e-ae7f-698f12f4288d.png">

So, try a few other indexing radii. In this example, 234, 235, 239, and 245. For each stream file, generate a corresponding dat file:

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205359218-f4c1e627-57b5-4bff-b2d8-056987be76e4.png">

Now, you need to create the input for the viewer with the script datcompare.py. The unique identifier for each frame is the image file name ("ifile") so that is passed to synccols. You can use multiple fields for synccols if needed (like "ifile event" for multi-event files). The --alias command is optional and allows you to specify names as they'll appear in the GUI. Otherwise, the full file name is used. The output is a numpy zipped file (npz) (see datexport.py for information about the numpy file format for datview). Then, the list of input files. You can directly launch the GUI with the result:

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205359286-1276c85d-5e9d-4d85-819d-4ce6d73926c6.png">


And you get a similar window as before, with 1,000 patterns (200 from each of the 5 dat files):

<img width="802" alt="image" src="https://user-images.githubusercontent.com/7937320/205359349-e4d60975-85a7-43f6-971c-6fda2c81f883.png">

You have two new fields: Comparison Group and Comparison ID. Comparison group stores which dat file the frame came from. Comparison ID is an identifier for the unique synccol(s) used in the previous step. So, for this, all frames with the comparison ID had the same ifile. You can use these fields in the normal drop down boxes, for example, to stack histograms:

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205359444-6947ba8b-a4e6-4045-92c7-dded2c204d11.png">

Well, from a histogram perspective, there weren't very many differences. But, you now have other plots you can look at:

<img width="802" alt="image" src="https://user-images.githubusercontent.com/7937320/205359503-a945ce1e-0523-455e-956f-1a41572edfdd.png">

Try out the comparison scatter. In this plot, you pick a single field to plot by and the x and y axis are taken from different comparison groups so you can see how the parameters affected individual frames:

<img width="804" alt="image" src="https://user-images.githubusercontent.com/7937320/205359564-fb42e67d-3488-4c6b-86bd-1b1f60f00154.png">

<img width="644" alt="image" src="https://user-images.githubusercontent.com/7937320/205359700-47bfca47-0f73-4495-9593-e3948da28364.png">

If there was no difference frame by frame, you would expect a straight diagonal line. Instead, you have several outlier frames. You can select of this plot, and then look at the frames in question. Selecting will get you 2 results per dot because each dot corresponds to two lines in the dat file.

<img width="806" alt="image" src="https://user-images.githubusercontent.com/7937320/205359802-3822f819-17a3-4279-91f9-254b97a43d36.png">

<img width="704" alt="image" src="https://user-images.githubusercontent.com/7937320/205359862-c64b39b7-2152-400f-be7e-177674f8c9d3.png">

<img width="702" alt="image" src="https://user-images.githubusercontent.com/7937320/205359903-480e7050-f92b-4c07-8eb1-631c6a6a75eb.png">

You might notice, looking at the filters, that a new filter kind has appeared. The Pair Between filter enforces one condition on one comparison group and a second condition on another. Both conditions must match for that comparison ID in order for the frames to be kept.

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205360045-edd2439c-41c3-436b-aefe-90fbc1d76646.png">


But for now, unchecking the parent "pair" removes the filtering. While on the filter panel though, there are several other filter options unique to comparison mode. To explore them, first add some histograms to the main view so you can see the number of patterns in each group, the profile radius (a measure of how well the predicted reflections line up with the peaks) and the indexed by.

<img width="608" alt="image" src="https://user-images.githubusercontent.com/7937320/205360146-b213469e-fecc-46c1-b59f-2d6815cb9004.png">

You can select the indexed by to see that some patterns weren't indexed under some conditions:

<img width="608" alt="image" src="https://user-images.githubusercontent.com/7937320/205360203-d70bc1e8-a590-4521-818d-34320f6acc5f.png">

So, what if you only want patterns indexed under all conditions? You can use the "All Between" filter of comparisons on any parameter that is only available for indexed patterns:

<img width="544" alt="image" src="https://user-images.githubusercontent.com/7937320/205360265-2084b00e-30f2-4acd-85bd-1f6bdb4cdad6.png">

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205360457-ddf9cfa7-8140-4499-bf72-9b538c390d13.png">

Now, since 950 are left, you can assume that 50 individual results, or 10 frames total, were not indexable under some condition. There are other filters too. You could try determining which group is best by seeing where the minimum profile radius is:

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205360536-281f8b70-aa31-4414-bb9d-82a2bb7b3313.png">

Be aware with minimum / maximum filters that if all patterns have the same value the first comparison group is going to appear to have the minimum/maximum. So you may want to also include an "Any Different" filter to ensure that at least one pattern was different than the others. With that filter, be aware that a null value of "-1" is technically different from an indexed value even if all indexed frames have the same value, so it's often a good idea to have an "All Between" filter on as well.

The plots you're already familiar with can be useful in comparison mode as well. For example, an aggregated plot can create different lines for each comparison group across the range of comparison IDs:

<img width="258" alt="image" src="https://user-images.githubusercontent.com/7937320/205360659-a16e2dea-83c1-4f79-aefd-4de5c7e47902.png">

<img width="646" alt="image" src="https://user-images.githubusercontent.com/7937320/205360691-90d15b01-8af9-4e8d-bd7e-8ba41a7ab322.png">

So the x-axis is the 200 unique frames and the y axis the cell volume and there are separate lines for each condition. This is also a more applicable scenario for a pixel plot:

<img width="362" alt="image" src="https://user-images.githubusercontent.com/7937320/205360745-dc76fe7e-0857-4747-b0d0-5b9ba05a896a.png">

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205360768-45605091-69f8-4d2c-a408-cd837b4e4279.png">

So you can look across a column to see how the cell volume changed for a particular pattern across the different conditions, or look across a row to see how the cell volume changes across frames.

In some cases, you may want actual numbers instead of plots. You may want to look into the datstats.py script:

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/205360810-35b6ee5d-9739-4720-829f-d7f8c0dd8f83.png">

The partition switch is equivalent to the "lines" of the aggregate plot, resulting in separate output for each group. You can calculate a variety of statistics such as average, standard deviation (std) and counts.

This concludes the tutorial. Check out the manual for more details:

* datexport.py - Command line equivalent for the export functionality of datview.py. Page includes more details on export options and formats for both GUI and the script.
* datplot.py - Generate figures from the command line
* datgen.py - Script for creating tabulated data. Page includes details for including additional data.
* Configuration Files
* Filters
* Scripts - short documentation for a variety of useful scripts including the datcompare.py and datstats.py shown on this page.




