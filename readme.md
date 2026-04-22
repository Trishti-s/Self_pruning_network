# 🧠 Self-Pruning Neural Network Assignment
The assignment focuses on building a neural network that can **automatically prune its own weights during training**.

---
### 1. Prunable Neural Network Layer

* Implemented a custom layer (`PrunableLinear`)
* Each weight is associated with a **learnable gate parameter**
* Gates decide whether a weight is important or can be removed

---

### 2. Sparsity-Based Loss Function

* Designed a custom loss:

Total Loss = CrossEntropyLoss + λ × SparsityLoss


* Encourages the network to **reduce unnecessary connections**

---

### 3. Training & Evaluation

* Model trained on **CIFAR-10 dataset**
* Conducted experiments with different values of λ to study:

  * Accuracy
  * Sparsity (percentage of pruned weights)

---

## 📊 Results

| λ Value | Observation                    |
| ------- | ------------------------------ |
| 0.0001  | High accuracy, low pruning     |
| 0.001   | Balanced performance           |
| 0.01    | High pruning, reduced accuracy |

---

## 📈 Output

* **Test Accuracy** – Model performance
* **Sparsity (%)** – Percentage of pruned weights
* **Gate Distribution Plot** – Shows pruned vs active weights

---


## ⚙️ How to Run

1. Install dependencies:

```
pip install torch torchvision matplotlib numpy
```

2. Run the script:

```
python self_pruning_network.py
```

