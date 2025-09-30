# aimltask-5

# 🌳 Task 5: Decision Trees & Random Forests  

## 📌 Objective  
The goal of this task was to learn and implement **tree-based models** for classification & regression, focusing on:  
- Decision Trees  
- Ensemble Learning (Random Forests)  
- Feature Importance  
- Model evaluation with cross-validation  

Dataset used: **Heart Disease Dataset (heart.csv)**  

---

## ⚙️ Tools & Libraries  
- Python  
- Scikit-learn  
- Matplotlib & Seaborn  
- Graphviz (for tree visualization)  
- Google Colab  

---

## 🧑‍💻 Steps Implemented  

### 1. Data Preparation  
- Uploaded `heart.csv` dataset into Colab.  
- Split into training (80%) and testing (20%).  

### 2. Decision Tree Classifier  
- Trained a basic **Decision Tree** classifier.  
- Visualized the tree using `plot_tree`.  
- Evaluated accuracy on test data.  

### 3. Controlling Overfitting  
- Limited tree depth (`max_depth=4`).  
- Observed accuracy improvement compared to the fully grown tree.  

### 4. Random Forest Classifier  
- Trained a **Random Forest** with 100 trees.  
- Compared accuracy with Decision Tree.  

### 5. Feature Importance  
- Plotted the top features contributing to predictions using Random Forest.  

### 6. Cross-Validation  
- Evaluated model stability using **5-fold cross-validation**.  

---

## 📊 Results  

| Model                       | Accuracy |
|------------------------------|----------|
| Decision Tree (no limit)     | ~73%     |
| Decision Tree (max_depth=4)  | ~78%     |
| Random Forest                | ~85%     |
| Random Forest (CV mean)      | ~83%     |

*(These values are approximate and may vary slightly depending on random state and dataset splits.)*  

---

## 📂 Repository Structure  
