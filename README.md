# PY-AUTOMATION

Python scripts that automate everyday tasks: pulling tables out of web pages and PDFs, building Excel reports, generating PDFs and Word documents, filling forms, sending messages and email. Part of the repository is my own practice scripts; the rest is course material I worked through.

## My scripts (repository root)

| Script | What it does |
|---|---|
| `multiclipboard.py` | A clipboard manager: save the current clipboard under a key, load a saved clip back, or list them (stored as JSON) |
| `password manager/password_manager.py` | A command-line password manager: add and view account passwords, encrypted with Fernet (`cryptography`) |
| `send_email.py` | Sends an email over SMTP with SSL; asks for the password at run time |
| `weather.py` | Asks for a city and fetches its current weather from the OpenWeatherMap API |
| `quiz-game.py` | A small terminal quiz |
| `practice01.py` | Scratch practice file |

## Course material (`automation-main/`)

Scripts from Frank Andrade's course *Automate Your Life with Python*. Its own README, with links to the course, is in [`automation-main/README.md`](automation-main/README.md).

| Folder | Topic |
|---|---|
| `1.Table Extraction/` | Read tables and CSV files from websites, and extract tables from PDFs |
| `2.Automate The News/` | Scrape news headlines with Selenium, run the browser headless, and schedule the job |
| `3.Excel Report/` | Build a pivot table, add charts, apply formulas, format cells, produce a finished report, and package the script as an executable |
| `4.WhatsApp/` | Send a WhatsApp message with `pywhatkit` |
| `Google Form/` | Generate fake data and fill a form automatically |
| `PDF/` | Generate PDFs and invoices from HTML templates (English and Spanish versions) |
| `Word/` | Fill Word templates from a CSV |
| `Send Emails.py` | Send email with Python |
| `datasets/` | Sample Excel sales data used by the scripts |
| `spanish/` | Spanish versions of the Excel automation scripts |

## Setup

```bash
git clone https://github.com/TanmayAgarwal123/PY-AUTOMATION.git
cd PY-AUTOMATION
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
```

Install what the script you want to run needs. The libraries used across the repository include `pandas`, `openpyxl`, `selenium`, `camelot-py`, `pywhatkit`, `pdfkit`, `jinja2`, `docxtpl`, `faker`, `clipboard`, `requests` and `cryptography`.

```bash
python "automation-main/3.Excel Report/1.make-pivot-table.py"
```

Several scripts read or write files by relative path, so run them from the folder they live in. The Selenium scripts need a matching browser driver.

## Notes

- Scripts that send messages or email need your own account details. Keep credentials out of the code and out of version control.
- Use the web-automation scripts in line with the terms of the sites they touch.

## Credits

The contents of `automation-main/` are by Frank Andrade and are included here for learning.
