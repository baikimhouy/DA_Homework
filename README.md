# Online Clothing Shop Sales Analysis

 Which products, prices, and posting times actually drive sales for a small online clothing shop? This project analyzes a year of order data to find out.

## 🔗 Demo Link

- **GitHub Repository:** [clothing-shop-sales-analysis](https://github.com/baikimhouy/clothing-shop-sales-analysis)
- **Quick preview:** 1,000 orders · **$22,788** revenue · **$10,890** profit · best category **Dresses** · best day **Saturday**

## Table of Contents

- [Business Understanding](#-business-understanding)
- [Data Understanding](#-data-understanding)
- [Screenshots of Visualizations / Results](#screenshots-of-visualizations--results)
- [Technologies](#-technologies)
- [Setup](setup)
- [Approach](#approach)
- [Status](#status)
- [Credits](#credits)

## Business Understanding

**Context:** A small online clothing shop sells vintage and trend-style pieces through social media. The owner has no clear picture of which items sell best, when customers buy, or where the profit comes from.

**Business questions**

1. Which product categories generate the most revenue and profit?
2. What are the best-selling days and hours?
3. Which price range gets the most orders?
4. Which clothing style (Vintage, Streetwear, Minimal, Y2K) is the most profitable?

**Goal:** Turn raw order data into clear, actionable recommendations for stocking, pricing, and posting schedule.

**Success criteria:** A short summary the shop owner can use to decide next month's stock and promotions.

## Data Understanding

| Item | Details |
|---|---|
| **Source** | Sample order data (synthetic, created for learning/demo) |
| **Period** | 2 Jan 2026 – 31 Dec 2026 |
| **Rows** | 1,000 orders |
| **Format** | CSV |

| Column | Type | Description |
|---|---|---|
| `order_id` | string | Unique order number |
| `order_date` | datetime | Date and time of purchase |
| `product_name` | string | Name of the item |
| `category` | string | Tops, Bottoms, Dresses, Outerwear, Accessories |
| `style` | string | Vintage, Minimal, Streetwear, Y2K |
| `price` | float | Selling price per unit (USD) |
| `cost` | float | Cost per unit (USD) |
| `quantity` | int | Units sold (1–3) |
| `city` | string | Customer city |

**Data quality checks:** no missing values and no duplicate orders. Two columns were created: `revenue = price × quantity` and `profit = (price − cost) × quantity`.

## Screenshots of Visualizations / Results

### Revenue by Category (USD)

<img width="666" height="486" alt="Revenue by Category" src="https://github.com/user-attachments/assets/1661ffcf-2422-4acb-8233-7c7822a8a998" />

### Orders by Day of Week

<img width="660" height="486" alt="Orders by Day of Week" src="https://github.com/user-attachments/assets/26e51445-f5f7-41a5-a9e3-d53d57148853" />

### Profit by Style (USD)

<img width="661" height="481" alt="Profit by Style" src="https://github.com/user-attachments/assets/bbee5f6c-28fd-434f-aa64-46f40802e97c" />

### Key Findings

| Question | Finding |
|---|---|
| Top category | **Dresses**: $7,408 revenue (33% of total) and $3,541 profit |
| Profit margin | Similar across categories (about 47–48%), so volume matters more than margin |
| Best day | **Saturday** (197 orders), then Sunday (155) |
| Best hours | **8 PM–9 PM** (135 and 121 orders) |
| Best price range | **$10–$20** gets the most orders (436) |
| Highest profit per order | **$30+** items earn about $22.90 profit per order, but only 114 orders |
| Best style | **Vintage**: $4,068 profit, the highest of all styles |
| Best city | **Phnom Penh**: about 55% of orders |

### Recommendations

1. Stock more **dresses** and **vintage** pieces.
2. Post new items and run promotions on **Saturday evenings (7–9 PM)**.
3. Keep most products in the **$10–$20** range, and add a few premium **$30+** pieces for higher profit.
4. Test delivery offers outside Phnom Penh to grow the other cities.

## Technologies

- **Language:** Python 3.11
- **Libraries:** pandas, NumPy, Matplotlib, Seaborn
- **Environment:** Jupyter Notebook / VS Code
- **Version control:** Git & GitHub

## Setup

```bash
# 1. Clone the repository
git clone https://github.com/baikimhouy/clothing-shop-sales-analysis.git
cd clothing-shop-sales-analysis

# 2. Create a virtual environment
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install pandas numpy matplotlib seaborn

# 4. Open the notebook
jupyter notebook
```

## Approach

This project follows the **Data Analysis Lifecycle**:

1. **Business Understanding:** defined the questions and success criteria.
2. **Data Understanding:** checked columns, data types, missing values, and duplicates.
3. **Data Preparation:** removed duplicates, parsed dates, and created `revenue`, `profit`, `weekday`, `hour`, `month`, and `price_range`.
4. **Analysis:** compared revenue, profit, and order counts by category, time, price range, style, and city.
5. **Evaluation:** checked the results against the business questions.
6. **Deployment:** presented the charts and wrote recommendations.

## Status

**Completed** (version 1.0)

- [x] Data cleaning
- [x] Exploratory analysis
- [x] Visualizations
- [x] Recommendations
- [ ] Interactive dashboard
- [ ] Sales forecasting

## Credits

- **Author:** [baikimhouy](https://github.com/baikimhouy)
- **Data:** synthetic sample data created for this project
- **Resources:** Data Analysis Lifecycle course material, pandas, Matplotlib and Seaborn documentation
