# Task 1 - Business Data Analysis

## 📌 Project Overview

This project performs exploratory data analysis (EDA) on a **Superstore dataset** using Python.

The analysis focuses on understanding sales, profit, product categories, discounts, delivery time, and relationships between numerical variables through data analysis and visualization.

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Google Colab / Jupyter Notebook

## 📂 Project Files

* `task_1_bda_(2).py` — Python source code
* `Task_1_BDA_(2).ipynb` — Google Colab/Jupyter Notebook
* `samplesuperstore.csv` — Dataset required to run the analysis

## 🔍 Analysis Performed

The project includes the following steps:

### 1. Data Loading and Inspection

The Superstore CSV dataset is loaded using Pandas. Initial data inspection is performed using:

* `head()`
* `info()`
* `describe()`
* Missing-value checking
* Unique category identification

### 2. Data Preprocessing

The `Order Date` and `Ship Date` columns are converted into datetime format.

A new column called **Delivery Days** is calculated to determine the number of days between the order date and shipping date.

### 3. Sales Analysis

Sales are grouped by product category to examine total sales for each category.

A bar chart is created to visualize **Sales by Category**.

### 4. Sales Distribution

A histogram is used to visualize the distribution of sales values across the dataset.

### 5. Profit Analysis

Profit is analyzed across different product categories using bar charts.

Box plots are also used to examine:

* Overall profit distribution
* Profit variation across categories

### 6. Discount and Profit Analysis

A scatter plot is created to investigate the relationship between **Discount** and **Profit**.

This helps visualize how different discount levels are associated with profit values.

### 7. Correlation Analysis

Numerical columns are selected and a correlation matrix is calculated.

A heatmap is then created to visualize relationships between numerical variables.

## 📊 Visualizations

The project generates several visualizations, including:

* Sales by Category
* Sales Distribution
* Profit by Category
* Sales Distribution by Category
* Profit Distribution
* Profit Variation Across Categories
* Impact of Discount on Profit
* Correlation Heatmap

These visualizations are created using Matplotlib and Seaborn.

## ▶️ How to Run

### Option 1: Google Colab

1. Upload the `.ipynb` file to Google Colab.
2. Upload `samplesuperstore.csv` to the Colab environment.
3. Run the notebook cells sequentially.

### Option 2: Jupyter Notebook

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn
```

Then open:

```text
Task_1_BDA_(2).ipynb
```

and run the cells.

### Option 3: Python

Make sure the dataset path in the Python file points to your local `samplesuperstore.csv` file.

Then run:

```bash
python task_1_bda_(2).py
```

## 📁 Recommended GitHub Structure

```text
Task-1-BDA/
│
├── README.md
├── task_1_bda_(2).py
├── Task_1_BDA_(2).ipynb
└── samplesuperstore.csv
```

## 🎯 Objective

The main objective of this project is to apply basic **Business Data Analytics** techniques to a real-world-style sales dataset and understand business performance through data exploration and visualization.

## 👤 Author

**Your Name**

> Replace `Your Name` with your name before uploading the project to GitHub.
> <img width="734" height="560" alt="task 2 pic 1" src="https://github.com/user-attachments/assets/2f3dce6b-d810-4d9d-bf3a-fd4dd2583f32" />
<img width="712" height="468" alt="task 2 pic 2" src="https://github.com/user-attachments/assets/e787658f-719f-4564-9a96-a97dc54d433a" />
<img width="573" height="459" alt="task 2 pic 3" src="https://github.com/user-attachments/assets/08a86c67-48a1-4578-a4e8-9897a08cf0da" />
<img width="567" height="451" alt="task 2 pic 4" src="https://github.com/user-attachments/assets/c34afe59-184e-4caa-b339-66037c1d9082" />
<img width="589" height="414" alt="task 2 pic 5" src="https://github.com/user-attachments/assets/562294d2-2299-45d8-9ff2-8369d7f02e05" />
<img width="593" height="452" alt="task 2 pic 6" src="https://github.com/user-attachments/assets/ce8b6b80-37fd-4a61-8bb9-9f3595752cec" />
<img width="589" height="453" alt="task 2 pic 7" src="https://github.com/user-attachments/assets/7b3969e3-a475-4260-b92e-d6a2e226b74c" />
<img width="600" height="503" alt="task 2 pic 8" src="https://github.com/user-attachments/assets/224e1005-3ec2-43bc-b0ef-57f216e12921" />







