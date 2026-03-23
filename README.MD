# 📊 Comparative Study of Transformer Models for Sinhala–English Translation

## 📌 Overview

This project presents a comparative evaluation of Transformer-based Neural Machine Translation (NMT) models for Sinhala–English translation, a low-resource language task.

Three pretrained models were evaluated under identical conditions:

* MarianMT
* mBART-50
* mT5-small

The performance was measured using BLEU and METEOR metrics.

---

## 🎯 Objectives

* Evaluate pretrained Transformer models for translation
* Compare model performance using standard metrics
* Analyze challenges in low-resource language translation

---

## 🧠 Technologies Used

* Python
* Jupyter Notebook
* Hugging Face Transformers
* NLTK
* sacreBLEU

---

## 📂 Project Structure

```
├── A_Comparative_Study_of_Transformer.ipynb
├── dataset/
├── results/
└── README.md
```

---

## ⚙️ How to Run

1. Open the Jupyter Notebook file
2. Run all cells step by step
3. View results and evaluation metrics

*Note: This project is designed for academic demonstration purposes.*

---

## 🚀 Workflow

1. Load OPUS-100 Sinhala–English dataset
2. Preprocess text data
3. Apply Transformer models
4. Generate translations
5. Evaluate using BLEU & METEOR
6. Compare results

---

## 📊 Evaluation Metrics

* **BLEU Score** → Measures n-gram overlap (accuracy)
* **METEOR Score** → Measures semantic similarity (precision + recall)

---

## 📈 Results

### 🔹 BLEU Score Comparison

| Model     | BLEU Score |
| --------- | ---------- |
| MarianMT  | 16.19      |
| mBART-50  | **21.82**  |
| mT5-small | 0.04       |

---

### 🔹 METEOR Score Comparison

| Model     | METEOR Score |
| --------- | ------------ |
| MarianMT  | 0.31         |
| mBART-50  | **0.38**     |
| mT5-small | 0.00         |

---

### 🔹 Key Findings

* 🥇 **mBART-50 achieved the best performance** in both BLEU and METEOR
* 🥈 MarianMT showed moderate translation quality
* ❌ mT5-small performed poorly without fine-tuning

👉 Multilingual pretraining significantly improves performance for low-resource languages like Sinhala.

---

## 📌 Sample Translation

| Sinhala Sentence    | Reference                | mBART-50 Output          |
| ------------------- | ------------------------ | ------------------------ |
| මම පාසලට යමි        | I go to school           | I go to school           |
| අද කාලගුණය උණුසුම්ය | The weather is hot today | Today the weather is hot |

---

## ⚠️ Limitations

* Small dataset (500 sentences)
* No fine-tuning performed
* Only automatic evaluation metrics used

---

## 🔮 Future Work

* Fine-tune models for better accuracy
* Use larger Sinhala datasets
* Include human evaluation

---

## 👥 Author

* Himesh Abhimana

---

## 📜 License

This project is for academic purposes only.

---

## ⭐ Acknowledgements

* Hugging Face Transformers
* OPUS Dataset
* NLTK & sacreBLEU
