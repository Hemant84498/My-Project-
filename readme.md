# 🍽️ Food Order Analysis and Insights

[![Python](https://img.shields.io/badge/python-3.x-blue)](https://www.python.org/) 
[![Pandas](https://img.shields.io/badge/pandas-1.x-green)](https://pandas.pydata.org/) 
[![NumPy](https://img.shields.io/badge/numpy-1.x-orange)](https://numpy.org/) 
[![Matplotlib](https://img.shields.io/badge/matplotlib-3.x-red)](https://matplotlib.org/) 
[![Seaborn](https://img.shields.io/badge/seaborn-0.12.x-purple)](https://seaborn.pydata.org/)

---

## Project Overview
This project analyzes food order data to generate actionable insights into customer behavior, revenue trends, and restaurant performance. The analysis covers:

- Membership-based revenue patterns  
- Cuisine popularity and restaurant performance  
- City-wise and quarterly revenue trends  
- Average order values and top-performing restaurants  

---

## Datasets

| File | Description | Key Columns |
|------|-------------|-------------|
| `orders.csv` | Contains order-level data | `order_id, user_id, restaurant_id, order_date, total_amount` |
| `users.json` | User information | `user_id, name, city, membership` |
| `restaurants.csv` | Restaurant details | `restaurant_id, restaurant_name, cuisine, rating` |

**Final merged dataset columns:**  
`order_id, user_id, restaurant_id, order_date, total_amount, restaurant_name_x, name, city, membership, restaurant_name_y, cuisine, rating`

---

## Requirements
- Python 3.x  
- Pandas  
- NumPy  
- Matplotlib / Seaborn  

Install dependencies using:

```bash
pip install pandas numpy matplotlib seaborn
