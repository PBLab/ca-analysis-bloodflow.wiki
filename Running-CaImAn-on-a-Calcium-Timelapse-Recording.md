## Introduction
[CaImAn](https://github.com/flatironinstitute/CaImAn), or Calcium Imaging Analysis, is one of the leading frameworks for the analysis of calcium recordings. CaImAn includes all major components that are needed for this type of analysis, including motion correction (rigid and non-rigid), source extraction (identifying the active components) and dF/F calculation. Most of the calcium data that was acquired in our lab in recent years has been analyzed with different CaImAn versions.

CaImAn is a Python framework that requires as its input a `tif` file, containing only a single channel with the calcium data. CaImAn also has a significant numbers of parameters that are bound to it, although most of them are irrelevant for the data we record in our lab. The output of the analysis is a file (`*.npz`), that has to be read with Python, containing most importantly the dF/F values calculated from the data, but also a few other parameters that can be of use.

Our lab uses a slightly modified CaImAn scripts which contain improvements to the more technical parts of the framework, like running more than one recording with a single command, or automatically separate spectral channels. None of the "interesting" functionalities, including the main algorithm, have changed.

Currently the preferred way to run CaImAn is in the `power8` server, a cluster of servers offered by TAU which in which we rent a few cores, some RAM and some disk space. If, for some reason, you wish to perform the analysis on a different server, please contact Hagai.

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
5. We're now almost ready to move the data, but before doing so we have to create a new directory that will "accept" our `tif`s in their new home, the `power8` cluster.
5. *Copy the data:* type in `cp Hagai/VIP_experiment_010119/*.tif /`




