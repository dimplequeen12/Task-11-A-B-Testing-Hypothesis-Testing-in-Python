# Task-11-A-B-Testing-Hypothesis-Testing-in-Python

## 📌 Objective
The goal of this task is to perform A/B testing to compare the performance of two marketing campaign channels using statistical hypothesis testing. The analysis helps in making data-driven business decisions.

---

## 🛠 Tools & Technologies Used
- Google Colab  
- Python  
- Libraries:
  - pandas
  - numpy
  - scipy
  - matplotlib

---

## 📊 Dataset Description
The dataset contains marketing campaign information with the following columns:
- campaign_id
- channel
- objective
- start_date
- end_date
- target_segment
- expected_uplift

The `expected_uplift` column is used as the key performance metric for comparison.

---

## 🧪 A/B Testing Approach

### Group Selection
- **Control Group**: Email campaigns  
- **Test Group**: Social campaigns  

The `channel` column was cleaned to remove extra spaces before grouping.

---

## 📐 Hypothesis Definition
- **Null Hypothesis (H0)**:  
  There is no significant difference in expected uplift between Email and Social campaigns.

- **Alternative Hypothesis (H1)**:  
  There is a significant difference in expected uplift between Email and Social campaigns.

- **Significance Level (α)**: 0.05

---

## 📈 Statistical Test Used
An **independent two-sample t-test** was applied because:
- The metric (`expected_uplift`) is numerical
- Two independent groups are compared
- Mean values are analyzed

---

## 📊 Visualization
A **box plot** was used to visualize the distribution of expected uplift across control and test groups.  
The plot shows a large overlap between groups, supporting the statistical test result.

---

## 🧾 Results
- The p-value obtained from the t-test was greater than 0.05
- Therefore, **the null hypothesis could not be rejected**
- There is **no statistically significant difference** between Email and Social campaign performance

---

## 💼 Business Recommendation
Based on the analysis, there is no strong statistical evidence to prefer one channel over the other. It is recommended to continue the current campaign strategy or collect more data before making decisions.

---

## 📁 Files in This Repository
- `task11_abtest.ipynb` – Jupyter notebook with full analysis
- `ab_test_summary.csv` – Summary of mean expected uplift by group
- `final_recommendation.txt` – Business recommendation based on results
- `README.md` – Project documentation

---

## ✅ Final Outcome
This task demonstrates the ability to apply A/B testing and hypothesis testing techniques to support data-driven marketing decisions.
