# COVID-19 Research Data Explorer

An interactive Streamlit app for exploring, cleaning, and visualizing COVID-19 research data from the CORD-19 dataset.

---

## 📌 Features
- **Step 1: Data Loading & Exploration**
  - Load the `metadata.csv` file from the CORD-19 dataset.
  - Explore dimensions, column types, missing values, and basic statistics.

- **Step 2: Data Cleaning & Preparation**
  - Handle missing values (drop or fill).
  - Convert date columns to datetime format.
  - Extract publication year and create new features (e.g., abstract word count).

- **Step 3: Data Analysis & Visualization**
  - Count papers by publication year.
  - Identify top journals publishing COVID-19 research.
  - Generate word frequency analysis and word clouds from titles.
  - Visualize trends using bar charts and plots.

- **Step 4: Streamlit Application**
  - Interactive dashboard to explore publications.
  - Widgets (sliders, dropdowns) for filtering data.
  - Visualizations displayed directly in the web app.

---

## 🚀 Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/covid19-research-explorer.git
   cd covid19-research-explorer
