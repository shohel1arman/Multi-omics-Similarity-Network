# multi-omics-similarity-network, research

```markdown
# MOGONET: Multi-Omics Graph Convolutional NETworks

An implementation of the **MOGONET** framework for multi-omics integration and disease classification. This repository specifically implements the systematic evaluation of different sample similarity network construction strategies (Cosine, RBF, and Hybrid) as described in the 2026 PLOS One study[cite: 3, 23, 114].

## 📋 Requirements
* **Python 3.12+**
* PyTorch
* Scikit-learn
* Pandas
* Numpy
* Matplotlib

## 🚀 Usage

### 1. Data Preparation
[cite_start]Ensure your data folder (e.g., `BRCA/` or `ROSMAP/`) contains the following CSV files[cite: 81, 308, 309]:
* `labels_tr.csv` & `labels_te.csv`: Training and testing labels.
* `1_tr.csv`, `2_tr.csv`, `3_tr.csv`: Training features for each omics view (e.g., mRNA, Meth, miRNA).
* `1_te.csv`, `2_te.csv`, `3_te.csv`: Testing features for each omics view.

### 2. Training the Model
Run the main script to start the pretraining and training process:
```bash
python main_mogonet.py

```

* **Pretraining**: GCNs are pretrained for 500 epochs.
* **Training**: The full GCN+VCDN pipeline is trained for 2500 epochs.
* **Outputs**: Training/Testing curves are saved to the `plots/` directory, and the best-performing model is saved to the `best_model/` folder.

### 3. Feature Importance (Biomarker Discovery)

To identify top-ranking features after training, utilize the `feat_importance.py` module:

```python
from feat_importance import cal_feat_imp, summarize_imp_feat

# Calculate and print top 30 features
feat_imp = cal_feat_imp('BRCA', 'BRCA/best_model', [1,2,3], num_class=5)
summarize_imp_feat([feat_imp], topn=30)

```

## 🧠 Key Components

* **GCN_E**: Graph Convolutional encoder for extracting modality-specific representations.
* **VCDN**: View Correlation Discovery Network for cross-omics label-space fusion.
* **Similarity Metrics**: Supports Cosine Similarity, RBF, and Hybrid (Cosine + RBF) constructions.

## 📊 Evaluation Metrics

The model tracks the following metrics during the test interval:

* 
**Accuracy (ACC)** 


* 
**F1-Score** (Weighted and Macro) 


* 
**AUC** 

```

```