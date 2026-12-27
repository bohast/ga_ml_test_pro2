# ga_ml_test_pro2
## 1. Project Overview, Goal & Approach

* **Goal:** Predict monthly residential rent (in BHD) for properties in Bahrain as part of the Kaggle **Bahrain Rental Price Prediction Challenge**.
* **How Success Is Measured:** **Mean Absolute Error (MAE)** — the average gap, in BHD, between the predicted rent and the actual rent. Lower is better.
* **Data Used:** **27,763** historical listings for training and **6,941** listings for testing.
* **Overall Approach:** Start with a clean, reliable baseline, verify which property details actually drive price, and combine several different forecasting models so they balance out each other's weaknesses.

---

## 2. Inspecting, Cleaning & Preparing the Data

Before training any model, the listings were reviewed and cleaned to remove noise and missing gaps:

* **Removed empty or useless columns:** Four columns were completely blank (such as price per square meter and floor plans), and four more had the exact same value on every listing, so they were dropped.
* **Kept complete location names over missing map pins:** Earlier tests relied on map coordinates (`latitude` and `longitude`), which were missing for over half of the listings (**~54%**). Dropping them in favor of complete neighborhood, city, and governorate names gave the model a much clearer picture of location.
* **Handled missing details honestly:** Over half of the listings (**~54%**) did not specify whether the property was furnished, and **~41%** did not state whether water and electricity (EWA) were included. Instead of guessing, those blanks were labeled as `"Missing"` so the model wouldn't wrongly assume unlisted homes were furnished.
* **Fixed data formatting:** The `area` column holds neighborhood names (such as *Al Juffair* and *Seef*) rather than sizes, so it was grouped with the other location labels. The very few missing bedroom and bathroom counts (**7** bedrooms and **3** bathrooms in training) were filled with the typical middle value.
* **Adjusted for extreme prices:** Because a handful of luxury listings cost far more than average, rents and property sizes were rescaled during training so extreme properties wouldn't skew predictions for everyday homes.
* **Fair testing:** **80%** of the data was used to teach the model and **20%** was held back to measure how accurately it predicts unseen listings.

---

## 3. Data Exploration, Visuals & Key Insights

Looking closely at the listings revealed clear patterns in Bahrain's rental market:

* **Typical Rent vs. Extremes:** Most properties rent for a **median of 450 BHD/month** (half of all listings fall between **330 and 700 BHD**). However, prices range from **50 BHD** up to **25,000 BHD**, with only **16** listings above **5,000 BHD** — making the average (**584 BHD**) noticeably higher than what a typical renter pays.
* **What Drives Rent Most:** Property size has the strongest link to price, followed closely by the number of bathrooms and then bedrooms.
* **Property Type Differences:**
  * **Apartments** make up the bulk of the market (**21,638** listings, median **400 BHD**).
  * **Villas** (**5,281**, median **950 BHD**) and **Compounds** (**309**, median **900 BHD**) cost more than double the typical apartment.
  * **Penthouses** are the highest-priced common category (**158**, median **1,025 BHD**), while **Duplexes** sit in the middle (**250**, median **600 BHD**).
* **Location Matters Heavily:**
  * By governorate, **Capital** has the most listings (**13,191**, median **430 BHD**), followed by **Muharraq** (**7,543**, median **425 BHD**). **Northern Governorate** commands the highest typical rent (**5,285**, median **700 BHD**), while **Central** (**951**, median **260 BHD**) and **Southern** (**793**, median **350 BHD**) are more affordable.
  * Among the busiest neighborhoods, **Saar** (**700 BHD**) and **Janabiya** (**550 BHD**) sit well above **Seef** (**490 BHD**), **Al Juffair** (**400 BHD**), and **Hidd** (**290 BHD**).

### Helpful Charts Included
* Distribution chart comparing raw rent prices vs. rescaled prices (shows why most homes cluster around 330–700 BHD).
* Bar charts of typical rent by property type, governorate, and top neighborhoods.
* Correlation chart showing how size, bathrooms, and bedrooms track with rent.
* Missing-data chart showing that roughly half the listings lack furnishing, map, or amenity details.

---

## 4. Model Development, Testing & Improvements

Each round of testing made the predictions noticeably more accurate:

| Version | What Changed | Average Error (MAE) |
| :--- | :--- | :---: |
| **v3 (Early draft)** | Used mostly missing map coordinates, assumed blank `furnished` meant "Yes," and used a basic linear formula | **152.66 BHD** |
| **v4 (Clean baseline)** | Restored full neighborhood/city names, labeled missing details as "Missing," rescaled sizes, and added a safeguard against extreme guesses | **124.19 BHD** *(−28.47 BHD)* |
| **v5 (Combined model)** | Kept the clean data, tuned three different model types (a linear model plus two tree-based models), and blended their predictions together | **103 BHD** *(−21.19 BHD)* |BHD)
