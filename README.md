# Using Data to Evaluate Latest Games in the Market

## About the Project

This project explores the **PC gaming market using Steam data** to understand what makes a game successful. By analyzing downloads, pricing, ratings, genres, developers, and publishers, the project aims to help **publishers and stakeholders** make better, data-driven decisions when evaluating games.

The work is based on my **MSc dissertation in Data Analytics with Business Intelligence** at the **University of Leicester** and focuses on combining clear visual analysis with predictive modeling.

---

## Why This Project?

The gaming industry releases thousands of games every year, making it difficult for publishers to identify which games are worth investing in. This project addresses that problem by:

* Studying historical Steam data
* Identifying trends in successful games
* Comparing free vs paid games
* Evaluating developers and publishers
* Forecasting future game production

---

## Dataset

* **Source:** Steam Store Games Dataset (Kaggle)
* **File:** `games.csv`
* **Records:** ~56,000 games

### Key Information Used

* Game price (free / paid)
* Estimated number of owners (downloads)
* Positive and negative reviews
* Genres and categories
* Supported languages
* Operating systems
* Developers and publishers

---

## Tools Used

* **Python** for analysis
* **Pandas & NumPy** for data cleaning and processing
* **Matplotlib & Plotly** for visualizations
* **Scikit-learn** for predictive modeling
* **Jupyter Notebook** for experimentation and reporting

---

## Analysis Performed

The project includes detailed exploratory data analysis such as:

* Most downloaded games on Steam
* Price comparison of games
* Free vs paid games analysis
* Downloads based on language and operating system
* Top developers and publishers by downloads and ratings
* Genre and category distribution

### Sample Visualizations



---

## Predictive Modeling

To understand future trends in game production, three models were tested:

* Exponential Weighted Moving Average (EWMA)
* Linear Regression
* Random Forest Regression

Among these, **Random Forest Regression** performed the best, achieving the lowest error and providing the most reliable predictions.


---

## Network Analysis

A network graph was used to visualize relationships between different game genres, highlighting how certain genres dominate and connect within the market.

---

## Project Structure

```
├── USING DATA TO EVALUATE LATEST GAMES.ipynb   # Main analysis notebook
├── games.csv                                  # Dataset
├── DISSERTATION.pdf                           # MSc dissertation
├── images/                                   # Visualizations
├── README.md                                  # Project overview
```

---

## Key Takeaways

* Free-to-play games attract a much larger audience
* Action and Indie genres dominate the Steam market
* English-supported games are the most common
* Valve and Ubisoft lead in both downloads and ratings
* Random Forest is the most effective prediction model

---

## Conclusion

This project shows how **data analytics and machine learning** can be applied to real-world problems in the gaming industry. By combining visual insights with predictive models, it provides a clear and practical way to evaluate games and market trends.

---

## Author

**Sai Pradeep Chowdary Kandula**
MSc Data Analytics with Business Intelligence
University of Leicester

---

⭐ If you find this project useful, feel free to star the repository.
