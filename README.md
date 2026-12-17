# Applied Statistics

Repository for the **Applied Statistics** module at ATU.

**Author:** Francesca Ruberto
**Academic Year:** 2026/27


## Overview

This repository contains my code, analysis and assessment work for the Applied Statistics module. It uses Python to explore real-world data and to select and perform statistical tests to investigate claims about it.


## Dataset

This project uses the Iris dataset, provided as a CSV file by the Seaborn Data Repository.

The dataset contains **150 observations** from three different iris species: Setosa, Versicolor and Virginica.

Each observation includes four measurements:

- Sepal length
- Sepal width
- Petal length
- Petal width

The dataset can be accessed here:

[**Iris Dataset**](https://raw.githubusercontent.com/seaborn-data/master/iris.csv)

## Problems

### Problem 1 – Exploring Petal Length

The first problem focuses on petal length and its distribution across the Iris dataset.

It includes histograms and normal distribution curves to visualise the data, as well as calculations of the mean and standard deviation. The same analysis is then carried out separately for each species to compare their distributions.

### Problem 2 – Correlation

The second problem investigates the relationship between petal length and petal width.

It uses Pearson's correlation coefficient to measure the strength and direction of the relationship between the two variables. Scatter plots and regression lines are also used to visualise the relationship, both across all flowers and separately for each species.

### Problem 3 – Statistical Hypothesis Testing

The third problem focuses on comparing the petal measurements of different species using statistical hypothesis testing.

It uses independent two-sample t-tests to compare the species in pairs and investigates whether the differences in petal length and petal width are statistically significant.

The results are interpreted using p-values and a significance level of 0.05.

### Problem 4 – Analysis of Variance (ANOVA)

The fourth problem uses Analysis of Variance (ANOVA) to compare the petal measurements across the three iris species.

The aim is to investigate whether there are statistically significant differences between the groups. It also explores Type I errors and the risk of obtaining false positive results when performing multiple statistical tests.

## Libraries

The analysis is carried out using Python and the following libraries:

| Library | Purpose |
|---|---|
| **Pandas** | Used to load, organise and work with the dataset. |
| **NumPy** | Used for numerical calculations and mathematical operations. |
| **Matplotlib** | Used to create histograms, scatter plots and other visualisations. |
| **SciPy** | Used for statistical calculations and hypothesis testing. |

## Repository Structure

The repository is organised as follows:

```text
applied-statistics/
│
├── problems.ipynb
├── iris_dataset.csv
├── requirements.txt
├── README.md
├── AGENTS.md
└── .gitignore
```

- **`problems.ipynb`** – Contains the code, analysis and explanations for all four problems.
- **`iris_dataset.csv`** – Contains the Iris dataset.
- **`requirements.txt`** – Lists the Python libraries needed to run the notebook.

## How to Run

To run the notebook locally, first clone the repository:

```bash
git clone https://github.com/FrancescaRuberto/applied-statistics.git
cd applied-statistics
```

### 1. Create a virtual environment

```bash
python -m venv venv
```

Activate the environment:

**macOS / Linux**

```bash
source venv/bin/activate
```

**Windows**

```bash
venv\Scripts\activate
```

### 2. Install the required libraries

```bash
pip install -r requirements.txt
```

If Jupyter Notebook is not already installed, run:

```bash
pip install notebook
```

### 3. Run the notebook

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open `problems.ipynb` and run the cells in order, from top to bottom.

## References and Resources

The following resources were used throughout the assessment. They include the original assessment instructions, statistical explanations, Python documentation and examples that helped with the different problems.

### General

- [Applied Statistics – Assessment Instructions (Ian McLoughlin)](https://github.com/ianmcloughlin/applied-statistics/blob/main/assessment.md)
- [Iris Dataset – Seaborn Data Repository](https://raw.githubusercontent.com/seaborn-data/master/iris.csv)

### Problem 1 – Exploring Petal Length

- [Normal Distribution – Wikipedia](https://en.wikipedia.org/wiki/Normal_distribution)
- [SciPy – Normal Distribution](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.norm.html)
- [SciPy Lecture Notes](https://scipy-lectures.org/_downloads/ScipyLectures-simple.pdf)
- [Python Graph Gallery – Histogram](https://python-graph-gallery.com/histogram/)
- [GeeksforGeeks – Exploratory Data Analysis on Iris Dataset](https://www.geeksforgeeks.org/data-analysis/exploratory-data-analysis-on-iris-dataset/)
- [GeeksforGeeks – Box Plot and Histogram Exploration on Iris Data](https://www.geeksforgeeks.org/data-analysis/box-plot-and-histogram-exploration-on-iris-data/)
- [Matplotlib – Histogram](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.hist.html)
- [Matplotlib – Axvline](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.axvline.html)
- [NumPy – Mean](https://numpy.org/doc/stable/reference/generated/numpy.mean.html)
- [NumPy – Median](https://numpy.org/doc/stable/reference/generated/numpy.median.html)
- [NumPy – Unique](https://numpy.org/doc/stable/reference/generated/numpy.unique.html)
- [Pandas – Standard Deviation](https://pandas.pydata.org/docs/reference/api/pandas.Series.std.html)
- [Pandas – Boolean Indexing](https://pandas.pydata.org/docs/user_guide/indexing.html#boolean-indexing)

### Problem 2 – Correlation

- [NIST – Correlation](https://www.itl.nist.gov/div898/software/dataplot/refman2/auxillar/correlat.htm)
- [GeeksforGeeks – Create a Correlation Matrix Using Python](https://www.geeksforgeeks.org/data-science/create-a-correlation-matrix-using-python/)
- [Pandas – Correlation](https://pandas.pydata.org/docs/reference/api/pandas.Series.corr.html)
- [Pandas – GroupBy](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.groupby.html)
- [NumPy – Polyfit](https://numpy.org/doc/stable/reference/generated/numpy.polyfit.html)
- [Matplotlib – Scatter Plot](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.scatter.html)
- [Matplotlib – Plot](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.plot.html)

### Problem 3 – t-Tests

- [SciPy – Independent Samples t-Test](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ttest_ind.html)
- [Python for Data Science – Welch's t-Test](https://pythonfordatascience.org/welch-t-test-python-pandas/)
- [NIST – e-Handbook of Statistical Methods](https://www.itl.nist.gov/div898/handbook/)
- [Baumann – t-Test Introduction](https://jbaumann3.github.io/intro_r_for_bio_eco/t_test.html)

### Problem 4 – ANOVA

- [SciPy – One-Way ANOVA](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.f_oneway.html)
- [Penn State – One-Way ANOVA](https://online.stat.psu.edu/stat200/Lesson10)
- [NIST – One-Way ANOVA](https://www.itl.nist.gov/div898/software/dataplot/refman1/auxillar/onewayan.htm)
- [Statistics By Jim – One-Way ANOVA](https://statisticsbyjim.com/anova/one-way-anova/)
- [Krish Naik – ANOVA](https://www.krishnaik.in/ai-tutorials/statistics/anova)

### Additional Documentation

The following are additional general references for the libraries and tools used in this project. They were not specifically listed in the individual problem resources but provide useful documentation for the methods and functions used in the analysis.

- [Python Documentation](https://docs.python.org/3/)
- [NumPy Documentation](https://numpy.org/doc/stable/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Matplotlib Documentation](https://matplotlib.org/stable/)
- [SciPy Documentation](https://docs.scipy.org/doc/scipy/)
- [Jupyter Notebook Documentation](https://jupyter-notebook.readthedocs.io/en/stable/)

---