# Part B: Business Case Analysis
## Scenario: Promotion Effectiveness at a Fashion Retail Chain

### B1. Problem Formulation
**(a) Machine Learning Problem Formulation**
* **Target Variable:** `items_sold` (a continuous numerical value).
* **Input Features:** `promotion_type`, `store_size`, `monthly_footfall`, `competition_density`, `customer_demographics`, `is_weekend`, `is_festival`, `month`.
* **Type of ML Problem:** This is a **Supervised Regression** problem because we are using historical, labeled data to predict a continuous numerical output (the exact number of items sold). 

**(b) Items Sold vs. Total Sales Revenue**
Using `items_sold` is much more reliable because it isolates the actual *effectiveness* of the promotion. If we use revenue, the data gets skewed by the price of the items. A store might sell only two expensive winter coats and generate high revenue, but that doesn't mean the promotion brought in a lot of foot traffic. The broader principle here is that **the target variable must directly align with the specific business objective** (maximizing volume/footfall, not just tracking cash).

**(c) Modelling Strategy for 50 Stores**
A single global model without store-context is a bad idea because a rural store will react very differently to a "Buy-One-Get-One" offer than an urban flagship store. Conversely, building 50 separate models is an operational nightmare to maintain. 
**Alternative Strategy:** I would build a **Single Global Model with Store-Level Features**. By including features like `store_location_type` (urban/rural), `store_size`, and `competition_density` as inputs, the single model can learn the specific interactions between store types and promotions.

---

### B2. Data and EDA Strategy
**(a) Joining Tables and Grain**
I would join the tables using SQL or Pandas:
1. Start with the `transactions` table.
2. Left join `store_attributes` on `store_id`.
3. Left join `promotion_details` on `date` and `store_id`.
4. Left join `calendar` on `date`.
* **The Grain:** The final grain of the dataset should be aggregated to the **Store-Month-Promotion** level (one row = the total performance of one specific store during one specific month running one specific promotion). 

**(b) EDA Strategy (4 Analyses)**
1. **Bar Chart (Avg Items Sold by Promotion Type):** To see which of the 5 promotions generally performs best baseline. 
2. **Scatter Plot (Footfall vs. Items Sold, colored by Promotion):** To see if certain promotions are more effective at converting high footfall into actual sales.
3. **Box Plot (Items Sold grouped by Location Type):** To check if urban, semi-urban, or rural stores have vastly different sales baselines, which would influence how we scale our features.
4. **Time Series Line Chart (Items sold over the year):** To look for massive seasonal spikes (like holiday months) which would tell me I definitely need to include "Month" as a feature.

**(c) Handling the 80% No-Promotion Imbalance**
If 80% of transactions have no promotion, the model might just learn the "baseline" store behavior and struggle to accurately capture the subtle impacts of the actual promotions. 
**Steps to address:** I would treat "No Promotion" as its own baseline category in the `promotion_type` feature. If the imbalance severely hurts the model's ability to differentiate the actual promos, I would try down-sampling the "No Promotion" days during training so the model can focus more heavily on learning the patterns of the days where promos were actually active.

---

### B3. Model Evaluation and Deployment
**(a) Train-Test Split and Metrics**
* **The Split:** I would use a **Time-Based Split** (e.g., train on Year 1 and Year 2, test on Year 3). A random split is highly inappropriate here because it would cause "data leakage"—the model would accidentally learn future seasonal trends and use them to predict the past, which is impossible in the real world.
* **Evaluation Metrics:** I would use **RMSE** (Root Mean Squared Error) because it heavily penalizes large errors (we really don't want to over-predict inventory needs and cause overstock), and **MAE** (Mean Absolute Error) because it gives a highly readable business metric (e.g., "our model is off by an average of 50 items per store").

**(b) Explaining Different Recommendations**
To explain to the marketing team why Store 12 gets different recommendations in December vs. March, I would look at the model's **Feature Importance** and interactions (using something like SHAP values). I would explain that the model learned that December (holiday season) interacts strongly with "Loyalty Points" because shoppers are buying gifts and want to rack up points for themselves. In March, footfall might naturally be lower, so the model knows a "Flat Discount" is required to aggressively drive volume.

**(c) End-to-End Deployment Process**
1. **Save:** Export the trained model and the pre-processing pipeline (scalers, encoders) using a library like `joblib` or `pickle`.
2. **Batch Scoring:** Set up a monthly automated script (using a cron job or Apache Airflow) that pulls the upcoming month's forecasted footfall and calendar data, runs it through the saved pipeline, predicts the `items_sold` for all 5 options per store, and outputs the "winning" promotion to a business dashboard.
3. **Monitoring:** I would monitor for **Data Drift** (e.g., did a competitor open nearby, permanently changing footfall?) and **Concept Drift** (e.g., are customers getting bored of BOGO offers?). If the model's MAE drops below an acceptable business threshold over two consecutive months, an alert would trigger to retrain the model on the freshest data.