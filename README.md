# NaukriAnalyzer — IT Job Vacancy & Salary Trend Analyzer

A simple full-stack web application that scrapes IT job listings from Naukri.com based on user input, cleans the data, stores it in SQLite, analyzes job and salary trends using Pandas and NumPy, and displays interactive charts and reports.

---

## Project Goal

Automatically scrape live IT job listings from Naukri.com based on user inputs (job role, location, experience, and number of pages), clean and normalize the data, store it in SQLite, analyze market trends using Pandas and NumPy, and visualize insights through interactive dashboards.

---

## Live Demo & Links

- **GitHub Repository:** https://github.com/mohapeaditya9-coder/naukri-job-analyzer
- **Live Demo:** Add your deployed URL here (for example, Render URL)
- **Demo Video:** Add your demo video link here

---

## Latest Scraped Dataset Snapshot

- **Unique Jobs:** 136
- **Raw Scraped Rows:** 216
- **Companies:** 78
- **Average Salary:** ₹21.5 LPA
- **Median Salary:** ₹17.8 LPA
- **Salary Range:** ₹5.5–50 LPA
- **Most Mentioned Skill:** Artificial Intelligence
- **Dominant Work Mode:** On-site
- **Top City:** Mumbai

---

## Features

- Automated Selenium + BeautifulSoup4 scraper
- Live scraping progress bar, job counter, and console logs
- Salary normalization into LPA
- Experience normalization
- Duplicate removal
- City standardization
- Skill acronym standardization
- Full SQLite CRUD (Create, Read, Update, Delete)
- Dataset Source Switcher (Scraped Only / All / Sample)
- Dashboard auto-refresh every 30 seconds
- Search, filter, and pagination
- 9 interactive Plotly.js charts
- Pandas and NumPy descriptive statistics
- CSV, Excel (`.xlsx`), and PDF export
- Responsive UI with Dark / Light Mode toggle
- Unified collapsible sidebar across sections
- Unit tests using `unittest`
- One-click Windows launcher (`start_app.bat`)

---

## Tech Stack

- **Frontend:** HTML5, CSS3, Bootstrap 5, Tailwind CSS v3, JavaScript, Plotly.js
- **Backend:** Python, Flask, Gunicorn
- **Database:** SQLite (`jobs.db`)
- **Libraries:** Selenium, BeautifulSoup4, Pandas, NumPy, Matplotlib, openpyxl
- **Tools:** `unittest`, `start_app.bat`, Git, GitHub

---

## Project Architecture

1. **Frontend (Browser):** HTML5, CSS3, Bootstrap 5, Tailwind CSS v3, JavaScript, and Plotly.js handle the UI, collapsible sidebar, dark/light mode, and charts.
2. **Backend (Flask + Gunicorn):** `app.py` serves pages, API routes, background scraping, and file exports.
3. **Scraper (`scraper.py`):** Uses Selenium and BeautifulSoup4 to collect job listings and track live scraping progress.
4. **Database (`database.py` + `jobs.db`):** Stores job records in SQLite, prevents duplicates, separates scraped and sample rows, and handles CRUD actions.
5. **Analysis (`analysis.py`):** Uses Pandas and NumPy to clean data, normalize values, and compute statistics.
6. **Visualization (`visualization.py`):** Builds all 9 interactive Plotly.js charts.

---

## Workflow (Step by Step)

1. Enter job role, city/location, experience, and number of pages.
2. Run the Selenium + BeautifulSoup4 scraper.
3. Watch the live progress bar, job counter, and console logs.
4. Clean and normalize salaries, experience, cities, skills, and remove duplicates.
5. Save the records to SQLite (`jobs.db`).
6. Analyze the selected dataset (Scraped Only / All / Sample) with Pandas and NumPy.
7. View interactive Plotly.js charts and export reports as CSV, Excel, or PDF.

---

## Folder Structure

```text
Naukri-web/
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

## Installation Guide

### Option 1: Quick Start (Windows)

1. Clone or download this repository.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Double-click `start_app.bat`.
4. Open `http://127.0.0.1:5000` in your browser.

### Option 2: Manual Setup

```bash
git clone https://github.com/mohapeaditya9-coder/naukri-job-analyzer.git
cd naukri-job-analyzer
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
python app.py
```

Then open `http://127.0.0.1:5000`.

---

## Requirements

- Python 3.x
- Google Chrome (for live Selenium scraping)
- Python packages listed in `requirements.txt`: Flask, pandas, numpy, beautifulsoup4, selenium, plotly, requests, webdriver-manager, openpyxl, matplotlib, gunicorn

---

## Usage Instructions

Use the collapsible 3-lines menu button on the top-left of any page to open options and switch sections.

- **Home (`/`):** Project overview and quick navigation.
- **Job Search & Scraper (`/search`):** Enter role, location, experience, and pages to scrape live jobs with progress updates and logs.
- **Dashboard (`/dashboard`):** View key metrics, charts, and toggle 30-second auto-refresh.
- **Job Listings (`/jobs`):** Search, filter, and paginate through stored jobs.
- **Analytics & Insights (`/analytics`):** Switch between Scraped Only, All, and Sample datasets; view statistics, ranked tables, and all 9 charts.
- **Database Admin (`/database`):** Add, edit, delete, refresh, or clear job records in SQLite.

---

## Core Modules

- **`app.py`:** Flask routes, APIs, background scraper trigger, and export endpoints.
- **`scraper.py`:** Selenium + BeautifulSoup4 scraper, parsers, and progress tracking.
- **`database.py`:** SQLite schema, indexes, deduplicated inserts, source tracking, and CRUD methods.
- **`analysis.py`:** Pandas and NumPy data cleaning, deduplication, and statistics.
- **`visualization.py`:** Builds 9 Plotly.js chart definitions.
- **`test_app.py`:** Automated `unittest` suite.
- **`start_app.bat`:** One-click Windows launcher.

---

## Data Cleaning Process

- **Salary normalization:** Converts salary text (such as `12-25 Lacs PA`) into numeric `min_salary`, `max_salary`, and `avg_salary` values in LPA.
- **Experience normalization:** Extracts numeric `min_exp` and `max_exp` values from text ranges and `Fresher`.
- **Duplicate removal:** Removes repeated jobs using job URLs and title/company/city keys.
- **City standardization:** Removes work-mode prefixes and merges variations (e.g., `Bangalore` -> `Bengaluru`, `Gurugram` -> `Gurgaon`, `Greater Noida` -> `Noida`).
- **Skill acronym standardization:** Normalizes common names and acronyms (e.g., `AWS`, `GCP`, `SQL`, `AI`, `NLP`, `Machine Learning`, `React.js`, `Node.js`, `PyTorch`, `PostgreSQL`).
- **Source separation:** Keeps real scraped rows separate from sample seed data.

---

## Analytics & Dashboard Features

The app generates 9 interactive Plotly.js charts:

1. IT Job Vacancies by Top Cities
2. Top Hiring Companies
3. Salary Distribution (in LPA)
4. Experience Requirement Split
5. Top In-Demand Technical Skills
6. Work Mode Breakdown (On-site vs. Hybrid vs. Remote)
7. Salary Progression by Experience
8. Role-wise Benchmarks
9. Job Posting Recency Trend

Descriptive statistics calculated with Pandas and NumPy include average, median, minimum, maximum, Q25/Q75 quartiles, standard deviation, and salary disclosure rate.

---

## Database Management Features

- SQLite database (`jobs.db`) with indexed columns for fast lookups.
- Add, view, update, and delete job records directly from the web interface.
- Refresh view and clear or re-seed sample data when needed.
- Switch between Scraped Only, All, and Sample records on analytics.

---

## Export Features

- **CSV export** for spreadsheets and data analysis tools.
- **Excel export (`.xlsx`)** created with Pandas and `openpyxl`.
- **PDF export** for sharing or printing reports.

---

## Testing

Run the unit tests with:

```bash
python test_app.py
```

The test suite checks database CRUD, salary/experience/work-mode parsers, analytics calculations, chart generation, Flask routes, exports, and the full API CRUD lifecycle.

---

## Future Improvements

- Host the Flask backend with persistent storage for continuous online use.
- Add scheduled scraping to track salary changes over time.
- Support additional job portals.
- Add user accounts and saved job lists.

---

## Learning Outcomes

- Building a full-stack web application with Python Flask and SQLite.
- Scraping dynamic websites with Selenium and parsing HTML with BeautifulSoup4.
- Cleaning and analyzing real-world datasets with Pandas and NumPy.
- Creating responsive dashboards with Bootstrap 5, Tailwind CSS v3, and Plotly.js.
- Writing unit tests with `unittest` and preparing Gunicorn deployment configs.

---

## Challenges Faced

- Avoiding duplicate job cards caused by nested HTML elements during scraping.
- Normalizing inconsistent salary strings, multi-city locations, and skill naming.
- Keeping analytics strictly tied to real scraped data instead of sample seed records.
- Moving from Tailwind Play CDN to locally compiled Tailwind CSS v3 and fixing Gunicorn config.

---

## GitHub Topics

`python`, `flask`, `sqlite`, `selenium`, `beautifulsoup4`, `pandas`, `numpy`, `plotly`, `matplotlib`, `openpyxl`, `gunicorn`, `bootstrap5`, `tailwindcss`, `web-scraping`, `data-analysis`, `job-market-analytics`, `salary-trends`, `dashboard`

---

## Contributing

1. Fork the repository.
2. Create a new branch (`git checkout -b feature/my-feature`).
3. Commit your changes (`git commit -m "Add my feature"`).
4. Push the branch (`git push origin feature/my-feature`).
5. Open a Pull Request.

---

## License

This project is licensed under the MIT License.

---

## Author

**Aditya Mohape**
- GitHub: https://github.com/mohapeaditya9-coder
- Repository: https://github.com/mohapeaditya9-coder/naukri-job-analyzer

---

## Acknowledgements

Thanks to Flask, Gunicorn, Selenium, BeautifulSoup4, Pandas, NumPy, Matplotlib, openpyxl, Plotly.js, Bootstrap 5, and Tailwind CSS.
