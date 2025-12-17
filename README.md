# Movie Budget and Performance Analysis

A learning project exploring the relationship between movie budgets, ratings, and profitability using web scraping and data analysis techniques.

## Project Overview

This project was created as part of a data analysis learning course (Week 3). It combines data from multiple sources to investigate how movie budgets relate to critical ratings and financial success. The project demonstrates skills in web scraping, API integration, data cleaning, and exploratory data analysis.

## Dataset

The project uses a custom dataset created by:
- **Scraping movie budget data** from [The Numbers](https://www.the-numbers.com/) website (~1000 movies)
- **Enriching with movie details** from the OMDB API (ratings, genres, directors, actors, etc.)
- **Merging and cleaning** the combined datasets

The final dataset includes:
- Production budgets
- Domestic and worldwide gross earnings
- IMDb ratings and votes
- Metascores
- Genre, director, writer, and actor information
- Release dates and runtime

**Note**: The dataset files (`full-df.csv`, `df_full_col.csv`) should be present in the repository to run the analysis.

## Tools and Libraries Used

- **Python 3.x**
- **pandas** - Data manipulation and analysis
- **numpy** - Numerical operations
- **BeautifulSoup** - Web scraping HTML parsing
- **requests** - HTTP requests for web scraping and API calls
- **matplotlib** - Data visualization
- **seaborn** - Statistical visualizations
- **Jupyter Notebook** - Interactive development environment

## What Analyses Were Performed

### 1. Data Collection and Cleaning
- Scraped movie budget data from multiple pages of The Numbers website
- Retrieved additional movie information via OMDB API
- Merged datasets and performed comprehensive data cleaning:
  - Standardized monetary values (removed currency symbols, converted to numeric)
  - Cleaned and standardized column names
  - Handled missing values
  - Removed duplicates
  - Standardized text formatting (titles, genres, etc.)

### 2. Hypothesis Testing

#### Hypothesis 1: Low Budget, High IMDb Rating
**Question**: Can movies with lower production budgets still achieve high IMDb ratings?

**Analysis**: 
- Identified movies in the bottom 25% of budgets that achieved ratings in the top 25%
- Visualized the relationship between production budget and IMDb rating
- Created a top 10 list of low-budget, high-rated movies

#### Hypothesis 2: IMDb Rating vs Profitability
**Question**: Are highly-rated movies more profitable?

**Analysis**:
- Calculated profit (worldwide gross - production budget)
- Computed correlation coefficient between IMDb rating and profit
- Visualized the relationship with scatter plots
- Identified top 10 most profitable high-rated movies

**Finding**: Found a correlation coefficient of approximately 0.22, indicating a weak positive relationship.

#### Hypothesis 3: Genre Profitability
**Question**: Are some genres more profitable than others?

**Analysis**:
- Calculated Return on Investment (ROI) by genre
- Analyzed average profit by genre
- Visualized top genres by ROI and average profit
- Filtered to genres with sufficient sample size (≥51 movies)

### 3. Visualizations Created
- Scatter plots showing budget vs. gross earnings
- Bar charts of top profitable movies
- Budget vs. rating scatter plots
- Genre profitability comparisons
- Correlation visualizations

## Key Insights

Based on the analysis:

1. **Budget and Ratings**: There are examples of low-budget movies that achieve high IMDb ratings, suggesting budget alone doesn't guarantee quality ratings.

2. **Rating and Profit**: The correlation between IMDb rating and profit is positive but relatively weak (r ≈ 0.22), indicating that high ratings don't always translate to high profitability.

3. **Genre Differences**: Some genres show higher average ROI and profit than others, though the analysis was limited to genres with sufficient data points.

4. **Top Performers**: The dataset includes blockbuster movies with very high profits, as well as smaller films that achieved critical success.

## How to Run the Project

### Prerequisites
- Python 3.x installed
- Required libraries (install via pip):
  ```bash
  pip install pandas numpy beautifulsoup4 requests matplotlib seaborn jupyter
  ```

### Steps

1. **Clone or download the repository**

2. **Ensure data files are present**:
   - `full-df.csv` or `df_full_col.csv` should be in the project directory
   - If missing, you can regenerate them by running `scraping_data_muayad.ipynb` (requires OMDB API key)

3. **Open the main analysis notebook**:
   ```bash
   jupyter notebook Week-3-Project.ipynb
   ```

4. **Run the cells sequentially**:
   - The notebook imports functions from `my_functions.py`
   - Loads and cleans the data
   - Performs hypothesis testing
   - Generates visualizations

### Note on API Key
The OMDB API key is currently visible in the code. For production use, this should be stored as an environment variable. The free tier of OMDB API has rate limits, so the scraping includes delays between requests.

## What I Learned from Building This Project

1. **Web Scraping**: Gained hands-on experience scraping HTML tables from websites using BeautifulSoup and handling pagination.

2. **API Integration**: Learned to work with REST APIs (OMDB) to enrich datasets, including handling rate limits and error cases.

3. **Data Cleaning**: Practiced comprehensive data cleaning techniques including:
   - Handling missing values
   - Standardizing formats (dates, currency, text)
   - Merging datasets with different structures
   - Dealing with data type conversions

4. **Exploratory Data Analysis**: Applied EDA techniques to explore relationships between variables and test hypotheses.

5. **Data Visualization**: Created various visualizations using matplotlib and seaborn to communicate findings.

6. **Code Organization**: Structured code into reusable functions in a separate module (`my_functions.py`).

7. **Statistical Analysis**: Calculated correlations and performed basic statistical comparisons between groups.

## Limitations and Next Steps

### Current Limitations

1. **Data Quality**: 
   - Some movies may have missing or incomplete data from the API
   - Title matching between scraped data and API results may not be perfect
   - The dataset represents a snapshot and doesn't account for inflation over time

2. **Analysis Scope**:
   - Correlation analysis is basic and doesn't account for confounding variables
   - Genre analysis simplified by taking only the first genre listed
   - No statistical significance testing performed

3. **Technical**:
   - API key is hardcoded (should use environment variables)
   - Some visualization warnings for special characters (CJK fonts)
   - Limited error handling in scraping functions

### Next Steps (Learning Opportunities)

1. **Advanced Analysis**:
   - Perform statistical significance testing (t-tests, ANOVA)
   - Build regression models to predict profitability
   - Account for inflation when comparing budgets across decades
   - Include more features (director, actor popularity, release timing)

2. **Data Improvements**:
   - Implement better title matching algorithms
   - Add data validation checks
   - Expand dataset with more movies or additional data sources

3. **Code Quality**:
   - Add comprehensive error handling
   - Implement logging for scraping operations
   - Create unit tests for functions
   - Refactor to use configuration files

4. **Visualization**:
   - Create interactive dashboards (e.g., using Plotly)
   - Improve chart aesthetics and accessibility
   - Add more detailed visualizations (time series, distributions)

5. **Deployment**:
   - Create a simple web app to showcase findings
   - Automate data collection with scheduled scripts
   - Document API usage and rate limits

---

**Note**: This project was created for educational purposes as part of a data analysis course. The analysis and insights are exploratory and should not be considered as professional investment or business advice.
