Once you've run CaImAn on each of your timelapse recordings, you may wish to aggregate all of the obtained results into an easier-to-inspect format, one that will also include the analog recordings of the mouse's movement and air puffs you (may) have conducted. The way to conduct this analysis is pretty similar to the broader option of [TAC-like experiments](https://github.com/PBLab/python-ca-analysis-bloodflow/wiki/Analysis-of-TAC%E2%80%90like-experiments), but is simpler since we're dealing with a single day of recordings.

The entry point to the analysis is through the `CalciumAnalysisOverTime()` class, located in the file `calcium_over_time.py`. Running the class' main method, `run_batch_of_timepoints()` should write to disk an analyzed file with a `.nc` extension (netCDF) for each calcium recording you've made. Once this stage is complete, aggregation of these files into a single data structure is done using the `CalciumReview()` class in `calcium_trace_analysis.py`. Below you'll find detailed instructions of how to continue. Note that much like the TAC-like experiments analysis, running this pipeline to its full extent might also require some Python skills.

## Preparations
1. Your data should be organized under a single parent folder in our QNAP. It's fine to have sub-folders inside that parent, that may include the different mice you used, for example. Each timelapse recording should have a corresponding `results.npz` file that was generated using the CaImAn pipeline. If you recorded analog data, make sure that you have an `analog.txt` file for each recording as well. 
2. Connect to our server as you did when analyzing the CaImAn data: `ssh -X myusername@132.66.42.105`. Write in the terminal `code /data/MatlabCode/PBLabToolkit/CalciumDataAnalysis/python-ca-analysis-bloodflow`. This will open an editor called "VSCode" in that folder. 

## Running the analysis
1. On the left hand side, find and open the file `calcium_over_time.py` located inside the `ca_analysis` folder. If you don't see a list of files to the left, click the "pages" icon on the top.
2. Scroll to the bottom of the file, under the `if __name__ == '__main__':` line.
3. The first thing to do is to set the parent folder containing the data. You should see the `folder = Path(r'')` line there. Write the name of the parent folder between the two `'`. For example: `folder = Path(r'/data/David/THY1_GCAMP_202020'). Notice the leading `/`. Leave the two next lines untouched: `assert folder.exists()` and `res = CalciumAnalysisOverTime(foldername=folder, serialize=True)`.
The next couple of lines define the `regex` variable. Please consult Hagai on what to do with it exactly if your Python skills don't allow you to follow it around and see what it does.
4. The next line runs the code: `res.run_batch_of_timepoints(**regex)`.
5. The next line is commented out (i.e. starts with `#`). It should be commented out when you've already generated the `.nc` file per recording. Leave it commented out if this is the first time you're running this analysis on this specific data.
6. If everything is set run the code. Right click on the editor and click "Run Python File in Terminal". This will take a while, so keep your computer connected and go do something else.

## Analyzing the analysis
By the end of the run each recording should have an accompanying `.nc` file. If one of them is missing please look for errors in the terminal window. If you don't see any, or you do but unsure of what to do with it, please contact Hagai. In addition, another `.nc` file should've been generated in that parent folder, called `data_of_day_X.nc`. This file contains the aggregated results from all recordings, and we'll use it to analyze display the results.

The class used to analyze this (final) `.nc` file is `CalciumReview()`, located in `calcium_trace_analysis.py`. 
1. Scroll to its bottom.
2. The input for the class is foldername containing the file `data_of_day_X.nc`, and it should be similar to the format from the previous script (`Path(r'/path/to/folder')`). 
3. Instantiate the class using `ca = CalciumReview(folder)`.
4. Define which specific analysis functions you would like to call on the data. The list of functions can be found in the `AvailableFuncs` enum, but the default choice (which should already be present in the file) is all functions.
5. Define the epoch you'd like to analyze - 'spont', 'stim', 'all', 'run', etc.
6. Call `ca.apply_analysis_func(analysis_methods, epoch)