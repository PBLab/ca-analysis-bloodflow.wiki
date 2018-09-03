## Introduction
In some cases we record two channels of data, one being a functional marker (like GCaMP), and the other a morphological marker that stains only some of the cells (a VIP-tdTomato interneurons mouse line, for example). We wish to have the same analysis capabilities we have with other recordings, but to also make the analysis functions "aware" of that second channel. 

## General Pipeline
This feat can be accomplished in a few steps.
1. __Automatically identify co-labeled cells.__ In this first part we parse our data and find these co-labeled cells. To do so we have to point our application at a directory with these stacks _only after_ they were analyzed with CaImAn. The result of this step is an `.npy` file, containing a vector with the indices of the co-labeled cells.
2. __Analyze the data with the proper flag.__ If we wish to conduct a `VascularOccluder` analysis for example, we'll have to give the appropriate flag to the class when we instantiate it, indicating that the `.npy` files are waiting in the folder. The class will take them into account when it does the actual analysis. Currently analysis of both analog data and co-labeled data isn't supported.

## Identifying co-labeled cells
The class responsible is `ColabeledCells`, located in `find_colabaled_cells.py`. Its definition:

```python
@attr.s
class ColabeledCells:
    """ 
    Analyze a TIF stack with two channels, one of them 
    shows functional activity and one is only morphological. The code
    finds the co-labeled cells and returns their indices.
    """
    tif = attr.ib(validator=instance_of(pathlib.Path))
    result_file = attr.ib(validator=instance_of(pathlib.Path))
    activity_ch = attr.ib(validator=instance_of(TiffChannels))
    morph_ch = attr.ib(validator=instance_of(TiffChannels))
    cell_radius = attr.ib(default=12, validator=instance_of(int))
    verbose = attr.ib(default=False, validator=instance_of(bool))
    colabeled_idx = attr.ib(init=False)
    unlabeled_idx = attr.ib(init=False)
    raw_data = attr.ib(init=False)
    num_of_channels = attr.ib(init=False)
    act_data = attr.ib(init=False)
    morph_data = attr.ib(init=False)
    act_img = attr.ib(init=False)
    morph_img = attr.ib(init=False)
    struct_element = attr.ib(init=False)
```
#### `tif` 
The original (two channel) TIF stack.
#### `result_file`
The name of the `XXX_results.npz` file for that stack.
#### `activity_ch`
A `TiffChannels` instance with the channel containing the functional fluorophore (GCaMP) information.
#### `morph_ch`
A `TiffChannels` instance with the channel containing the morphological data.
#### `cell_radius`
Radius of cell objects in pixels.
#### `verbose`
If `True`, will show plots of the cells it found. Can be used to monitor the performance of the algorithm.

As you might have realized, this class only deals with a single `tif`. If you want to process a full directory of such `tif`s, you should run the `batch_colabeled(folder)` function from the same file, which does the thing you wish.