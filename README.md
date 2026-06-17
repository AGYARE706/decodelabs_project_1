# DecodeLabs Store Orders

Analysis of online store order data, from exploration through to a predictive model for order status.

## Project Files

| File | Description |
|------|-------------|
| `Online-Store-Orders.xlsx` | Dataset — 1,200 orders with 14 columns |
| `store_orders_analysis.ipynb` | Jupyter notebook with the full analysis workflow |

## Dataset Overview

Each row is a single order with fields such as:

- **Order details** — `OrderID`, `Date`, `Product`, `Quantity`, `UnitPrice`, `TotalPrice`
- **Customer & shipping** — `CustomerID`, `ShippingAddress`
- **Payment & status** — `PaymentMethod`, `OrderStatus`, `TrackingNumber`
- **Marketing** — `ItemsInCart`, `CouponCode`, `ReferralSource`

`OrderStatus` has five classes: Cancelled, Returned, Pending, Shipped, and Delivered.

## Requirements

- Python 3.11+
- Jupyter Notebook (or Cursor / VS Code with notebook support)

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
```

## How to Run

1. Clone or download this project.
2. Open `store_orders_analysis.ipynb` in Jupyter, Cursor, or VS Code.
3. Run all cells from top to bottom.

The first code cell installs any missing packages automatically.

## Notebook Structure

1. **Data collection & understanding** — load data, inspect shape, types, and missing values
2. **Data cleaning & preprocessing** — standardise text, handle nulls, build feature pipeline
3. **EDA** — univariate and bivariate analysis, correlation heatmap
4. **Data visualisation** — status distribution, monthly trends, product counts, price by status
5. **Predictive model** — classify `OrderStatus` using Logistic Regression and Random Forest
6. **Insights & next steps** — summary of findings and suggested improvements

## Notes

- `CouponCode` is the only column with missing values (~26%); these are filled with `"Unknown"` during preprocessing.
- High-cardinality identifiers (`OrderID`, `CustomerID`, etc.) are excluded from model features to avoid leakage.
