# Predictive Maintenance for Industrial Machinery (with IBM AutoAI)

This project demonstrates a powerful, low-code solution for predicting and classifying failures in industrial machinery. By leveraging the automated capabilities of **IBM Watson Studio AutoAI**, a high-performance machine learning model was built and deployed without writing a single line of training code.

The goal is to enable proactive maintenance by providing early and specific failure warnings, thereby reducing operational costs and minimizing downtime.


*Screenshot of the final deployed model predicting "No Failure" with 100% confidence on a live data record.*


## Project Overview

This project addresses the critical challenge of unplanned machinery downtime. It uses a real-world dataset containing sensor readings from industrial equipment to predict and classify impending failures.

The model is trained to identify complex patterns in the data and predict one of the following outcomes:
-   Tool Wear Failure (TWF)
-   Heat Dissipation Failure (HDF)
-   Power Failure (PWF)
-   No Failure (Normal Operation)

This solution proves that state-of-the-art predictive maintenance models can be developed rapidly and efficiently using automated machine learning platforms.

---

## Technology Stack

This project was built entirely using the visual, low-code tools within the **IBM Cloud** platform.

-   **Primary Tool:** **IBM Watson Studio - AutoAI**
-   **Model Deployment:** **IBM Watson Machine Learning**
-   **Data Storage:** **IBM Cloud Object Storage**
-   **Underlying Frameworks (used automatically by AutoAI):** Scikit-learn, XGBoost
-   **Dataset:** [Predictive Maintenance Dataset]([Link to your Dataset if public, e.g., on Kaggle or in the repo])

---

## Methodology & Replication Steps

This project did not require manual coding for model development. Instead, it followed a streamlined process within the IBM Watson Studio GUI.

To replicate this project, you can follow these steps:

1.  **Setup on IBM Cloud:**
    -   Create an IBM Cloud account (Lite plan is sufficient).
    -   Provision instances of **Watson Studio**, **Watson Machine Learning**, and **Cloud Object Storage**.
    -   Create a new project within Watson Studio.

2.  **Data Preparation:**
    -   Download the predictive maintenance dataset.
    -   Upload the dataset (`.csv` file) as a data asset to your Watson Studio project.

3.  **AutoAI Experiment Setup:**
    -   Within your project, create a new **AutoAI experiment**.
    -   Select the uploaded dataset as the data source.
    -   Choose the target column to predict (e.g., `Failure Type`). AutoAI automatically identifies it as a multiclass classification problem.

4.  **Automated Model Generation:**
    -   Launch the experiment. AutoAI will then perform the following tasks automatically:
        -   Data Preprocessing (handling missing values, etc.).
        -   Automated Feature Engineering.
        -   Model Selection (testing algorithms like Random Forest, XGBoost, Decision Trees).
        -   Hyperparameter Optimization for each model.

5.  **Review and Deploy:**
    -   After the experiment runs, AutoAI presents a **leaderboard** ranking all the generated model pipelines.
    -   Review the performance metrics for each pipeline. The **Random Forest Classifier** was identified as a top performer for this problem.
    -   Select the best pipeline and deploy it as a web service with a single click using **Watson Machine Learning**.

---

## Model Performance and Results

The final deployed model, an optimized **Random Forest Classifier**, demonstrated excellent performance.

-   **Accuracy:** The model achieved an overall accuracy of **over 98%** on the hold-out test data automatically managed by AutoAI.
-   **Key Strengths:** It showed high precision and recall, meaning it is highly effective at catching real failures while generating very few false alarms.
-   **Deployment:** The model is live as a REST API endpoint, ready for integration into business applications or dashboards for real-time monitoring.

---

## Future Scope

While the current model is highly effective, there are several avenues for future enhancement:

-   **Remaining Useful Life (RUL) Prediction:** Use AutoAI's regression capabilities to predict the time remaining before a failure occurs.
-   **Deeper Integration:** Connect the deployed API endpoint to a dashboard or alerting system (e.g., using Node-RED) to create a full end-to-end solution.
-   **Model Monitoring:** Use the built-in monitoring features in Watson Machine Learning to track model drift and fairness over time.

---

