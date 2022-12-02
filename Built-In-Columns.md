# Stream Columns

Most stream columns are generated from regular expressions. In the following table, X represents the characters pulled from the regular expression for a particular column value. For information on changing the GUI names, see configuration files. The column numbers are correct for the default datgen.py, but will change if you change the order of output columns.

|Col#|Column Name|GUI Name|Description|
|---|---|---|---|
|1|ifile|Image File (cxi/hdf5)|The image file name, from "Image filename = X"|
|2|run|Run|The run, detected from image file names matching the cheetah format "experiment-rXXXX*.(h5|cxi)"|
|3|class|CXI Class|The cxi class, detected from image file names matching the cheetah format "experiment-r0000-classX*.(h5|cxi).|
|4|subcxi|CXI File #|The cxi file number, detected from image file names matching the cheetah format "experiment-r0000- cXX.(h5|cxi)". Since event numbers are only unique to a file, an approximate time sort would have to be by run, then subcxi, and then event.|
|5|event|Event|The event number for a multi-event image file. Taken from the line "Event: //X"|
|6|indby|Indexed By|The method used for indexing, from the line "indexed_by = X"|
|7|phoen|Photon Energy (eV)|The photon energy, from "photon_energy_eV = X"|
|8|bmdv|Beam Divergence (rad)|The beam divergence, from "beam_divergence = X rad"|
|9|bmbw|Beam Bandwidth (fraction)|The beam bandwidth, from "beam_bandwidth = X (fraction)"|
|10|aclen|Average Camera Length (m)|The average camera length, from "average_camera_length = X m"|
|11|npeak|Number of Cheetah Peaks|The number of cheetah peaks from "num_peaks = X"|
|12|ltype|Lattice Type|The lattice type from "lattice_type= X"|
|13|cent|Centering|The centering, from "centering=X"|
|14|a|A Axis (A)|The a axis, from "Cell parameters X.X 0.0 0.0 nm 0.0 0.0 0.0 deg" Note that the dat file contains the value in nm, like the stream file, but the GUI converts the value to angstroms to match cell_explorer.|
|15|b|B Axis (A)|The b axis, from "Cell parameters 0.0 X.X 0.0 nm 0.0 0.0 0.0 deg" Note that the dat file contains the value in nm, like the stream file, but the GUI converts the value to angstroms to match cell_explorer.|
|16|c|C Axis (A)|The c axis, from "Cell parameters 0.0 0.0 X.X nm 0.0 0.0 0.0 deg" Note that the dat file contains the value in nm, like the stream file, but the GUI converts the value to angstroms to match cell_explorer.|
|17|alpha|Alpha (deg)|The alpha angle, from "Cell parameters 0.0 0.0 0.0 nm X.X 0.0 0.0 deg"|
|18|beta|Beta (deg)|The beta angle, from "Cell parameters 0.0 0.0 0.0 nm 0.0 X.X 0.0 deg"|
|19|gamma|Gamma (deg)|The gamma angle, from "Cell parameters 0.0 0.0 0.0 nm 0.0 0.0 X.X deg"|
|20|prorad|Profile Radius (nm^-1)|The profile radius, from "profile_radius = X"|
|21|detdx|Detector X Shift (mm)|The detector x shift from "predict_refine/det_shift x = X y = 0 mm"|
|22|detdy|Detector Y Shift (mm)|The detector y shift from "predict_refine/det_shift x = 0 y = X mm"|
|23|reslim|Diffraction Resolution Limit (nm^-1)|The diffraction resolution limit, from "difraction_resolution_limit = X nm^-1 ..." Programmatically, the nm^-1 is used rather than Angstroms because Angstroms may have value Inf for a diffraction resolution limit of 0 nm^-1.|
|24|nref|Number of Reflections|The number of reflections from "num_reflections = X"|
|25|nsref|Number of Saturated Reflections|The number of saturated reflections from num_saturated_reflections = X"|
|26|niref|Number of Implausibly Negative Reflections|The number of implausibly negative reflection from num_implausible_reflections = X"|
|27|o1|astar[0] nm^-1|The first value in the astar vector, from "astar = X 0 0 nm^- 1"|
|28|o2|astar[1] nm^-1|The second value in the astar vector, from "astar = 0 X 0 nm^-1"|
|29|o3|astar[2] nm^-1|The third value in the astar vector, from "astar = 0 0 X nm^-1"|
|30|o4|bstar[0] nm^-1|The first value in the bstar vector, from "bstar = 0 0 X nm^- 1"|
|31|o5|bstar[1] nm^-1|The second value in the bstar vector, from "bstar = 0 0 X nm^-1"|
|32|o6|bstar[2] nm^-1|The third value in the bstar vector, from "bstar = 0 0 X nm^-1"|
|33|o7|cstar[0] nm^-1|The first value in the cstar vector, from "cstar = 0 0 X nm^- 1"|
|34|o8|cstar[1] nm^-1|The second value in the cstar vector, from "cstar = 0 0 X nm^-1"|
|35|o9|cstar[2] nm^-1|The third value in the cstar vector, from "cstar = 0 0 X nm^-1"|
|36|sfile|Stream File|The name of the stream file the pattern was read from|
|37|istart|Begin of Chunk Pointer|The byte offset to the start of the chunk within the stream file (first character of "----- Begin chunk -----"). Note that byte offsets depend on newline interpretation which is platform dependent. "i" is used for image because "c" is used for crystal.|
|38|iend|End of Chunk Pointer|The byte offset to the end of the chunk (last character of "-- --- End chunk -----" including newline). Note that byte offsets depend on newline interpretation which is platform dependent. "i" is used for image because "c" is used for crystal.|
|39|cstart|Begin Crystal Pointer|The byte offset to the start of the crystal (first character of "--- Begin crystal". Note that byte offsets depend on newline interpretation which is platform dependent.|
|40|cend|End Crystal Pointer|The byte offset to the end of the crystal (last character of "-- - End crystal" including newline). Note that byte offsets depend on newline interpretation which is platform dependent.|
|41|pstart|Begin Peaks Pointer|The byte offset to the end of the line "Peaks from peak search" including the newline. Note that byte offsets depend on newline interpretation which is platform dependent.|
|42|pend|End Peaks Pointer|The byte offset to the beginning of the line "End of peak list". Note that byte offsets depend on newline interpretation which is platform dependent.|
|43|rstart|Begin Reflections Pointer|The byte offset to the end of the line "Reflections measured after indexing" including the newline. Note that byte offsets depend on newline interpretation which is platform dependent.|
|44|rend|End Reflections Pointer|The byte offset to the beginning of the line "End of reflections". Note that byte offsets depend on newline interpretation which is platform dependent.|
|45|multiid|Crystal # On Frame|In contrast to multi, this is the order the crystals are found within a chunk. A chunk with three crystals would have 3 lines in the dat file and the first would have 1, the second 2 and the third 3 as the value.|
|46|multi|Crystals Per Frame|This is the total number of crystals found within a chunk of a stream file. A chunk with three crystals would have 3 lines in the dat file, one for each crystal, and each one would have the value 3 for this column. A non-indexed chunk would have a value of 0.|
|47|vol|Crystal Volume (nm^3)|The volume of the crystal, calculated using: V = a * b * c * sqrt(1 - cos(al)**2 - cos(be) **2 - cos(ga)**2 + 2 * cos(al) * cos(be) * cos(ga)), documented here.|

# List Columns

|Col#|Column Name|GUI Name|Description|
|---|---|---|---|
|1|ifile|Image File (cxi/hdf5)|The image file name, the first part of the line after splitting on white space|
|2|run|Run|The run from the regular expression '.*r(\d{4})' on ifile|
|3|class|CXI Class|The cxi class, detected from image file names matching the cheetah format "experiment-r0000-classX*.(h5|cxi).|
|4|subcxi|CXI File #|The cxi file number, detected from image file names matching the cheetah format "experiment-r0000-cXX.(h5|cxi)". Since event numbers are only unique to a file, an approximate time sort would have to be by run, then subcxi, and then event.|
|5|event|Event|The second part of the line after splitting on white space, stripping the first two characters corresponding to '\\'|
6|basename|Image File Basename|os.path.basename(ifile)|
