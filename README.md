# COMP90086 Computer Vision Final Project

Author: Chang-Wei Chen, Yee Kiu Yeung

Student ID: 1644789, 1568135

## Environment Setup Instruction:

1. Create and activate a Python environment
   
  `conda create -n CV python=3.11.13`

  `conda activate CV`
  
2. Install required packages in the final project jupyter notebook
  
  

Several library is imported in this assignments, includes:

- numpy [(Link)](https://numpy.org/)

- pandas [(Link)](https://pandas.pydata.org/)

- matplotlib [(Link)](https://matplotlib.org/)

- scikit-learn [(Link)](https://scikit-learn.org/stable/api/index.html "Link")

- itertools [(Link)](https://docs.python.org/3/library/itertools.html)

- tensorflow [(Link)](https://www.tensorflow.org/)

- pytorch [(Link)](https://pytorch.org/get-started/locally/)
## Execution

1. Open this Jupyter notebook in VSCode or any IDE
2. Put the dataset in the directory of 'comp-90086-nutrition-5-k/Nutrition5K' and name it as ‘nutrition5k\_train.csv’Prepare the dataset and place it in the apropriate directory
3. Click "Run All" to execute the code

## Additional File

1. Final validation MSE loss graph:


3 CSV files are stored for history validation MSE loss for each epoch, including:

* CNN file: cnn\_mse\_history.csv
* AutoEncoder file: ae\_mse\_history.csv
* ResNet file: resnet\_mse\_history.csv

2. The prediction output file name is predictions.csv
