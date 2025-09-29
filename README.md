# Pandas Plotting Projects – Ramen & Exam Data

This repository contains two practical projects demonstrating **data visualization using Pandas** in Python:

1. **Ramen Ratings Plots** – `ramen-ratings.csv`  
2. **Exam Data Plots** – `exams.csv`  

Each project includes step-by-step tasks and questions for plotting and analyzing the datasets.

---

## 1️⃣ Ramen Ratings Plots

**Dataset**  
[Kaggle – Ramen Ratings](https://www.kaggle.com/datasets/residentmario/ramen-ratings)  

**Notebook**  
`Ramen_Plots.ipynb`

**Tasks**
1. Read the CSV into a DataFrame and display the first five rows.  
2. Create a **histogram** for the `Stars` column with bins for each quarter of a star.  
3. Create a **KDE plot** for the `Stars` column.  
4. Create a **bar plot** showing the average `Stars` by ramen `Style` (group the data first).  
5. Create a **bar plot** showing the total number of reviews for each ramen type.  
6. Create a **bar plot** showing the highest score given to each ramen type.

**Questions**
1. What is the most common style of ramen?

---

## 2️⃣ Exam Data Plots

**Dataset**  
[Kaggle – Exams](https://www.kaggle.com/datasets)  

**Notebook**  
`Exam_Plots.ipynb`

**Tasks**
1. Read the CSV into a DataFrame and display the first five rows.  
2. Use the Pandas `plot()` method to create a **box plot**.  
3. Use the Pandas `plot()` method to create a plot similar to **Figure 1** (example provided in practical).  
4. Group the data by `gender`, calculate the average scores, and create a **bar plot**.

**Questions**
1. What is the relationship between the `reading score` and the `writing score`?  
2. Does the type of `lunch` appear to affect average test scores?

---

## Project Structure
