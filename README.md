# CST1510_CW2
# COVID-19 Data Explorer

A Streamlit web app for exploring global COVID-19 statistics by country. Users register and log in, then search and sort the data, view charts on a dashboard, add, edit and delete records, and ask an AI assistant questions about the dataset. It is built for CST1510 coursework and for anyone who wants a simple, secure data app to explore.

**Data:** [disease.sh COVID-19 countries API](https://disease.sh/v3/covid-19/countries) (about 230 countries and territories: cases, deaths, recovered, active, population, continent, country code).

## Features

- **Secure accounts:** register and log in. Passwords are hashed with bcrypt (salted), never stored as plain text.
- **Protected pages:** logged-out visitors are stopped on every page except Home.
- **Data page:** search any column and sort by any column.
- **Dashboard:** choose a category and a measure, filter by category values, and see metrics and charts update.
- **Manage page:** add, edit and delete rows (with a confirmation tick for delete).
- **Ask AI page:** chat with an AI model about a summary of the data (needs a free API key).
- **SQLite database** with parameterised queries (placeholders) to prevent SQL injection.

## Requirements

- Python 3.10 or newer
- An internet connection for the first data download and for the Ask AI page

## Install

From inside the project folder:

```
python -m venv .venv
```

Activate the virtual environment:

- Windows: `.venv\Scripts\activate`
- macOS / Linux: `source .venv/bin/activate`

Then install the libraries:

```
python -m pip install -r requirements.txt
```

## Run it

```
python fetch_data.py        # download the data from the API into DATA/raw.csv
python load_data.py         # copy it into the SQLite database DATA/app.db
streamlit run main.py       # start the app
```

`DATA/raw.csv` is included, so if the API is unavailable you can skip `fetch_data.py`.

The app opens at <http://localhost:8501>. Open the **Register** tab, create an account (password of 8+ characters), then log in. Use the menu on the left to open **Data**, **Dashboard**, **Manage** and **Ask AI**.

## Ask AI setup (optional)

The Ask AI page needs an API key. Without one it shows instructions and the rest of the app works normally.

1. Get a free key at [console.groq.com](https://console.groq.com) (an OpenAI key also works).
2. Copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml`.
3. Put your key between the quotes:
   ```toml
   AI_API_KEY = "your-key-here"
   ```
4. Restart the app.

`secrets.toml` is listed in `.gitignore` and must never be uploaded. To use OpenAI instead of Groq, change `AI_PROVIDER` at the top of `app_model/ai.py`.

## Project structure

```
CST1510_CW2/
  main.py                 Home page: register, log in, log out
  fetch_data.py           Downloads and cleans the API data -> DATA/raw.csv
  load_data.py            Loads raw.csv into the database
  requirements.txt        Libraries the project needs
  README.md               This file
  pages/
    1_Data.py             Search and sort the data
    2_Dashboard.py        Filters, metrics and charts
    3_Manage.py           Add, edit, delete rows
    4_Ask_AI.py           Chat with an AI about the data
  app_model/
    db.py                 Opens the SQLite connection
    schema.py             Creates the users table
    users.py              Password hashing, register, login, user queries
    records.py            Read, search, add, update, delete data rows
    session.py            Login state (st.session_state) and page protection
    ai.py                 Builds the data summary and calls the AI
  tests/
    test_project.py       Automatic tests (no internet or API key needed)
  DATA/
    raw.csv               Cleaned data from the API
    app.db                SQLite database (created locally, not in Git)
  .streamlit/
    secrets.toml.example  Template for your private key file
```

## Run the tests

From the project folder:

```
python -m pytest
```

The tests use a temporary database and a fake AI client, so they need no internet and no API key. They cover registration and login, wrong passwords, duplicate usernames, hashed passwords, add/update/delete, search, SQL-injection protection on column names, the data summary and the AI helper.

## Security notes

- Passwords are hashed with bcrypt and a random salt; only the hash is stored.
- All database queries use `?` placeholders. Column names are checked against the real table columns before use.
- API keys live in an environment variable or `.streamlit/secrets.toml`, never in the code.
- `.gitignore` excludes `DATA/app.db`, `DATA/users.txt`, `.streamlit/secrets.toml` and `.env`.

## Troubleshooting

| Problem | Fix |
|---|---|
| `ModuleNotFoundError: app_model` | Run commands from inside the project folder |
| `streamlit` is not recognised | Use `python -m streamlit run main.py` |
| Pages say the database has no data | Run `python load_data.py` |
| Ask AI shows key instructions | Add your key to `.streamlit/secrets.toml`, then restart |
| `model not found` on Ask AI | Update the model name in `AI_SETTINGS` in `app_model/ai.py` |
| `401` / authentication error | Check the key has no extra spaces or quotes |

## Acknowledgements

Data from [disease.sh](https://disease.sh). Built with Streamlit, pandas, bcrypt, SQLite and the OpenAI-compatible Groq API.
