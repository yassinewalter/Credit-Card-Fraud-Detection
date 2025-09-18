## 📊 Dataset

This project uses the Credit Card Fraud Detection dataset, which contains:

- **284,807 transactions** made by European cardholders in September 2013
- **492 fraudulent transactions** (0.172% of all transactions)  
- **Features V1-V28**: PCA-transformed features for privacy protection
- **Time**: Seconds elapsed between each transaction and the first transaction
- **Amount**: Transaction amount in euros
- **Class**: Target variable (0 = Normal Transaction, 1 = Fraudulent Transaction)

### 📥 Data Sources

**Primary Source**: [Kaggle Credit Card Fraud Detection Dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

**Original Research**: 
- **Paper**: "Calibrating Probability with Undersampling for Unbalanced Classification"
- **Authors**: Andrea Dal Pozzolo, Olivier Caelen, Reid A. Johnson, Gianluca Bontempi
- **Conference**: IEEE Symposium on Computational Intelligence and Data Mining (CIDM), 2015
- **DOI**: [10.1109/CIDM.2015.7357824](https://doi.org/10.1109/CIDM.2015.7357824)

**Additional References**:
- ULB Machine Learning Group: [mlg.ulb.ac.be](https://mlg.ulb.ac.be)
- Worldline Research: Credit card fraud detection research
- Université Libre de Bruxelles (ULB): Machine Learning Group

### 📋 Dataset Characteristics

| Attribute | Details |
|-----------|---------|
| **Format** | CSV file |
| **Size** | ~144 MB |
| **Rows** | 284,807 transactions |
| **Columns** | 31 features (including target) |
| **Missing Values** | None |
| **Anonymization** | PCA transformation applied to sensitive features |
| **Time Period** | September 2013 (2 days) |
| **Geographic** | European cardholders |

### 🔄 Data Preparation Steps

1. **Download the dataset**:
   ```bash
   # Option 1: Direct download from Kaggle
   kaggle datasets download -d mlg-ulb/creditcardfraud
   
   # Option 2: Manual download from the link above
   ```

2. **Extract and place the file**:
   ```bash
   unzip creditcardfraud.zip
   mv creditcard.csv data/
   ```

3. **Update file path in scripts**:
   ```python
   # Update this line in all Python files
   df = pd.read_csv("data/creditcard.csv")
   ```

### ⚖️ Data Ethics & Privacy

- **Anonymization**: All sensitive features (V1-V28) are PCA-transformed
- **No Personal Data**: No names, addresses, or direct identifiers
- **Research Purpose**: Dataset intended for academic and research use
- **Compliance**: Follows European data protection standards

### 📖 Citation

If you use this dataset in your research, please cite:

```bibtex
@inproceedings{dal2015calibrating,
  title={Calibrating Probability with Undersampling for Unbalanced Classification},
  author={Dal Pozzolo, Andrea and Caelen, Olivier and Johnson, Reid A and Bontempi, Gianluca},
  booktitle={Symposium on Computational Intelligence and Data Mining (CIDM)},
  pages={159--166},
  year={2015},
  organization={IEEE}
}
```

### 🚨 Important Notes

- **File Size**: The dataset is ~144MB, ensure sufficient disk space
- **Memory Requirements**: Minimum 2GB RAM recommended for processing
- **License**: Dataset available under Database Contents License (DbCL) v1.0
- **Updates**: This is a static dataset from 2013, no real-time updates available