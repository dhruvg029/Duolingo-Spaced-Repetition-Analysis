# Duolingo Spaced Repetition Data Analysis
This code demonstrates the analysis of the [Duolingo Spaced Repetition Dataset](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/N8XJME) provided by the Duolingo Research, and how it can help solve a real world use case for different native language users.

<img width="926" height="250" alt="image" src="https://github.com/user-attachments/assets/785f6837-8f5f-4151-ad71-a27faf90648a" />

## About the Dataset
Each line in the dataset refers to a Duolingo lesson that had a target word to practice. This is the data having 13 million examples of real people practicing vocabulary across different languages. By tracking how well they remembered the words, how often they studied, and the characteristics of the words themselves, the dataset was developed.

## Repository Contents 
- **Exploratory Data Analysis:** The basic data analysis and visualization can be found in the `exploratory_data_analysis.ipynb` notebook.
- **Modelling and Visualization:** The modeling of the data and then weights visualization can be seen in the `spaced_repetition_analysis.ipynb` notebook.

## What use case to solve?
Do speakers of various native tongues face equivalent challenges while learning a foreign language?

## Methodology
- Extracted the grammatical tags from the `lexeme_string` column in each row using regular expressions.
- Performed One-Hot Encoding on the grammar tags using the `MultiLevelBinarizer()` function in Python.
- Created features + taken important ones to model the data using Ridge Regression.
- Got the coefficients of the Ridge Regression and can be considered as weights.
- Visualized the weights and performed comparisons using heatmaps.

## Solution
<p align = "center">
  <img src = "https://github.com/dhruvg029/Duolingo-Spaced-Repetition-Analysis/blob/main/heatmap.png" height = 450 width = 450>
</p>

- The heatmap shows the comparison of users with different native languages learning English with respect to the grammatical tags (Refer to [Apertium](https://wiki.apertium.org/wiki/List_of_symbols) for knowing different tags).
- Although for 1 language, some respective grammar areas are easy to learn, but for the others it's quite difficult.
- More negative the coefficient, more difficulty in learning words which come under the respective grammar tag.
- Can help in creating a **customized learning experience** for different native languages.

<p align = "center">
  <img width="500" height="450" alt="image" src="https://github.com/user-attachments/assets/e622a614-afaa-4556-bcd2-138745803c66" />
</p>
