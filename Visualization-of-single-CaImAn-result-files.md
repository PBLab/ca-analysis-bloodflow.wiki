A simple GUI to visualize CaImAn result files is included in the `visualize_ep_results.ipynb` Jupyter Notebook. 

1. Connect to our server: `ssh -X my_username@132.66.42.105` and write the following in the terminal:
2. `source activate py36pysight`
3. `cd /data/MatlabCode/PBLabToolkit/CalciumDataAnalysis/python-ca-analysis-bloodflow/ca_analysis`
4. `jupyter notebook`
5. In the browser tab, double click the `visualize_ep_results.ipynb` file.

Once you're able to run the notebook file you have to input the proper filename of the `.npz` file and run the cells. You'll see a small slider that lets you view each cell's dF/F trace.