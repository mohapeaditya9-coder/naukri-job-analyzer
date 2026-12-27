<p align="center">
  <img src="https://via.placeholder.com/1200x300/0a3871/ffffff?text=NaukriAnalyzer+%E2%80%94+IT+Job+Vacancy+%26+Salary+Trend+Analyzer" alt="NaukriAnalyzer Banner" width="100%" />
</p>

<h1 align="center">NaukriAnalyzer — IT Job Vacancy & Salary Trend Analyzer</h1>

<p align="center">
  A simple full-stack web app that collects IT job listings from Naukri.com, cleans the data, saves it in SQLite, and shows easy-to-read charts, salary trends, and reports.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Flask-3.x-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/Selenium-Scraper-43B02A?style=for-the-badge&logo=selenium&logoColor=white" alt="Selenium" />
  <img src="https://img.shields.io/badge/Pandas-Data-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas" />
  <img src="https://img.shields.io/badge/NumPy-Stats-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/Plotly.js-Charts-3F4F75?style=for-the-badge&logo=plotly&logoColor=white" alt="Plotly" />
  <img src="https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap 5" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-v3-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License" />
</p>

---

## 📌 What This Project Does

Searching for IT jobs and guessing fair salaries takes a lot of time. **NaukriAnalyzer** automates that process in one place:

1. You type a **job role**, **city**, **experience**, and **number of pages**.
2. The app scrapes job listings from **Naukri.com** automatically.
3. It cleans messy text (salaries, cities, experience, duplicate jobs, and skill names).
4. It saves everything in a **SQLite database** (`jobs.db`).
5. It analyzes the data with **Pandas & NumPy** and displays **9 interactive Plotly charts**.
6. You can search, edit, delete, and download reports as **CSV, Excel, or PDF**.

---

## 🌐 Live Demo

- **Live App:** `[Add your deployed URL here — e.g., https://your-app.onrender.com]`
- **GitHub Repo:** https://github.com/mohapeaditya9-coder/naukri-job-analyzer

---

## 🎥 Demo Video

> Add your demo video link here: `[https://your-demo-video-link]`

<p align="center">
  <img src="https://via.placeholder.com/800x400/0f1c32/38bdf8?text=Demo+Video+Placeholder" alt="Demo Video Placeholder" width="80%" />
</p>

---

## 📸 Screenshots

| Home Page | Job Search & Scraper |
| :---: | :---: |
| ![Home Page](https://via.placeholder.com/600x340/0062cc/ffffff?text=Home+Page) | ![Job Search](https://via.placeholder.com/600x340/0284c7/ffffff?text=Job+Search+%26+Scraper) |

| Dashboard | Analytics & Insights |
| :---: | :---: |
| ![Dashboard](https://via.placeholder.com/600x340/0a3871/ffffff?text=Dashboard) | ![Analytics](https://via.placeholder.com/600x340/1e40af/ffffff?text=Analytics) |

| Database Admin |
| :---: |
| ![Database Admin](https://via.placeholder.com/900x360/0f172a/38bdf8?text=Database+Admin) |

---

## 📊 Latest Scraped Dataset Snapshot

| Metric | Value |
| :--- | :--- |
| Unique Jobs | **136** |
| Raw Scraped Rows | **216** |
| Companies | **78** |
| Average Salary | **₹21.5 LPA** |
| Median Salary | **₹17.8 LPA** |
| Salary Range | **₹5.5–50 LPA** |
| Most Mentioned Skill | **Artificial Intelligence** |
| Dominant Work Mode | **On-site** |
| Top City | **Mumbai** |

---

## ✨ Key Features

- **Easy Job Scraping**
  - Automated **Selenium + BeautifulSoup4** scraper
  - Live progress bar while scraping
  - Live job counter
  - Live console logs showing each step
- **Automatic Data Cleaning**
  - Converts salaries into numeric **LPA**
  - Normalizes experience ranges
  - Removes duplicate jobs automatically
  - Standardizes city names (e.g., `Bangalore` → `Bengaluru`)
  - Standardizes skill acronyms (e.g., `ML` → `Machine Learning`, `aws` → `AWS`)
- **Smart Database Control**
  - Full **SQLite CRUD** (Add, View, Edit, Delete)
  - **Dataset Source Switcher** to view **Scraped Only**, **All**, or **Sample** data
- **Charts & Analytics**
  - **9 interactive Plotly.js charts**
  - **Pandas & NumPy** statistics (average, median, min, max, quartiles, standard deviation)
  - **Auto-refresh** dashboard every 30 seconds
  - Search, filter, and pagination for job listings
- **Downloadable Reports**
  - Export to **CSV**
  - Export to **Excel (`.xlsx`)**
  - Export to **PDF**
- **Clean, Modern UI**
  - Mobile-friendly responsive layout
  - **Dark / Light Mode** toggle
  - Unified collapsible **3-lines (`☰`) sidebar** on every page
- **Testing & Quick Start**
  - Automated unit tests using `unittest`
  - One-click Windows launcher (`start_app.bat`)

---

## 🛠️ Tech Stack

| Part | Tools Used |
| :--- | :--- |
| **Frontend** | HTML5, CSS3, Bootstrap 5, Tailwind CSS v3, JavaScript, Plotly.js |
| **Backend** | Python, Flask, Gunicorn |
| **Database** | SQLite (`jobs.db`) |
| **Python Libraries** | Selenium, BeautifulSoup4, Pandas, NumPy, Matplotlib, openpyxl |
| **Testing & Tools** | `unittest`, `start_app.bat`, Git & GitHub |

---

## 🏗️ How It Works (Architecture)

```mermaid
flowchart TB
    U["Browser (HTML / CSS / Bootstrap / Tailwind / JS / Plotly.js)"] --> F["Flask Server (app.py)"]
    F --> S["Scraper (scraper.py — Selenium + BeautifulSoup4)"]
    F --> D["Database Helper (database.py)"]
    S --> D
    D <--> DB[("SQLite (jobs.db)")]
    F --> A["Data Analysis (analysis.py — Pandas + NumPy)"]
    A --> D
    A --> V["Charts (visualization.py — Plotly.js)"]
    V --> U
    F --> E["Reports (CSV / Excel / PDF)"]
```

---

## 🔄 Step-by-Step Workflow

```mermaid
flowchart LR
    A["1. Enter Role, City, Exp & Pages"] --> B["2. Scrape Naukri.com"]
    B --> C["3. Track Progress & Logs"]
    C --> D["4. Clean & Remove Duplicates"]
    D --> E["5. Save to SQLite"]
    E --> F["6. Analyze with Pandas & NumPy"]
    F --> G["7. View Charts & Export Reports"]
```

1. **Enter Details** — Choose job role, city, experience level, and number of pages.
2. **Scrape Jobs** — Selenium opens the pages and BeautifulSoup4 reads the job cards.
3. **Watch Live Progress** — See the progress bar, job count, and console logs live.
4. **Clean Data** — Fix salary, experience, city, and skill formats and drop duplicate listings.
5. **Save Data** — Store everything in SQLite tagged as **Scraped** or **Sample**.
6. **Analyze** — Pandas & NumPy calculate totals, averages, medians, spreads, and rankings.
7. **Explore & Export** — View 9 interactive charts and download CSV, Excel, or PDF reports.

---

## 📁 Folder Structure

```text
Naukri-web/
├── .github/workflows/pages.yml
├── static/
│   ├── css/
│   │   ├── style.css
│   │   ├── tailwind.css
│   │   └── tailwind.input.css
│   ├── images/
│   └── js/
│       ├── datatable.js
│       ├── main.js
│       └── scraper_ui.js
├── templates/
│   ├── analytics.html
│   ├── base.html
│   ├── dashboard.html
│   ├── database.html
│   ├── index.html
│   ├── jobs.html
│   └── search.html
├── analysis.py
├── app.py
├── database.py
├── generate_project_pdf.py
├── index.html
├── jobs.db
├── make_presentation.py
├── preview.html
├── Procfile
├── README.md
├── render.yaml
├── requirements.txt
├── scraper.py
├── start_app.bat
├── tailwind.config.js
├── test_app.py
├── vercel.json
└── visualization.py
```

---

## 💻 How to Install & Run

### Option 1: Quick Start (Windows)
1. Download or clone this repository.
2. Install Python packages:
   ```bash
   pip install -r requirements.txt
   ```
3. Double-click **`start_app.bat`**.
4. Your browser will automatically open `http://127.0.0.1:5000`.

### Option 2: Manual Setup (Windows / macOS / Linux)
```bash
# 1. Clone the repo
git clone https://github.com/mohapeaditya9-coder/naukri-job-analyzer.git
cd naukri-job-analyzer

# 2. Create a virtual environment
python -m venv venv

# 3. Activate it
# Windows:
venv\Scripts\activate
# macOS / Linux:
source venv/bin/activate

# 4. Install required packages
pip install -r requirements.txt

# 5. Start the Flask server
python app.py
```
Then open **http://127.0.0.1:5000** in your browser.

---

## 📦 Requirements

- **Python 3.x**
- **Google Chrome** (needed for live Selenium scraping)
- Python libraries from `requirements.txt`:
  - `Flask`, `pandas`, `numpy`, `beautifulsoup4`, `selenium`, `plotly`, `requests`, `webdriver-manager`, `openpyxl`, `matplotlib`, `gunicorn`

---

## 🧭 Pages & How to Use Them

Open the **`☰` sidebar button** on the top-left corner of any page to switch sections, export files, or change Dark / Light Mode.

| Page | Route | What You Can Do |
| :--- | :--- | :--- |
| **Home** | `/` | See the project overview, quick stats, and navigate anywhere |
| **Job Search & Scraper** | `/search` | Enter role, location, experience, and pages, then scrape with live progress logs |
| **Dashboard** | `/dashboard` | View key stats, charts, and toggle 30-second auto-refresh |
| **Job Listings** | `/jobs` | Search, filter, and browse paginated job records |
| **Analytics & Insights** | `/analytics` | Switch between **Scraped Only / All / Sample**, read stats, and view all 9 charts |
| **Database Admin** | `/database` | Add, edit, delete, refresh, or clear job records in SQLite |

---

## 🧩 Core Python Files

<details>
<summary><b>Click to see what each file does</b></summary>

- **`app.py`** — Main Flask server, page routes, REST APIs, and export downloads.
- **`scraper.py`** — Scrapes Naukri.com using Selenium + BeautifulSoup4, parses salaries/experience, and tracks live progress.
- **`database.py`** — Creates and manages the SQLite table (`jobs`), handles CRUD actions, prevents duplicate inserts, and separates scraped vs. sample rows.
- **`analysis.py`** — Uses Pandas & NumPy to clean data, remove duplicates, normalize cities/skills, and calculate statistics.
- **`visualization.py`** — Builds all 9 interactive Plotly.js charts.
- **`test_app.py`** — Runs automated unit tests using `unittest`.
- **`start_app.bat`** — One-click Windows launcher that starts the server and opens the site.

</details>

---

## 🧹 Data Cleaning Steps

<details>
<summary><b>Click to see how raw data is cleaned</b></summary>

1. **Salary → LPA:** Converts salary text (like `12-25 Lacs PA`) into clean numbers (`min_salary`, `max_salary`, `avg_salary`).
2. **Experience → Years:** Extracts numeric minimum and maximum years (handles ranges and `Fresher`).
3. **Duplicate Removal:** Removes repeated listings using job links and title/company/city keys.
4. **City Cleanup:** Removes prefixes like `Hybrid - ` and merges aliases (`Bangalore` → `Bengaluru`, `Gurugram` → `Gurgaon`, `Greater Noida` → `Noida`).
5. **Skill Formatting:** Standardizes skill names and acronyms (`AWS`, `GCP`, `SQL`, `AI`, `NLP`, `Machine Learning`, `React.js`, `Node.js`, `PyTorch`, `PostgreSQL`).
6. **Source Filtering:** Keeps real scraped rows separate from sample seed data.

</details>

---

## 📈 All 9 Interactive Charts

1. **Jobs by Top Cities** — Bar chart of vacancies per city
2. **Top Hiring Companies** — Horizontal bar chart of companies with the most openings
3. **Salary Distribution** — Salary brackets in LPA
4. **Experience Distribution** — Entry, Mid, Senior, and Lead split
5. **Top In-Demand Skills** — Most requested skills across listings
6. **Work Mode Breakdown** — On-site vs. Hybrid vs. Remote
7. **Salary Progression by Experience** — Mean and median salary trend
8. **Role Benchmarks** — Average salary or job count by role category
9. **Job Posting Recency Trend** — How recently listings were posted

Along with **Pandas & NumPy descriptive statistics**: average, median, minimum, maximum, Q25/Q75 quartiles, standard deviation, and salary disclosure rate.

---

## 🗄️ Database Management

- Stored locally in **`jobs.db`** (SQLite).
- Add new jobs manually, edit existing records, delete single entries, or clear all data.
- Switch easily between **Scraped Only**, **All**, and **Sample** records when viewing analytics.

---

## 📥 Export Options

- **CSV Export** — Simple spreadsheet download for Excel or data tools
- **Excel Export (`.xlsx`)** — Clean workbook generated with `openpyxl`
- **PDF Export** — Downloadable report for sharing or printing

---

## ✅ Testing

Run the automated unit test suite with:

```bash
python test_app.py
```

Tests verify:
- SQLite CRUD (Add, Read, Update, Delete)
- Salary, experience, and work-mode parsers
- Pandas & NumPy analytics calculations
- Plotly chart generation
- All Flask routes and exports
- Full API lifecycle (`clear`, `add`, `edit`, `delete`, `refresh`)

---

## 🔮 Future Improvements

- Deploy the Flask app with persistent storage so everyone can use it live online.
- Add scheduled scraping to track salary changes over time.
- Support more job portals.
- Add user accounts and saved job lists.

---

## 🎓 What I Learned

- Building a full-stack web app with **Python Flask** and **SQLite**
- Web scraping dynamic pages with **Selenium** and **BeautifulSoup4**
- Cleaning real-world messy data with **Pandas** and **NumPy**
- Building responsive dashboards with **Bootstrap 5**, **Tailwind CSS v3**, and **Plotly.js**
- Writing unit tests with `unittest` and configuring **Gunicorn** for deployment

---

## ⚡ Challenges Faced

- **Duplicate Job Cards:** Avoiding nested HTML wrappers that caused the same job to be scraped twice.
- **Messy Text Data:** Cleaning inconsistent salary strings, multi-city locations, and skill naming variations.
- **Real vs. Sample Data:** Making sure graphs and stats use real scraped records instead of default sample data.
- **Production Setup:** Switching from Tailwind Play CDN to compiled Tailwind CSS v3 and fixing Gunicorn start configuration.

---

## 🏷️ GitHub Topics

`python` `flask` `sqlite` `selenium` `beautifulsoup4` `pandas` `numpy` `plotly` `matplotlib` `openpyxl` `gunicorn` `bootstrap5` `tailwindcss` `web-scraping` `data-analysis` `salary-trends` `job-market-analytics` `dashboard`

---

## 🤝 Contributing

Contributions are welcome!

1. Fork this repository
2. Create a new branch (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -m "Add my feature"`)
4. Push the branch (`git push origin feature/my-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 👤 Author

**Aditya Mohape**  
- GitHub: [@mohapeaditya9-coder](https://github.com/mohapeaditya9-coder)  
- Repository: [naukri-job-analyzer](https://github.com/mohapeaditya9-coder/naukri-job-analyzer)

---

## 🙏 Acknowledgements

Thanks to the open-source projects behind this app: Flask, Gunicorn, Selenium, BeautifulSoup4, Pandas, NumPy, Matplotlib, openpyxl, Plotly.js, Bootstrap 5, and Tailwind CSS.
