# Context is Everything: NPLm Contextual Saturation Analysis

**Institution:** Manipal Institute of Technology, MAHE  
**Program:** Bachelor of Technology in Data Science and Engineering  
**Faculty Guide:** Dr. Adarsh Rag S

## Problem Statement
The Neural Probabilistic Language Model (NPLm) works on a fixed length sliding context window for n-previous words but this lacks empirical evidence to show the exact point in the context length where we get diminishing returns on scaling context length. This lack of a defined contextual saturation point prevents us from maximizing information capacity of these architectures.

## Primary Objectives
This project deconstructs language modeling from first principles to systematically analyze the cost of context. The core objectives are:
* To replicate foundational NPLm as a benchmark for evaluating the prediction of the model.
* To systematize the effect of the scaling of the context window on predictive Perplexity.
* To determine Contextual Saturation Point where the input context leads to diminishing returns in accuracy.
* To visualize the Perplexity loss across different context lengths.

## Methodology & System Architecture

### 1. Data Preparation
* **Corpus Processing:** Made use of the Brown corpus, clustering the vocabulary to the top 10,000 frequent tokens and mapping rare words to a <UNK> token.
* **Sliding Window:** Transformed raw data into (X,y) pairs where X stands for a fixed length sequence of previous tokens used to predict the target y.

### 2. Model Structure
* **Architecture:** Implemented the foundational 2003 NPLm consisting of an embedding layer, a tanh activation layer (hidden) and a multi-label output. 
* **Parameter Control:** Maintain constant dimensions of embedding and hidden layer to isolate the context window for analysis.

### 3. Training & Saturation Analysis
* **Window Scaling Strategy:** Took many values of the context window n spaced exponentially (e.g., 2, 4, 8, 16, 32) to observe model behaviour across varied sizes. Standard weights and optimization parameters for all iterations ensure performance changes were purely context-driven.
* **Loss and Optimization:** Made use of cross entropy loss and Adam optimizer, using early stopping to make sure models were compared at their peak generalization.
* **Convergence Detection:** Performance was based on Perplexity loss, interpreting it as the model's level of uncertainty. Defined the "Contextual Saturation Point" as the point where the Perplexity reduction across different contextual window lengths plateaus.

## Expected Outcomes & Empirical Proofs
* **Identification of the Horizons:** Determine the exact "Contextual Saturation Point" where after this there is minimal effect on Perplexity Loss.
* **Marginal Diminishing Returns:** Refers to the sharp decline in the rate of improvement where window expansions after this yield less than 1% improvement in accuracy.
* **Semantic Resolution Ceiling:** Showed by t-SNE that word clusters stabilize at saturation point, which suggests a limit to the conceptual clarity of multi-layer perceptron.
* **Confirmation of Linear Limits:** Through analysis we found that this model has a memory ceiling where adding more words will not help, which points to the clear limitation of this model and the need for models like RNNs and Transformers.
