# 📊 Twitter Sentiment Analysis with Dashboard

## 📁 Project Description

The **Twitter Sentiment Dashboard** is an interactive Power BI report designed to visualize and analyze sentiment trends from Twitter data. This project processes and combines labeled datasets (training and validation) to explore public opinions, categorize tweets based on sentiment (Positive, Negative, Neutral, Irrelevant), and provide key performance indicators (KPIs), visualizations, and filters for deeper insights.

The dashboard consists of:

- **KPI Cards**: Displaying Total Tweets, Positive, Negative, and Neutral counts.
- **Pie Charts**: Showing sentiment breakdowns by sentiment type.
- **Bar Chart**: Distribution of sentiments across all tweets.
- **Line Chart**: Trend of tweet sentiments over time or entity (optional).
- **Map Visualization**: Geographical analysis of sentiments (based on entity/location).
- **Slicers**: Interactive filters for Entity, Source, and Sentiment.

## 📦 Folder Structure

```bash
twitter-sentiment-dashboard/
├── data/
│   ├── cleaned_training.csv
│   └── cleaned_validation.csv
├── assets/
│   └── dashboard_screenshot.png
├── README.md
└── setup.sh
```

## 🛠 Requirements

- Power BI Desktop (latest version)
- CSV files: `cleaned_training.csv` and `cleaned_validation.csv`
- Basic familiarity with Power BI (importing data, using visuals, DAX)

---

## 🚀 Getting Started

### 1. Clone the Project Folder

```bash
git clone <your-repo-url>
cd twitter-sentiment-dashboard
```

Or manually download the folder and extract it.

### 2. Setup Environment (optional but structured)

Create the folder structure:

```bash
bash setup.sh
```

This will auto-create required folders like `data` and `assets`.

### 3. Open Power BI

- Launch Power BI Desktop
- Load both CSV files via **Home > Get Data > Text/CSV**
- Combine the datasets using Power Query
  - Add a "Source" column with values `"Training"` and `"Validation"`
  - Append both queries into one table named `Combined`

### 4. Create Visuals in Power BI

- KPI Cards for:
  - Total Tweets
  - Positive Tweets
  - Neutral Tweets
  - Negative Tweets
- Donut Charts:
  - Sentiment distribution by category
- Bar Chart:
  - Sentiment Frequency (e.g., count of each sentiment)
- Line Chart:
  - Trend over entities or timeline
- Map:
  - Location-based sentiment using `entity`
- Slicers:
  - Entity
  - Sentiment
  - Source

---

## 📝 Sample Bash Setup Script

Create this as `setup.sh` in your project folder:

```bash
#!/bin/bash

echo "Creating folder structure..."
mkdir -p twitter-sentiment-dashboard/{data,assets}
echo "Folders created: data/, assets/"
```

Make it executable:

```bash
chmod +x setup.sh
./setup.sh
```

---

## 👨‍💼 Author

**Shashank Mishra**

---


