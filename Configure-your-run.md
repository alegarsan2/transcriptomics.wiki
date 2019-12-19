## 1) Edit the configuration file config.yml with:  
   a) Number of CPUs, GPUs, and memory in GB available to run the tool.  
   b) Your input data with the absolute or relative path to the files below:    
        - edge lists: networks  
        - node attributes: extra gene features  
        - train_node_labels: labeled protein coding gene list  
        - test_node_labels (optional): same as above with labels from the test set
   c) Your choice of models to run: True, for running False, for dropping

## 2) Edit the Makefile (if needed):
 in order to use part of the provided pipeline, remove the part you do not want to use from the last line. 
For example, if you do not have a test set:   
    ```Bash
    .PHONY: data-multi-layer data-merged-layer data random-walks embeddings validation test predict pipeline node2vec-image
    ```  
    becomes  
    ```Bash
    .PHONY: data-multi-layer data-merged-layer data random-walks embeddings validation predict pipeline node2vec-image
    ```  
    and  
    ```Bash
    pipeline: $(MAKE) data random-walks embeddings validation test predict
    ```  
    becomes  
    ```Bash
    pipeline: $(MAKE) data random-walks embeddings validation predict
    ```