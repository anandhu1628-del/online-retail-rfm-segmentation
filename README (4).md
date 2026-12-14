# 🛍️ Online Retail Customer Segmentation (RFM Analysis)

This project segments the customers of a UK-based online retailer using **RFM analysis** (Recency, Frequency, Monetary). It identifies valuable, loyal and at-risk customers so the business can target its marketing, improve customer retention and increase customer lifetime value. All charts were built with **Plotly**.

---

## 📌 Objective

- Understand customers' purchasing behaviour from their transaction history.
- Score every customer on **Recency** (how recently they bought), **Frequency** (how often) and **Monetary value** (how much they spent).
- Group customers into segments, such as VIP/Loyal, Potential Loyal, At Risk and Lost, for targeted marketing.

---

## 📂 Dataset

- **Source:** the Online Retail dataset (UCI Machine Learning Repository)
- **File:** `online_retail.csv.zip`
- **Size:** 541,909 transactions, December 2010 to December 2011
- **Customers analysed:** 4,372 (after removing rows with no CustomerID)

| Column | Description |
|---|---|
| `InvoiceNo` | Invoice number |
| `StockCode`, `Description` | Product code and name |
| `Quantity`, `UnitPrice` | Units bought and price per unit |
| `InvoiceDate` | Date and time of the transaction |
| `CustomerID` | Unique customer ID |
| `Country` | Customer's country |

---

## 🛠️ Tech Stack

- **Language:** Python
- **Libraries:** pandas, NumPy, Plotly
- **Environment:** Google Colab / Jupyter Notebook

---

## 🔄 Methodology

1. **Data cleaning:** removed rows with a missing `CustomerID`, converted `InvoiceDate` to datetime, and calculated `TotalAmount = Quantity × UnitPrice`.
2. **RFM calculation**, using the day after the last invoice (10 Dec 2011) as the reference date:
   - **Recency:** days since the customer's last purchase
   - **Frequency:** number of transactions
   - **Monetary:** total amount spent
3. **RFM scoring:** each metric scored 1 to 4 by quartile (more recent purchases score higher), then added up to a total **RFM score from 3 to 12**.
4. **Segmentation:**

| RFM score | Value group | Customer segment |
|---|---|---|
| 9–12 | High-Value | VIP/Loyal |
| 6–8 | Mid-Value | Potential Loyal |
| 5 | Mid-Value | At risk customers |
| 4 | Low-Value | Cant lose |
| 3 | Low-Value | Lost |

5. **Visualisation:** interactive Plotly bar charts, a treemap, box plots and a correlation heatmap.

---

## 📊 Results

### Customer segments

| Segment | Customers | Share |
|---|---|---|
| VIP/Loyal | 1,690 | 38.7% |
| Potential Loyal | 1,382 | 31.6% |
| At risk customers | 517 | 11.8% |
| Lost | 392 | 9.0% |
| Cant lose | 391 | 8.9% |
| **Total** | **4,372** | |

![Customer segments treemap](images/segment_treemap.png)

### Average RFM scores by segment

VIP/Loyal customers score highest on all three metrics (about 3.4 to 3.6 out of 4). Lost customers score the minimum of 1 on every metric.

![Average RFM scores by segment](images/segment_rfm_scores.png)

### VIP/Loyal customer profile
- A typical (median) VIP customer last purchased **16 days** before the reference date, made **124 transactions** and spent **£1,981**.
- Together, VIP customers spent about **£6.98 million**.
- Within the VIP group, frequency and monetary scores are moderately correlated (0.33), while recency is almost independent of both.

![VIP RFM distribution](images/vip_rfm_boxplot.png)

---

## 💡 Business Recommendations

- **VIP/Loyal (38.7%):** reward them with loyalty programmes, early access and exclusive offers. They drive most of the revenue.
- **Potential Loyal (31.6%):** the largest growth opportunity. Use personalised recommendations and membership offers to move them up to VIP.
- **At risk (11.8%):** send win-back campaigns and reminders before they lapse.
- **Cant lose and Lost (17.9%):** run low-cost re-engagement campaigns and find out why they stopped buying.

---

## 📁 Repository Structure

```
├── Online_Retail_RFM_Segmentation.ipynb   # Full analysis
├── online_retail.csv.zip                  # Dataset
├── images/                                # Charts used in this README
└── README.md
```

---

## ▶️ How to Run

```bash
git clone https://github.com/anandhu1628-del/online-retail-rfm-segmentation.git
cd online-retail-rfm-segmentation
pip install pandas numpy plotly jupyter
jupyter notebook Online_Retail_RFM_Segmentation.ipynb
```

Interactive Plotly charts don't display on GitHub, so the notebook shows static images of them. Run the notebook to get the interactive versions.

---

## 🚀 Future Improvements

- Remove cancelled orders (invoices starting with "C") and negative quantities before scoring
- Count Frequency as unique invoices rather than product lines
- Use K-Means clustering on the RFM values and compare the clusters with the rule-based segments
- Calculate customer lifetime value (CLV) for each segment
- Build an interactive dashboard with Streamlit or Power BI

---

## 🙋 Author

**Anandhu**
- GitHub: [anandhu1628-del](https://github.com/anandhu1628-del)
