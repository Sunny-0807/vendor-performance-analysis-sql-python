# 📊 Vendor Performance Analysis – Retail Inventory & Sales

_A comprehensive analysis of vendor efficiency, profitability patterns, and inventory management to optimize purchasing strategies through SQL and Python-based data analytics._

---

## 📑 Contents
- <a href="#overview">Project Overview</a>
- <a href="#business-problem">Problem Statement</a>
- <a href="#dataset">Data Sources</a>
- <a href="#tools--technologies">Tools & Technologies</a>
- <a href="#project-structure">Repository Organization</a>
- <a href="#data-cleaning--preparation">Data Cleaning & Preparation</a>
- <a href="#eda">Analysis & Insights</a>
- <a href="#research-questions--key-findings">Research Questions & Key Findings</a>
- <a href="#how-to-run-this-project">How to Run This Project</a>
- <a href="#final-recommendations">Final Recommendations</a>


---
<h2><a class="anchor" id="overview"></a>Project Overview</h2>

This analytical project examines vendor performance metrics and inventory patterns within a retail environment to support data-driven decisions in procurement, pricing strategies, and stock management. The solution implements a comprehensive ETL pipeline using SQL alongside Python-based statistical analysis and visualization..

---
<h2><a class="anchor" id="business-problem"></a>Problem Statement</h2>

Effective inventory and sales management are critical in the retail sector. This project aims to:
- Identify underperforming brands needing pricing or promotional adjustments
- Quantifying individual vendor impact on revenue and profit generation
- Assessing financial benefits of volume-based purchasing
- Investigate inventory turnover inefficiencies
- Statistical validation of profitability differences across vendor segments

---
<h2><a class="anchor" id="dataset"></a>Data Sources</h2>

- Source files: Multiple CSV datasets in `/data/` directory containing sales transactions, vendor information, and inventory records
- Summary table created from ingested data and used for analysis

---

<h2><a class="anchor" id="tools--technologies"></a>Tools & Technologies</h2>

- SQL (Common Table Expressions, Joins, Filtering)
- Python (Pandas, Matplotlib, Seaborn, SciPy)
- GitHub

---
<h2><a class="anchor" id="project-structure"></a>Project Structure</h2>

```
vendor-performance-analysis/
│
├── README.md
├── .gitignore
├── requirements.txt
│
├── notebooks/                  # Analysis notebooks
│   ├── exploratory_data_analysis.ipynb
│   ├── vendor_performance_analysis.ipynb
│
├── scripts/                    # Data pipeline scripts
│   ├── ingestion_db.py
│   └── get_vendor_summary.py
```

---
<h2><a class="anchor" id="data-cleaning--preparation"></a>Data Cleaning & Preparation</h2>

- Filtering Criteria Applied:
  - Excluded transactions showing Gross Profit ≤ 0
  - Removed records with Profit Margin ≤ 0
  - Filtered out zero-quantity sales entries
- Created summary tables with vendor-level metrics
- Converted data types, handled outliers, merged lookup tables

---
<h2><a class="anchor" id="eda"></a>Analysis & Insights</h2>

**Data Quality Observations:**
- Loss-generating transactions identified (Gross Profit minimum: -$52,002.78)
- Extreme profit margin variations detected (ranging to negative infinity)
- Substantial unsold stock levels requiring attention

**Notable Patterns:**
- Freight cost variability (maximum observed: $257K)
- Significant price point variations in purchasing data

**Statistical Relationships:**
- Purchase Price vs. Profit: Minimal correlation observed
- Purchase Quantity vs. Sales Quantity: Very strong positive correlation (r=0.999)
- Profit Margin vs. Sales Price: Weak negative correlation (r=-0.179)

---
<h2><a class="anchor" id="research-questions--key-findings"></a>Research Questions & Key Findings</h2>

1. **Brands for Promotions**: 198 distinct brands demonstrate low sales volume combined with strong profit margins, presenting promotional expansion opportunities
2. **Top Vendors**: Top 10 vendors account for 65.69% of total purchasing volume, indicating potential supply chain concentration risk
3. **Bulk Purchasing Impact**: Bulk ordering strategies yield 72% per-unit cost reduction compared to smaller orders
4. **Inventory Turnover**: $2.71M in unsold inventory identified, representing significant capital tied in non-moving stock
5. **Vendor Profitability Segmentation**:
   - High-Performing vendors segment: Mean Margin = 31.17%
   - Low-Performing vendors segment: Mean Margin = 41.55%
6. **Statistical Validation**: Hypothesis testing confirms statistically significant profitability differences between vendor categories, suggesting fundamentally different operational strategies

---
<h2><a class="anchor" id="how-to-run-this-project"></a>How to Run This Project</h2>

1. Clone the repository:
```bash
git clone https://github.com/Sunny-0807/vendor-performance-analysis-sql-python.git
```

2. Execute database ingestion script:
```bash
python scripts/ingestion_db.py
```

3. Create vendor summary table:
```bash
python scripts/get_vendor_summary.py
```

4. Open and run notebooks:
   - `notebooks/exploratory_data_analysis.ipynb`
   - `notebooks/vendor_performance_analysis.ipynb`

---
<h2><a class="anchor" id="final-recommendations"></a>Final Recommendations</h2>

- Diversify vendor base to reduce risk
- Optimize bulk order strategies
-  Implement strategic repricing for brands showing high margins but underperforming sales
- Develop clearance strategies for slow-moving inventory to release tied capital
- Increase promotional support for vendors showing growth potential but currently underperforming

---
