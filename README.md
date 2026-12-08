# Olist retention analysis: 3-day delay threshold and first-order drivers
> **Executive summary:** An operational and customer retention analysis of 99,441 orders on Brazil's Olist marketplace using Python. Rather than attributing the ~97% one-time buyer rate to a single cause, this project shows how first-order delivery delays exceeding a 3-day tolerance threshold and interstate logistics bottlenecks compound churn risks alongside a low-frequency product mix and post-purchase engagement gaps and outlines targeted, quantified recommendations to tighten delivery SLA control and encourage repeat purchases.

**Author:** Tran Ngoc Anh Minh (Orla) | **Tools:** Python (Pandas, NumPy, Matplotlib, Seaborn)  
🔗 **[View Executive Slide Deck (PDF)](./reports/Olist_Executive_Deck.pdf)** | 💻 **[View analysis notebook (Google Colab)](./notebooks/olist_eda_retention.ipynb)**


# 1. Business context and business questions
Olist is a leading Brazilian e-commerce platform infrastructure provider connecting SMBs with major marketplaces. While Olist saw first-order volume rise over 6% in early 2018 alongside steady revenue growth, peak demand from November 2017 to March 2018 strained fulfillment capacity. Late deliveries tripled from 4.08% to 12.59%, average review scores dropped by 0.3 points (from 4.2 to 3.9), and repeat purchase behavior remained weak at 6.23% overall repeat rate (from 4.84% down to 1.47% across cohorts), showing that first-order experiences were not enough to drive lasting retention.

**Research questions:**
* How have order volumes and fulfillment performance fluctuated over time, and where do bottlenecks emerge across shipping routes, regions, and carriers?
* How do late deliveries impact review scores, and at what threshold does customer tolerance break down?
* How are delivery experience, product category, and spending on the first order linked to repeat purchase behavior, and what does this reveal about the boundary between operational fixes and customer retention drivers?

# 2. Dataset and methodology
### Data source
Sourced from the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) on Kaggle. 
- **Analytical scope:** Filtered from **99,441** raw orders (**96,096** customers) down to **98,339 orders** (**95,108 unique customers**) between **Jan 2017 and Aug 2018** after removing incomplete 2016 trial records and missing delivery timestamps.
- The pipeline integrates six core relational tables (orders, order_items, order_reviews, customers, sellers, and products) across four analytical dimensions:
> - **Order performance:** Order value (Total_sales, AOV), shipping fees, and order status.
> - **Logistics:** Estimated and actual delivery timelines, and inter-state distances.
> - **Product:** Category mix and purchase lifecycle frequency.
> - **Customer feedback and retention:** Review scores (1-5 points) and repeat-purchase behavior.

### Feature engineering
- **Timestamp group (stage)**: stage_1 (01/2017 – 10/2017), stage_2 (11/2017 – 03/2018), stage_3 (04/2018 – 08/2018)
- **Route classification (route_type):** Categorized shipments into **same** (seller_state == customer_state) and **different** (seller_state != customer_state).
- **Regional grouping (region):** Mapped Brazilian states into five macro-regions (SE, S, NE, CW, N) to uncover geographic bottlenecks. 
- **Delay fault attribution (`delivery_fault`):** Isolated responsibility across **Carrier fault**, **Seller fault** (missed handoff deadline), **both**, or **no fault** by comparing actual carrier handoff and customer delivery timestamps against SLA limits.
- **Product frequency group:** Grouped product categories into **low-frequency (durable)** and **high-frequency (consumable)** tiers to test whether product type drives repeat buying.
  
### Tech stack
- **Data processing and analysis:** Python (pandas, numpy)
- **Data visualization:** matplotlib, seaborn
- **Querying and exploration:** Google Colab

# 3. Key insights
### 1) Growth in sales and peak-season strain
<img width="2990" height="990" alt="growth sales" src="https://github.com/user-attachments/assets/58a17126-daa5-4efa-8d76-5a93467e3084" />

> * Monthly orders scaled from under 1,000 to a peak of 7,309 in Nov 2017 before stabilizing at 6,100–7,000 orders/month, pushing sales to ~1.3M–1.6M BRL, while AOV held steady around 150–200 BRL, confirming that top-line expansion was driven by order volume rather than larger basket sizes.

<img width="1990" height="690" alt="review_score_and_late_rate" src="https://github.com/user-attachments/assets/6bfaabea-fe0d-4c27-8a5f-54198bfaf53c" />

> * When monthly volume surged past 7,000 orders (Nov 2017 – Mar 2018), late deliveries spiked from under 10% to nearly 24% and average review scores dropped to 3.70, before rebounding to 4.23 by July 2018 as delivery pressure eased.

<img width="1990" height="690" alt="customer_profile" src="https://github.com/user-attachments/assets/67d5beed-6b02-4969-8b47-47aab7884271" />

> * Buyers overwhelmingly purchase only once with cumulative spend under 2,000 BRL, despite a large recent cohort within the 0–300 day window (14,000+ in peak bins) lacking effective re-engagement.

**So what:** Because peak fulfillment strain erodes review scores while repeat rates stay low even after delivery stabilizes, the next sections examine where delays originate in **Logistics** and how first-order experience relates to repeat purchasing.

### 2) Cross-state, carrier & regional bottlenecks
<img width="1485" height="690" alt="delivery_fault" src="https://github.com/user-attachments/assets/15416db2-8191-41f9-a91c-665f6aa4a00a" />

> - Carrier faults alone account for **77.7%** of late orders (5,073 orders; rising to **90.3%** when combined with seller delays at 12.6%), dragging average review scores down to ~2.3–2.5 points and under 2.0 when both faults occur.

<img width="1917" height="690" alt="region_bottleneck" src="https://github.com/user-attachments/assets/26a09de0-f37f-4ad3-960e-116a3716acf3" />

> - While the Southeast dominates volume (95.76% intra-state, 53.38% cross-state), cross-state routes nearly double the delay rate (8.07% and 4.51%) and pull review scores below 4.0—peaking in the Northeast at a 12.84% cross-state late rate and 3.96 review score.

**So what:** Logistics fixes must split between stabilizing high-volume SE flows (cutting the largest pool of absolute late orders) and tightening carrier SLAs on NE routes—prompting the next check on whether delays stem from slow physical transit or overly tight delivery estimates.

### 3) The 3-day delay tolerance cliff
<img width="2190" height="590" alt="threshold" src="https://github.com/user-attachments/assets/fc10f3d9-c036-47e7-9346-377d8c9f42cd" />

> - While review scores remain stable around ~4.0 across normal freight-to-value ratios (0–100%, slipping slightly below 3.90 only above 100%) and degrade gradually on long transits (dropping below 4.0 past 20 days and hitting 2.6–2.7 at 30 days), broken delivery promises trigger an immediate cliff—scores hold above 3.0 for 1–2 day delays, crash below 3.0 once delays exceed **3 days**, and fall under 2.0 past 5 days.

**So what:** Satisfaction depends far more on keeping delivery promises than on subsidizing shipping fees or raw transit speed—setting realistic delivery buffers and preventing delays beyond the 3-day threshold protect review scores far more effectively than freight discounts.

### 4) First-order experience and retention drivers
<img width="1347" height="490" alt="matrix_late_rate_and_repurchased_rate" src="https://github.com/user-attachments/assets/4d6bfbdf-f9ea-4665-8b88-87f27630930d" />

> - When first orders arrive on time, repurchase rates stay clustered within **2.81%–3.51%** across review tiers and routes (3.05%–3.25% even among 4–5 point reviewers), whereas delayed first orders concentrate heavily in 1–2 point reviews and pull repurchase rates down to **2.17%–2.55%**.

<p align="center"> <img width="790" height="590" alt="product_frequnecy_group" src="https://github.com/user-attachments/assets/84fe5278-db55-4400-9c37-73c04533e501" /> </p>

> - Both one-time and repeat buyers cluster overwhelmingly in low-frequency categories ~80–85% versus ~15–17% in high–frequency categories, while repurchase rates remain tightly compressed at **2.79%–3.32%** across all first-order payment tiers.

<img width="1189" height="390" alt="value_order_group" src="https://github.com/user-attachments/assets/03fed65b-8a40-477b-b0f4-fd545311f440" />

> - One-time and repeat buyers share a nearly identical payment-tier mix—concentrated in medium (**32.57%** and **33.98%**) and low (**24.94%** and **26.69%**) segments, followed by high (**22.59%** and **20.19%**) and premium (**19.90%** and **19.15%**). While premium buyers (~20% of users) generate over half of initial order value (**53.40%** for one-time and **50.58%** for repeat), parity across both cohorts confirms that high initial spend alone does not drive repeat purchasing.


### 📌 Final Synthesis
> - **What the data proves:** Unbuffered demand surges trigger carrier and cross-state delays (most severe in the Northeast) that sharply erode review scores past the **3-day delay threshold** and reduce repeat conversion among delayed first-time buyers.
> - **Where the retention boundary sits:** Baseline repurchase rates remain low (~3%) even across on-time cohorts, high-frequency categories, and higher spend tiers, confirming that logistics reliability prevents avoidable churn, while broader repeat growth relies on post-purchase CRM mechanisms outside raw order-and-delivery logs.

Prioritize realistic delivery buffers, carrier/cross-state SLA controls, and early delay alerts to protect satisfaction and prevent delay-driven loss, while treating post-purchase retention triggers as a separate CRM workstream.

---

# 4. Recommendations
| Focus Area | Concrete Actions | Target Impact & KPIs |
| :--- | :--- | :--- |
| **Distance-based ETA calibration and SLA control** | Adjust ETA algorithms to dynamically add delivery buffers based on real seller-to-buyer distance on cross-state routes (where late rates hit **10.26%**), enforce tighter SLA tracking on third-party carriers (**77.7%** of late orders), and trigger early delay alerts. | Cut **3+ day** late orders on high-risk routes by **15–20%**, keep cross-state review scores above **4.0**, and protect baseline retention (~**3%**).<br><br>**KPIs:** >3-day delay rate, ETA-to-actual delivery gap|
| **Tiered post-purchase lifecycle nudges** | Tighten seller/product quality vetting with verified badges and buyer-protection policies, automate post-delivery reminders (maintenance, usage tips, cross-sell add-ons) timed to product lifecycles, targeting **low/medium** tiers with selective vouchers and **high/premium** tiers with after-sales care | Lift repeat conversion by **+1 percentage point** (~**900** incremental repeat buyers across >90,000 one-time users).<br><br>**KPIs:** Net incremental repeat orders (after promo costs), cohort repeat rate. |
| **Northeast linehaul and consolidation hub optimization** | Reallocate long-haul cross-state volume to top-performing carriers in the Northeast and remote corridors, paired with local consolidation hubs and peak-season allocation caps. | Narrow the cross-state and intra-state transit gap (**14.55** and **7.37 days**), reduce support tickets, and prevent acquisition waste during peak congestion.<br><br>**KPIs:** Regional average transit time, peak-season late delivery rate. |

# 5. Limitations
- **Predictive retention modeling:** Extend descriptive segmentation with classification/regression models to quantify independent predictors of repeat purchase after the first order.
- **Seller-level granularity:** Drill down into individual seller handoff speeds and defect rates (beyond aggregate seller faults of **12.59%** and joint faults of **9.72%**) to build seller-tier SLA alerts.
- **Review NLP and sentiment analysis:** Apply text analysis on review comments to separate logistics delays from product quality, packaging, or description mismatches.

# Contact
**Tran Ngoc Anh Minh (Orla)** - minh.1503003@gmail.com

📂 **Repository:** `https://github.com/<orla-1503>/olist_customer_retention_analysis`


