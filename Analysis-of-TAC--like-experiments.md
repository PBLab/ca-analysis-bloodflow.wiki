# Overview

A common experimental protocol in our lab is a TAC-like experiment: Imaging of multiple mice, each having multiple FOVs, over multiple days. Each mice, besides an ID, might also be subjected to some experimental protocol, like hyper- or hypo-perfusion. The data for each mouse typically includes a 2P timelapse recording of each FOV and simultaneous analog recordings of air puffs and mouse movement. This repository assumes that all 2P recordings were already analyzed by CaImAn and the results file were generated and saved (in the same folder as their "parent" stack). It also requires all of the relevant files to be under one parent folder.

This repository contains several files directed at performing general analysis to this data - "coupling" of the analog data and the analyzed fluorescence data, by slicing each recording into a number of "epochs", each marking a different condition the mouse underwent. This slicing means that for each mouse we can ask for the dF/F data acquired when the mouse was running and feeling an air puff, or when it was standing still and receiving a juxtaposed puff, or only for the times the mouse wasn't running, regardless of the puff status. These slices might also include the vascular occluder protocol, if applicable. The slicing itself is done by "multiplying" an instance of a class containing the analog data with an array containing the fluorescence data. We use the term "multiply" since in the code, it looks like `AnalogData() * dff_array` - we overloaded the `*` operator to behave this way. This makes the code a bit clearer to read, and also increases the reusability of this function.

The general outline of the algorithm is to find all relevant FOVs. Relevant FOVs are ones that contain the analyzed fluorescence data, as well as an analog recording. It then iterates over each FOV, analyzing it separately (this is done by the `SingleFovParser` class), creating these mentioned slices for that specific FOV of that specific mouse. Each FOV can then be serialized into a single `NetCDF (.nc)` file that can be saved for later analysis. The next step is to "concatenate" all of these individual objects into a single `xarray.DataArray`, one for each experimental day. This `DataArray` has indices pointing back to the origin of the data (mouse ID, condition and FOV), so that none of the metadata is lost. After the creation of the large `DataArray`, further analysis and display can be done.

# Usage

To run the basic algorithm one uses the `clacium_over_time.py` file, and the `CalciumAnalysisOverTime` class in it. This class only requires a foldername to get started. However, you can supply a specific glob string to match only certain `.tif` stacks in that folder. To start parsing the files, you should call the `run_batch_of_timepoints()` method. This method creates all `SingleFovParser()` instances, writes them to disk and concatenates them after each FOV was analyzed.

If you already have existing `.nc` files use the `generate_da_per_day` method to only create the "daily DataArrays", which are files named `data_of_day_x.nc` that aggregate all of the data gathered in that day. These files are usually located in the parent directory of the data and are typically quite large. They are the basis of any further analysis which can be run.

# Metadata
If you truly wish to retain the metadata of each mouse, you should keep this information in the filename for each individual timelapse recording. This parsing is done by the `FluoMetadata` class located in the `fluo_metadata.py` file. The parsed metadata includes (in this order and form):

* Mouse ID - a number at the start of the filename.
* Condition - either `HYPER` or `HYPO`.
* Day of experiment - `DAY_N`, where `N` can be any number (with one or more digits).
* Field of view number - `FOV_N`, where `N` can be any number (with one or more digits).

Thus, a typical filename may look like: `626_HYPER_DAY_0_FOV_1_00001.tif`. More metadata can be provided in the filename, and as long as it doesn't contain the mentioned "fields", and it shouldn't matter for the parse.

Some other metadata is parsed as well, like the date of creation of the original recording, framerate, number of channels and more. In principle, adding more metadata is as easy as adding a new attribute to the `FluoMetadata` class.