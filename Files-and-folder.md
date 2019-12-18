## List of pipeline folders
data: 	input datasets (networks in edge_lists, extra node features optionally (node_attributes), and the labeled protein coding genes based on the disease gene list (train_node_labels) and optionally the test set genes (test_node_labels).

_parameters_:	parametrization of the models.

_src_:	core code of Tiresias. Includes all models, bagging, LOOCV, artifacts folder creation (intermediate files), mlruns visualization folder creation (AUC of the cumulative distribution curve, positive label ranks, assessment metrics such as Wilcoxon rank-sum and signed-rank, Pearson’s and Spearman’s coefficients). 

## List of pipeline files
_README_: 	instructions for Tiresias installation and use.

_config.yml_: 	file to be user-update with the relevant system resources, input files paths, and the methods selection.

_Makefile_: 	all available steps of the run, the pipeline of Tiresias.

_environment.yml_: 	dependencies of the run.

_data/_
_node_attributes_: 	optional extra node features file- already provided or user-provided.

_train_node_labels_: file with all protein coding genes and their corresponding label according to the disease gene list. A tab-delimited file with 2 columns: node and label. Node is the index number of the indexed protein coding gene list (), and label is 0 for genes not included in the disease gene list, and 1 for these that are.

_test_node_labels_:	optional file similar to the above (train_node_labels) but where the labels are 0 for genes not included in the test set gene list, and 1 for these that are.

_data/edge_lists/_
_layer*.tsv_: 	network examples. Each network is in a tab-delimited file with 3 columns: src, dst, weight. Unweighted networks need to be weighted (1 as weight of each edge).
_parameters/_
_features_:	file with random walks and skip gram (embeddings) parameters.

_models_validation_:	file with all model parameters for the runs of the validation step of the pipeline, the run on the disease gene list.  

_models_test_:	file with all model parameters for the runs for the optional test step of the pipeline, the run on the test set gene list.  

## List of model configurations  
_direct neighbors_:	label propagation method- no learning  
_label_spreading_: 	label propagation method- no learning  
_rwr_: 	random walk with restart- no learning  
_bagging_gcn_: 	graph convolutional networks  
_bagging_gcn_with_attributes_: 	graph convolutional networks, with extra gene features  
_rwr_m_: 	random walk with restart for multilayer networks- no learning  
_bagging_rgcn_: 	relational graph convolutional networks for weighted networks  
_bagging_rgcn_with_attributes_: 	relational graph convolutional networks for weighted networks, with extra gene features  
_bagging_logistic_regression_: 	node2vec (embeddings) coupled with logistic regression  
_bagging_logistic_regression_with_attributes_: 	node2vec (embeddings) coupled with logistic regression for learning, with extra gene features  
_bagging_mlp_: 	node2vec (embeddings) coupled with multilayer perceptron (MLP) for learning  
_bagging_mlp_with_attributes_: 	node2vec (embeddings) coupled with multilayer perceptron (MLP) for learning, with extra gene features  
