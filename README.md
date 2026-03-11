# 🏛️ Django EPFO Detail Scraper

A Django-based web scraping tool that fetches employee provident fund (EPF) details from the **EPFO (Employees' Provident Fund Organisation)** portal. Automates the retrieval of PF balance, passbook, and account details.

## 🚀 Features

- Scrape EPF account details using UAN number
- Fetch PF balance and passbook entries
- Django-powered backend for request handling
- Clean data output

## 🛠️ Tech Stack

- **Backend:** Python, Django
- **Scraping:** Requests, BeautifulSoup / Selenium
- **Database:** SQLite

## 📁 Project Structure

```
django-epfo-scraper/
├── scraper/               # Core scraping logic & views
├── templates/             # HTML templates
├── manage.py
├── requirements.txt
└── .gitignore
```

## ⚙️ Installation & Setup

```bash
# 1. Clone the repo
git clone https://github.com/Anandh2002/django-epfo-scraper.git
cd django-epfo-scraper

# 2. Create and activate virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Mac/Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run migrations
python manage.py migrate

# 5. Run the server
python manage.py runserver
```

Visit `http://127.0.0.1:8000` in your browser.

## ⚠️ Disclaimer

This tool is intended for **personal/educational use only**. Use responsibly and in accordance with EPFO's terms of service. Do not use for scraping data without proper authorization.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
