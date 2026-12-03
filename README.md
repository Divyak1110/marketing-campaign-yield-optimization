# Online Advertising Spend & Yield Optimization

## Problem Statement
An online advertising firm provided historical marketing spend data with the goal of **optimizing ad cost spend while increasing overall yield** across campaigns, placements, and banner formats. This project analyzes campaign efficiency, uncovers cost-to-revenue imbalances, and identifies which ad strategies should be prioritized in future campaigns.


##  Strategic Recommendations for Future Campaigns
1. **Prioritize Placement `ghi` for Maximum Return:** Placement `ghi` achieved the highest profit across campaigns—generating **$134,373.87** in revenue against **$52,153.63** in cost within Campaign 1 alone, and **$15,516.36** vs. **$8,229.65** in Campaign 2. Future budget allocation should prioritize `ghi`.
2. **Audit Expenses on Placement `mno`:** Although placement `mno` generated **$77,968.46** in revenue in Campaign 1, its advertising spend reached **$83,970.05**—resulting in a net loss. A cost and bidding audit is recommended before scaling spend on `mno`.
3. **Improve Banner Design & Visibility to Lift Top-of-Funnel CTR:** While the click-to-display rate (CTR) averaged only **1.04%**, the post-click conversion rate reached **26.15%**. Users who click show strong purchase intent, meaning improving banner structure, creative appeal, and placement visibility is the highest-leverage way to increase overall yield.


##  Campaign & Placement Performance Findings
* **Campaign Comparison:** **Campaign 1** led across all performance metrics—driving the highest user engagement, clicks, ad spend, conversions, and total revenue. **Campaign 3** ranked second with moderate volume, while **Campaign 2** saw the lowest overall spend and response.
* **Conversion Funnel Metrics:** Across 15,403 cleaned ad records, displays averaged **15,517** per entry with **161.8** clicks (**1.04% CTR**) and **42.3** post-click conversions (**26.15% conversion rate**).


##  Dataset & Preprocessing Summary
* **Source:** Kaggle (`naniruddhan/online-advertising-digital-marketing-data`)
* **Data Cleaning:** Removed 2 empty columns (`Unnamed: 12`, `Unnamed: 13`) and 5 duplicate rows from the raw 15,408 × 14 dataset, resulting in **15,403 clean records**. Imputed 413 missing `placement` entries using the mode (`mno`).
* **Feature Encoding:** Applied ordinal mapping to `user_engagement` (`Low`: 1, `Medium`: 2, `High`: 3) and `month` (`April`: 1, `May`: 2, `June`: 3), and used `OneHotEncoder` on nominal categorical features (`campaign_number`, `banner`, `placement`) after the train-test split to avoid data leakage.



##  Yield Driver Analysis (Random Forest Regressor)
To validate which campaign metrics most strongly explain revenue outcomes, a **Random Forest Regressor** (`n_estimators=100`, `random_state=42`) was trained on an 80/20 split:
* **Performance:** Train $R^2 = 0.9979$ | Test $R^2 = 0.9822$ | MAE $= \$1.33$ | RMSE $= \$13.28$
* **Primary Yield Drivers:** `post_click_conversions` (**30.5%**), `post_click_sales_amount` (**29.6%**), `cost` (**23.5%**), and `clicks` (**14.4%**) accounted for 98% of model importance—confirming that downstream conversion efficiency matters far more than raw impression volume (`displays` at **1.1%**).



##  Tech Stack & How to Run
* **Tools:** Python 3, NumPy, Pandas, Matplotlib, Seaborn, Scikit-Learn, `kagglehub`
* **Setup:**
  bash
  git clone https://github.com<DivyaK1110>/<marketing-campaign-yield-optimization
>.git
  cd <Divyak1110>
  pip install numpy pandas matplotlib seaborn scikit-learn kagglehub
  ```
