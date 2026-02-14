# [cite_start]Context is Everything: NPLm Contextual Saturation Analysis [cite: 1, 23, 46]

[cite_start]**Institution:** Manipal Institute of Technology, MAHE [cite: 4, 19]  
[cite_start]**Program:** Bachelor of Technology in Data Science and Engineering [cite: 8, 10, 11]  
[cite_start]**Faculty Guide:** Dr. Adarsh Rag S [cite: 14, 15]

## 📌 Problem Statement
[cite_start]The Neural Probabilistic Language Model (NPLm) works on a fixed length sliding context window for n-previous words but this lacks empirical evidence to show the exact point in the context length where we get diminishing returns on scaling context length. [cite: 23] [cite_start]This lack of a defined contextual saturation point prevents us from maximizing information capacity of these architectures. [cite: 24]

## 🎯 Primary Objectives
This project deconstructs language modeling from first principles to systematically analyze the cost of context. The core objectives are:
* [cite_start]To replicate foundational NPLm as a benchmark for evaluating the prediction of the model. [cite: 27]
* [cite_start]To systematize the effect of the scaling of the context window on predictive Perplexity. [cite: 28]
* [cite_start]To determine Contextual Saturation Point where the input context leads to diminishing returns in accuracy. [cite: 29]
* [cite_start]To visualize the Perplexity loss across different context lengths. [cite: 30]

## ⚙️ Methodology & System Architecture

![NPLm Architecture Placeholder](docs/images/architecture.png)

### 1. Data Preparation
* [cite_start]**Corpus Processing:** Made use of the brown corpus, clustering the vocabulary to the top 10,000 frequent tokens and mapping rare words to a <UNK> token. [cite: 36]
* [cite_start]**Sliding Window:** Transformed raw data into (X,y) pairs where X stands for a fixed length sequence of previous tokens used to predict the target y. [cite: 37]

### 2. Model Structure
* [cite_start]**Architecture:** Implemented the foundational 2003 NPLm consisting of an embedding layer, a tanh activation layer (hidden) and a multi-label output. [cite: 33] 
* [cite_start]**Parameter Control:** Maintain constant dimensions of embedding and hidden layer to isolate the context window for analysis. [cite: 34]

### 3. Training & Saturation Analysis
* [cite_start]**Window Scaling Strategy:** Took many values of the context window n spaced exponentially (e.g., 2, 4, 8, 16, 32) to observe model behaviour across varied sizes. [cite: 39] [cite_start]Standard weights and optimization parameters for all iterations ensure performance changes were purely context-driven. [cite: 40]
* [cite_start]**Loss and Optimization:** Made use of cross entropy loss and Adam optimizer, using early stopping to make sure models were compared at their peak generalization. [cite: 42]
* [cite_start]**Convergence Detection:** Performance was based on Perplexity loss, interpreting it as the model's level of uncertainty. [cite: 45] [cite_start]Defined the "Contextual Saturation Point" as the point where the Perplexity reduction across different contextual window lengths plateaus. [cite: 46]

## 📊 Expected Outcomes & Empirical Proofs
* [cite_start]**Identification of the Horizons:** Determine the exact "Contextual Saturation Point" where after this there is minimal effect on Perplexity Loss. [cite: 49]
* [cite_start]**Marginal Diminishing Returns:** Refers to the sharp decline in the rate of improvement where window expansions after this yield less than 1% improvement in accuracy. [cite: 50]
* [cite_start]**Semantic Resolution Ceiling:** Showed by t-SNE that word clusters stabilize at saturation point, which suggests a limit to the conceptual clarity of multi-layer perceptron. [cite: 51]
* [cite_start]**Confirmation of Linear Limits:** Through analysis we found that this model has a memory ceiling where adding more words will not help, which points to the clear limitation of this model and the need for models like RNNs and Transformers. [cite: 53]

## 🚀 Local Setup & Installation
Ensure you have Python 3.8+ installed. 

```bash
git clone [https://github.com/Enryu-bit/Context-Is-Everything.git](https://github.com/Enryu-bit/Context-Is-Everything.git)
cd context-is-everything
pip install -r requirements.txt