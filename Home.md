Welcome to the HyperEstimator wiki!
# Generating candidate solutions with Grammatical Evolution

**HyperEstimator** is an approach to tuning hyperparameters for a Convolutional Neural Networks architecture using a suite of three models – Grammatical Evolution, a grammar-based evolutionary algorithm, Linear Regression, and Bayesian Optimisation
Following is the step-by-step guide to implementing HyperEstimator or recreating experiments from the paper.

## Defining the dataset
The image dataset should be contained in the folder `src/datasets`. For the process of tuning the hyperparameters, you will need a sample of 5% of the data. For sampling, this data, `splitfolders` library can be used. You can refer to the official documentation of splitfolders from [here](https://pypi.org/project/split-folders/). The sample data we have used in defined [here](https://github.com/gauriivaidya/HyperEstimator/tree/main/src/dataset).
## 	Defining the fitness function
A fitness function is contained in the folder `src/fitness`.  The fitness file used in our experimentation is already defined in the [folder](https://github.com/gauriivaidya/HyperEstimator/blob/main/src/fitness/hyperestimator_fitness.py). 
## Defining BNF grammar
The grammar for GE is defined in the form of Backus-Naur Form Grammar and contained in the folder `grammars/`. The grammar used in the experimentation is defined [here](https://github.com/gauriivaidya/HyperEstimator/blob/main/grammars/hyperestimator.bnf).
## Defining evolutionary parameters
The evolutionary parameters for GE are contained in the folder `parameters/`. The parameters used in the experiments are contained [here](https://github.com/gauriivaidya/HyperEstimator/blob/main/parameters/hyperestimator_params.txt).
## Running experiments
The code for running the evolutionary experiments is as follows:
`python scripts/experiment_manager.py --parameters hyperestimator_params.txt --runs 5 --experiment_name hyperestimator --fitness hyperestimator_fitness`

# Finding Optimal Hyperparameters with Supervised Machine Learning
The code for post-processing of the candidate solutions of GE is available in the [Jupyter notebook](https://github.com/gauriivaidya/HyperEstimator/blob/main/HyperEstimator.ipynb).

