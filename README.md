# Network Intrusion Detection - Capstone Project

## Presented By
**Dibyadyuti Dutta**  
Vellore Institute of Technology - CSE

---

## Problem Statement

Develop a machine learning model to classify network traffic records into two categories: **normal** or **anomaly** based on connection features like protocol type, service, connection flags, byte counts, etc. The model will help detect abnormal network behavior indicating potential cyber threats.

---

## Proposed Solution

### The system includes:
- **Data Collection**: Using labeled network traffic dataset.
- **Data Preprocessing**: Encoding, cleaning, normalization.
- **ML Algorithms**: Supervised models for classification.
- **Deployment**: Trained model deployed on **IBM Cloud**.
- **Evaluation**: Metrics like accuracy, precision, recall, and F1-score.

---

## System Development Approach

### System Requirements:
- Labeled dataset with detailed traffic logs.
- Computing resources with GPU (optional but recommended).
- IBM Cloud for deployment.

### Libraries Used:
- `pandas`, `numpy`, `scikit-learn`
- IBM AutoAI (IBM Watson Studio)

---

## Algorithm & Deployment

- **Algorithm Selection**: IBM AutoAI selects optimal models (e.g., Random Forest, Gradient Boosting, Logistic Regression).
- **Input Features**: Protocol type, service, flag, bytes, error rates, etc.
- **Training Process**: AutoAI uses stratified sampling, cross-validation, and hyperparameter tuning.
- **Prediction**: Real-time or batch mode classification with integration into monitoring systems.

---

## Results

- Model trained and deployed using IBM Cloud AutoAI.
- Outputs available in both **tabular** and **JSON** formats.
- Testing with sample test data confirmed accuracy of model predictions.

---

## Conclusion

The system effectively classifies network traffic to enhance cyber threat detection using machine learning. IBM AutoAI simplifies model selection while ensuring performance and scalability.

---

## Future Scope

- **Real-Time Threat Detection** via streaming.
- Use of **Deep Learning (LSTM, CNN)**.
- **Zero-Day Attack Detection** using anomaly-based methods.
- Feature set expansion (DNS, IP Geolocation, etc.).
- **Ensemble Models** for robustness.
- Integration with **Incident Response Systems**.

---

## References

- [Network Intrusion Detection Dataset – Kaggle](https://www.kaggle.com/datasets/sampadab17/network-intrusion-detection)
- [IBM Cloud Documentation](https://cloud.ibm.com/docs)

---

## IBM Certifications

- Getting Started with Artificial Intelligence
- Journey to Cloud: Envisioning your Solution
- Lab: RAG with LangChain

---

Thank You!