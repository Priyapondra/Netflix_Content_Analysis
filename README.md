# Netflix Content Analysis 🎬

### Project Objective



The goal of this project is to perform an in-depth Exploratory Data Analysis (EDA) on a Netflix dataset (netflix\_titles.csv). This analysis tracks trends in content production, uncovers popular genres, evaluates maturity ratings, and mapping out the geographical distribution of movies versus TV shows on the platform. The project also includes time-series analysis, feature engineering, and advanced text-processing techniques.



### Core Features \& Analysis Workflow

###### 1.PData Cleaning \& Transformation

Handled missing values strategically (e.g., imputing missing entries in director and cast columns with 'Unknown').

Converted date strings into proper standard datetime formats (pd.to\_datetime) to unlock temporal analytics.



###### 2.Time-Series Analysis

Tracking the timeline of how content has been added to Netflix over the years to spot platform growth trends.



###### 3.Text Data Manipulation

Parsing and flattening nested/comma-separated strings in multi-valued categories like listed\_in (genres) and cast.



###### 4.Geographical \& Rating Analysis

Segmenting content distribution across different countries of origin and investigating the breakdown of audience maturity levels (ratings).



###### 5.Feature Engineering

Deriving meaningful new metrics from existing columns, such as calculating the relative 'content age'.



###### 6.Advanced Visualization

Building statistical and distributional plots to clearly illustrate relationships and distributions inherent to the data.





###### Prerequisites \& Requirements

To run this notebook, you will need the following Python libraries installed:



* pandas
* numpy
* matplotlib
* seaborn



###### How to Run the Project

* Clone or download this repository to your local machine.
* Ensure netflix\_titles.csv is placed in the same directory as the notebook.
* Launch JupyterLab or Jupyter Notebook
* Open In-Depth EDA.ipynb and execute the cells sequentially.



###### Technologies Used



\- Python

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn

\- Jupyter Notebook

