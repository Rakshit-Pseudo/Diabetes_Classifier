 🩺 Diabetes Risk Prediction Using Naive Bayes
## 📊 Dataset

- **Total Rows**: 1000
- **Columns**:
  - `Age Group`: Young / Middle-aged / Old
  - `BMI Category`: Normal / Overweight / Obese
  - `Physical Activity`: Low / Medium / High
  - `Family History`: Yes / No
  - `Diet Type`: Balanced / High Sugar / High Fat
  - `Blood Pressure Level`: Low / Normal / High
  - `Stress`: Yes / No
  - `Diabetes Risk` *(Target)*: Yes / No

The target column `Diabetes Risk` is calculated using medically logical rules that account for risk factors like age, obesity, inactivity, high blood pressure, and more.

---

## 🧠 Model Used

- **Algorithm**: Naive Bayes (Categorical Naive Bayes)
- **Model Type**: Supervised Classification
- **Preprocessing**:
  - Label encoding for all categorical features
  - Train/test split (80/20 ratio)
 
  - ## 📈 Output

The script prints:
- Model **accuracy**
- Detailed **classification report**
- **Confusion matrix** for predictions
