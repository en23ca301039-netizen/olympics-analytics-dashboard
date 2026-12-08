# 🏅 OlympicsAnalytics — Global Sports Performance Dashboard (1992–2026)

An interactive data visualization and web portfolio project analyzing Olympic Games performance across **18 editions (1992–2026)**. Built with **Tableau Public** for visual analytics and storytelling, and integrated into a responsive **Python Flask** web application using the Tableau Embedding API v3.

🔗 **Live Tableau Public Visualization:** [Global Olympic Overview](https://public.tableau.com/app/profile/praveen.dangi/viz/Book1_17967339169880/GlobalOlympicOverview)

---

## 📊 Dataset & Coverage

| Metric | Value |
| :--- | :--- |
| **Time Span** | 1992 – 2026 (18 Olympic Editions) |
| **Total Medals Tracked** | 6,025 |
| **Gold Medals** | 1,959 |
| **Athletes Analyzed** | 8,000 |
| **Sport Categories** | 21 |

---

## ✨ Key Features

### 1. Interactive Tableau Dashboard (`Global Olympic Overview`)
* **Executive KPI Strip:** Dynamic summary cards displaying Total Medals (`6,025`), Total Gold (`1,959`), and Total Athletes (`8,000`).
* **Global Medal Footprint:** Interactive choropleth world map highlighting medal distribution across competing nations.
* **Historical Medal Trend:** Time-series line chart tracking total medals awarded per edition from 1992 to 2026.
* **Sport Category Efficiency:** Horizontal bar chart ranking all 21 sport categories by average medals per athlete.
* **Dynamic Top-10 Countries Chart:** Powered by a custom `KPI Selector` parameter allowing instant switching between **Total Medals**, **Gold**, **Silver**, and **Bronze**.
* **Cross-Filtering:** Clicking any country, year, or sport category dynamically filters all visuals and KPI cards across the dashboard.

### 2. Multi-Scene Tableau Story (`Olympic Performance Story`)
A 5-point guided visual narrative walking viewers through:
1. **Global Medal Footprint** — Geographic concentration of Olympic success.
2. **Medal Trend (1992–2026)** — Edition-by-edition consistency and peak volume.
3. **Top Sport Categories** — Athlete-to-medal efficiency across disciplines.
4. **Top 10 Countries KPI** — Dominance of leading Olympic nations.
5. **Executive Dashboard** — Full interactive exploration.

### 3. Flask Web Portfolio
* Clean, responsive single-page interface featuring a hero banner, project overview, dataset summary bar, 6 key insight cards, and embedded Tableau Dashboard and Story sections.

---

## 🔍 Key Analytical Insights

* **Top-Heavy National Dominance:** The **United States (735 medals)** and **China (696 medals)** lead the all-time rankings by a wide margin ahead of **Russia (429)** and **Great Britain (401)**.
* **Consistent Edition Volume:** Total medals awarded per edition stayed steady between a low of **305 (2000)** and a peak of **363 (2020)**, reaching **334 in 2026**.
* **Highest Per-Athlete Efficiency:** **Biathlon (1.69)** and **Shooting (1.66)** record the highest average medals per athlete across all 21 categories, followed by **Cycling (1.62)**, whereas **Gymnastics (1.34)** and **Sliding (1.31)** show tighter podium yields.
* **Gold Medal Share:** Roughly one-third (**1,959 of 6,025**) of all tracked medals are gold, heavily concentrated among the top 10 nations.

---

## 🛠️ Tech Stack

* **Data Visualization:** Tableau Public, Tableau Embedding API v3
* **Backend:** Python 3, Flask
* **Frontend:** HTML5, CSS3 (Custom Responsive Grid & Flexbox)

---

## 📁 Project Structure

```text
olympics-analytics-dashboard/
├── app.py                  # Flask application entry point
├── requirements.txt        # Python dependencies
├── .gitignore              # Ignored cache and environment files
├── README.md               # Project documentation
├── templates/
│   └── index.html          # Main web page with embedded Tableau views
└── static/
    └── css/
        └── style.css       # Custom styling and responsive layout
