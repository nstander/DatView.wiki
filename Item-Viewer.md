Open the Item Viewer from the View→Item Viewer menu:

<img width="632" alt="image" src="https://user-images.githubusercontent.com/7937320/200011084-e875bbf4-10b5-4a13-b4ad-2934bd92d09a.png">

You now have two windows:

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/200011127-dee34ba3-20e4-42de-b8a6-ea55f7a778f3.png">

The item viewer displays the list of attributes for a pattern on the left, and the associated frame on the right. (Check out configuration files for some options on the types of data you can display on the right). But, you quickly notice that the display matches the raw file format instead of the physical detector. You'd like to display the data according to your CrystFEL geometry file. You can pass this file on the command line with --geom, but no fear. You can load it from the GUI right click menu as well:

<img width="728" alt="image" src="https://user-images.githubusercontent.com/7937320/200011195-1fe72c43-299a-4034-9034-4e48b82e4e91.png">

<img width="720" alt="image" src="https://user-images.githubusercontent.com/7937320/200011268-778f6e63-ec22-4480-92f5-0453e21d50e4.png">

That looks like a normal frame now. But, as you can see from the side bar, this particular frame wasn't indexable. Let's get to an indexed frame. At the top, you have previous, play, and next buttons to navigate with, as well as options on how to order the frames. Try clicking next:

<img width="722" alt="image" src="https://user-images.githubusercontent.com/7937320/200011516-d693d698-659b-4173-b313-6abd0756bf79.png">

Clicking next in this case is going to jump to the 16th (17th from 0 based counting) row of the file (you can see the file row in the spin box at the top right) because there is currently a selection in the histograms (remember the first picture on this page?). Making a selection will not update the current frame in the item viewer (think about the disaster if you select nothing), but it will ensure that any frame you navigate to with previous/play/next will match the current selection. You can jump to frames that don't match the selection by typing in the file row spin box in the top right.

Now that we have an indexed frame, let's start adding some of the features available from the right click menu:

<img width="762" alt="image" src="https://user-images.githubusercontent.com/7937320/200011730-32fb85fb-14b5-400b-b102-1d451ba94d19.png">

Peaks:

<img width="724" alt="image" src="https://user-images.githubusercontent.com/7937320/200011822-98a72fec-d9f4-4959-9306-f5ba6c52e775.png">

Reflections:

<img width="722" alt="image" src="https://user-images.githubusercontent.com/7937320/200011904-360e3dbe-25e6-4fdf-a310-2b66ea5a747a.png">

Resolution Rings:

<img width="722" alt="image" src="https://user-images.githubusercontent.com/7937320/200011949-d92a651c-ad90-4d1c-bfea-f179df6bf222.png">

And the diffraction resolution limit ring:

<img width="722" alt="image" src="https://user-images.githubusercontent.com/7937320/200012046-9c5b7541-27f6-4987-a618-1c92d4da697f.png">

Aspects of all these features such as color, size, and which resolution rings to draw are all configurable in the configuration file. The interactivity of this plot is the same as for histograms (and all other plots) with scroll for zoom, left click and drag for pan, and tool tips for detailed information on particular features:

<img width="720" alt="image" src="https://user-images.githubusercontent.com/7937320/200012162-5cea07e5-6d2c-408e-b9b9-33cafc6f58e0.png">


Note that the resolution is only available if a geometry file is loaded, and the HKL value is only shown if reflections are being displayed and the mouse is within the circle drawn for that particular HKL value.

What if you click next again? You already know that the next pattern will match the currently selection, but the order radio buttons also say sorted. The initial sort is file order, so clicking next would take us to frame 17 which happens to match, but let's instead change the sort order from the control panel:

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/200012947-e03631b4-b704-46f0-85b9-688df81e6417.png">

Now, the next pattern will be one with an equal or larger diffraction resolution limit, in this case, 377:

<img width="722" alt="image" src="https://user-images.githubusercontent.com/7937320/200013103-32f56e21-ee0d-46c6-9c96-ace209a0455c.png">

If you decide you don't like the sorting, you can follow the file order at the top. Use the spin box to jump to frame 16:

<img width="722" alt="image" src="https://user-images.githubusercontent.com/7937320/200013302-721fea90-cc81-40a2-8ad9-dfe6a771164e.png">

Change the order to file order:

<img width="724" alt="image" src="https://user-images.githubusercontent.com/7937320/200013408-5cf6d087-6d28-484c-82bd-7bb3be274257.png">

And the next image will be 17 instead of 377:

<img width="726" alt="image" src="https://user-images.githubusercontent.com/7937320/200013527-367386d9-f622-417e-aa26-c1c6f944010a.png">

What about selections? DatView is based on selecting items, not parts of items, so you cannot select a part of the image plot. But, you can "flag" images using the check box in the top right corner. Remember that control panel for changing the histogram legends? Scroll down a little to the flagged items and try flagging a few items in the viewer:

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/200013700-20eaab61-7061-4105-9a10-ac02d7a74b31.png">

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/200013791-f4661c03-ffe8-4ddd-ace2-14a27627bb2c.png">

This doesn't initially have any impact on selections, because it is time consuming to update all plots on each selection and annoying if the next/previous buttons on the item viewer aren't consistent because flags keep changing. In general, it makes more sense to loop through the items normally making notes and then apply them at the end. So, from the control panel, we can exclude set the selection to only include flagged items (that also match all other selections) resulting in 2 selected (notice the status bar):

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/200013936-4113fb1a-4daa-40ed-b2f4-27a004b576ee.png">

Or, if you were flagging bad ones, you can do the opposite and keep only non flagged items (that also match all other selections) resulting in 497 (of the previously 499) selected:

<img width="960" alt="image" src="https://user-images.githubusercontent.com/7937320/200014067-7d5e8142-00b8-4c79-b482-c0ac6800ce99.png">

Clicking on a flagged item will jump the item viewer to that item.

That wraps up features associated with cxiview. Still interested? Check out the next page covering the remainder of the options in the control panel.

Next Page: Control Panel


