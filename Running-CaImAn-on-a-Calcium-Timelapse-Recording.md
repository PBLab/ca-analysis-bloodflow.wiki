## Introduction
[CaImAn](https://github.com/flatironinstitute/CaImAn), or Calcium Imaging Analysis, is one of the leading frameworks for the analysis of calcium recordings. CaImAn includes all major components that are needed for this type of analysis, including motion correction (rigid and non-rigid), source extraction (identifying the active components) and dF/F calculation. Most of the calcium data that was acquired in our lab in recent years has been analyzed with different CaImAn versions.

CaImAn is a Python framework that requires as its input a `tif` file, containing only a single channel with the calcium data. CaImAn also has a significant numbers of parameters that are bound to it, although most of them are irrelevant for the data we record in our lab. The output of the analysis is a file (`*.npz`), that has to be read with Python, containing most importantly the dF/F values calculated from the data, but also a few other parameters that can be of use.

Our lab uses a slightly modified CaImAn scripts which contain improvements to the more technical parts of the framework, like running more than one recording with a single command, or automatically separate spectral channels. None of the "interesting" functionalities, including the main algorithm, have changed.

Currently the preferred way to run CaImAn is in the `power8` server, a cluster of servers offered by TAU in which we rent a few cores, some RAM and some disk space. If, for some reason, you wish to perform the analysis on a different server, please contact Hagai.

## Preparations
1. Have all your data that you wish to analyze in a single folder. It can be divided to sub-folders inside this parent directory.
2. The data should be the raw output of SI, i.e. `.tif` files. It's fine if it has more than one channel.
3. The data should reside in the QNAP - the `data` (not `DATA`) directory in the laser room computer, or the `/data` directory of our server. If you're still not sure, its IP address is `132.66.42.5`. A typical location for your data might look like `/data/Hagai/VIP_experiment_010119`.
4. Connect to TAU's network (either plug a LAN cable, or by using Cisco AnyConnect from home).
5. Open your computer's terminal (or MobaXterm from a Windows computer) and make sure you remember your username and password to our server (`132.66.42.105`) and to the Moodle.

## Moving the data
1. In order for the `power8` cluster to "see" your data, it has to be moved to its own filesystem. 
2. *Connect to our server.* From your terminal (or MobaXterm), write: `ssh -X my_username@132.66.42.105` and press enter, where `my_username` is your server username. If it's the first time you're connecting to the server, it will prompt you for a password. Press enter again. You should now be connected to our lab's server, the large, black computer sitting at the corner of the room.
3. Change the active directory to the home directory of the QNAP: `cd /data`.
4. From here you should be able to locate your data. Assert it's indeed where it should be, write: `ls Hagai/VIP_experiment_010119`, where instead of `Hagai` and `VIP_experiment_010119` write your own folder name and data directory. This should print out all of the files located in that directory. Verify you see everything you're expecting to see there.
5. We're almost ready to move the data, but before doing so we have to create a new directory that will "accept" our `tif`s in their new home, the `power8` cluster. We create a directory by writing `mkdir -p /mnt/pblabfs/pblab/Hagai/VIP_experiment_010119`. Again, switch the names of the directories however you'd like.
6. *Copy the data:* type in `cp Hagai/VIP_experiment_010119/*.tif /mnt/pblabfs/pblab/Hagai/VIP_experiment_010119`. 
    * The `cp` command, which stands for `copy`, copies files from the first folder to the second one. These two folders are separated by a space.
    * `*.tif` is a [glob](https://en.wikipedia.org/wiki/Glob_(programming)) string, which can filter out specific file types. The `*` means "everything", i.e. all file names, and the entire expression `*.tif` means "all files with all names, as long as they end with a `tif`". You can obviously create more elaborate filters, but for now this will do. 
    * `/mnt/pblabfs/pblab` is the general address of the `power8` filesystem in our server.
    * This operation might take a while. The transfer rate is usually about 10-20 MB/s, so several Gigabytes of data might take an hour or so to move.
    * This command only copies, and does not delete, the data from the QNAP. Your data can stay in the QNAP for a while, but it can't stay in the `power8` - it's not another backup, since it's pretty limited in space (~1 TB).

## Running CaImAn
1. We'll now connect directly to the `power8` and run the analysis from there. Your can either disconnect from the server (by typing `exit` or closing the window) or leave it open, and create a new terminal window. In this new window, write `ssh -X my_moodle_username@powerlogin.tau.ac.il`, where `my_moodle_username` is your Moodle username. If this is the first time you're connecting you'll be prompted to enter your password. Do so and press enter. Change your active directory to the `pblab` directory by typing `cd /pblab/pblab`.
2. If this is the first time you're running a job - please continue reading. Else, jump to the next section. We'll now set the Python environment properly. The first thing you have to do is write in the terminal `export PATH=/pblab/pblab/Miniconda/Miniconda/bin:$PATH` and press enter. Then, write `gedit ~/.bashrc`, and inside the new window that pops up, add a new line at the end with the following command: `export PATH=/pblab/pblab/Miniconda/Miniconda/bin:$PATH`. Save and close the window.
2. Before we can actually run CaImAn, we have to customize its parameters. Type in `gedit CaImAn/demos/general/demo_pipe_as_func.py` and observe the editor that just popped on your screen. Scroll down to line 55, or until you see `def main(filename):`. Below this line you can see the parameters used for the entire framework. As I said earlier, you should usually leave them unchanged. Accidentally changing one of them might lead to dire repercussions that will be hard to amend, so **please be careful.** The relevant parameters to change are:
    * `fr`: Frame rate (usually 30.03, or 15.24).
    * `merge_thresh`: The lower it is, the fewer components you'll have. When the analysis returns too many cells, it's a good idea to lower this value from the default `0.8` to about `0.7` or even less.
    * `gSig`: Size of the *radius* of cells in pixels. The structure is `[x, y]`, where `x` is the size in the `x` dimension, and `y` is the size in the `y` dimension. Cells are usually symmetric, so keep `x == y`. This parameter is very important, so if you don't know the radius length in pixels, open one of your stacks in Fiji and find out. If the stack is too big to open on your computer, go back to the previous terminal window (the one that granted you access to our server) and simply type in `fiji`).
    * `min_SNR`: Another method to control the number of output components. The standard value is `2.5`, but if you'll reduce it you'll find more cells.
3. Save the changes and close the editor.
4. We'll now point the server to the folder containing the data. Type `gedit CaImAn/demos/general/multifile_demo_pipe.py`. The editor will now display a custom Python script we wrote that handles your data. Scroll to line 17, where you'll file a `foldername` variable. Change its value so that it points to your directory. In our example, it will look like `'/pblab/pblab/Hagai/VIP_experiment_010119'`. Notice the necessary double `pblab`.
5. Leave the `fnames` variable as `None`.
6. You can change the `glob` variable to be whatever you wish. You should usually write a simple `*.tif`, though, which means "go through the directory and all sub-directories and find all files that end with `.tif`".
7. If your data has two channels, assert that `dual_channel = True`. The first channel will be analyzed in CaImAn. Else, write `dual_channel = False`.
7. Save the file an close the editor.
8. _Run CaImAn:_ write `qsub -q pablo -e /pblab/pblab /pblab/pblab/CaImAn/run_caiman_power8.sh`. This tells the cluster to start doing its job.

## Monitoring the run
Immediately after the previous `qsub` command, you were supposed to receive a message in the terminal such as the following: `1698925.power8.tau.ac.il`. The first number is the `JobID` of this process. To check on the servers, write `qstat 1698925`. It should print a table with a few parameters on this run. Their values are usually less important - it's only essential that you receive a table back. If you receive a message like `qstat: Unknown Job Id 1698925.power8.tau.ac.il` you either typed in the wrong number, or that there was a problem. If you're convinced the number is right, type `ls` to see the files in your current folder. If you see a file name `run_caiman_power8.sh.e1698925` it means that there was an error running CaImAn. Type `cat run_caiman_power8.sh.e1698925` and look at the bottom of the printout to discover what went wrong. If you can debug it yourself - that's amazing, you should feel really good about yourself. Else - contact Pablo/Hagai for guidance.

## Post-processing the output
After an hour or two, or perhaps a day or two, the job will end. You'll still see files like `run_caiman_power8.sh.e1698925`, but they will not contain any error at their finale. If you're not sure whether the run was successful or not, type `ls /Hagai/VIP_experiment_010119` and observe the list of files in your directory. CaImAn should write a single `XXX_results.npz` file for every input file you gave it, where `XXX` is the original filename. If you see a corresponding `XXX_results.npz` for every `.tif` recording you have, then the pipeline finished successfully. 

In this successful case, you'll now need to transfer the result files back to the QNAP so that they could be accessed more easily. Open a terminal session and connect back to our server (don't close the `power8` yet) using `ssh -X my_username@132.66.42.105`, where `my_username` is your username to our server. After you've connected, simply type `cp /mnt/pblabfs/pblab/Hagai/VIP_experiment_010119/*results.npz /data/Hagai/VIP_experiment_010119` to transfer the data. These `results.npz` files are lighter, and so this copy shouldn't take more than a couple of minutes.

Finally, delete the files in the `power8`. Change back to your `power8` terminal and type `cd /pblab/pblab` to change your active directory, and then type `rm -rf Hagai/VIP_experiment_010119/*` to delete everything, including the folder.

Congratulations! You've successfully run CaImAn. 

## What's next?
If you want to visualize your results, go check the corresponding wiki page, [right here](https://github.com/PBLab/python-ca-analysis-bloodflow/wiki/Visualization-of-single-CaImAn-result-files).