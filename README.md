# Mavestment
Prototype for the the UNO investmentclub

# Investment Decision App

A Django web application for managing investment assets and making group decisions through proposals and voting.

---

## Features

* Search and select assets by ticker (e.g., AAPL, TSLA)
* Create proposals about investments
* Add voting options (buy, sell, hold, etc.)
* Vote on proposals
* View results

---

## Tech Stack

* Python / Django
* HTML + Bootstrap
* SQLite (default)

---

## Setup

```bash
git clone <repo-url>
cd investment-app

python -m venv venv
venv\Scripts\activate   # Windows

pip install -r requirements.txt

python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Go to:
http://127.0.0.1:8000/

---

## Project Structure

* `investments/` → assets and portfolios
* `voting/` → proposals and votes
* `accounts/` → users (planned)

---

## Status

In development – core features being built.

---

## Author

John Winchester
