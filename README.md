# 🚗 Determinants of Used Car Prices  
## An Analysis of Web-Scraped Cars24 Marketplace Data  

End-to-End Web Scraping | Data Cleaning | Exploratory Data Analysis | Pricing Structure Insights  

---

## 📌 Project Overview

This project analyzes the structural, lifecycle, and behavioral drivers influencing used car listing prices using web-scraped data from the Cars24 marketplace.

The objective is to identify key determinants of resale value and understand pricing dynamics within an online used car marketplace.

The project covers the complete analytical pipeline:

- Data extraction via web scraping  
- Data cleaning and preprocessing  
- Exploratory Data Analysis (EDA)  
- Univriate, Bivariate and Multivariate interaction analysis  
- Correlation validation  
- Pricing structure interpretation  

---

## 🛠 Tech Stack

**Programming Language**
- Python  

**Libraries Used**
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Requests
- Re
- Warnings
- Time

---

## 📊 Dataset Features

### Numerical Variables
- listing_price  
- original_price  
- discount  
- year  
- odometer_value  
- wishlist_count  

### Categorical Variables
- car_brand  
- car_model
- car_segment  
- fuel_type  
- transmission_value  
- ownership  

**Target Variable**
- listing_price  

---

## 🔍 Key Analysis Areas

1. Price distribution & outlier detection  
2. Brand-level pricing structure  
3. Segment-based price separation  
4. Depreciation trend (Year vs Listing Price)  
5. Mileage impact on resale value  
6. Transmission & fuel interaction effects  
7. Correlation matrix analysis  
8. Demand signal analysis using wishlist engagement  

---

## 📈 Major Findings

- Original price is the strongest numeric determinant of listing price (correlation ≈ 0.93).  
- Car segment creates the largest structural pricing gap.  
- Luxury brands command significant resale premiums despite lower inventory share.  
- Newer vehicles retain higher resale value, confirming lifecycle depreciation trends.  
- Automatic transmission consistently commands a pricing premium across segments.  
- Fuel type influences price within segments, especially in the STANDARD tier.  
- Wishlist engagement is concentrated in mid-tier and budget brands, indicating demand sensitivity.  

---

## 🧠 Pricing Driver Hierarchy

### Primary Drivers
- Segment  
- Brand  
- Original Price  

### Secondary Drivers
- Manufacturing Year  
- Transmission Type  

### Moderate Influencers
- Mileage  
- Ownership  

### Supportive / Behavioral Factors
- Fuel Composition  
- Discount  
- Wishlist Engagement  

---

## 📂 Repository Structure

- `used_car_price_analysis.ipynb` → Complete analysis notebook  
- `requirements.txt` → Project dependencies  
- `used_car_price_analysis_presentation.pptx` → Presentation slides 