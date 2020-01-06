## Install & run test

Create your Tiresias directory:  
`mkdir Tiresias`

Clone the git repository:  
`git clone https://github.com/RausellLab/tiresias`  
or  
`git clone git@github.com:RausellLab/Tiresias.git`  

Enter the git directory:  
`cd Tiresias/`

Setup your conda environment and activate it:  
`conda env create -f environment.yml && conda activate tiresias`

Pull node2vec docker image:  
`make node2vec-image`

If docker is not found, try first to run:  
`python3 -m pip install --user docker`

Run test with the dummy data provided to make sure Tiresias is ready to use:  
`make pipeline`

See the results (with MLFlow: https://mlflow.org/):  
`mlflow ui`
Go to **http://localhost:5000/** in your web browser.

Once you're done, clean up the intermediary and output files created by the pipeline, otherwise your outputs from your next run will end up being mixed with the run before:  
`make clean-all`

After having installed the conda and docker dependencies and cloned the Tiresias git package as presented in the [README](www.asdfas.com) file, and before running it for your disease gene list of interest, check the [Short Guidelines](www.google.es) below and/or the longer ones following for a more comprehensive understanding of each step.