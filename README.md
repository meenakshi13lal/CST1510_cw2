<div align="center">

# Earthquake Data Tracker

**This application collects and displays recent earthquake data in an interactive dashboard. It can be used by students and analysts who want to explore recent earthquake activity and seismic events.**

[![Python](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/built%20with-Streamlit-ff4b4b.svg)](https://streamlit.io/)

[Demo Video](https://1drv.ms/v/c/00c5a01615123dd2/IQCM3cNQ7V_vTo_ykKvWYKz8Ad-b1OTGFnB6XPrGhtYT2KE?e=m256Rj) 

<img src="docs/screenshot-dashboard.png" alt="Dashboard screenshot" width="800">

</div>

---

## About

The raw data of the recent earthquake events are difficult to read and understand. This app displays the data in neat and formatted tabular way which makes it easier to use and understand. It can be used by students and analysts for tracking data about seismic activities. The data set is from the USGS Earthquake API.

API Link: https://earthquake.usgs.gov/fdsnws/event/1/query

## Features

- **Secure login** – registration and sign-in with bcrypt-hashed passwords
- **SQLite database** – full CRUD using parameterised queries
- **Data page** – filters, metrics and charts built with Streamlit
- **AI chat page** – ask questions about the data using *Groq*
- **External data** – fetched and loaded automatically from *API*

## Tech Stack

| Area | Tools |
|---|---|
| Language | Python 3.11 |
| Web app | Streamlit |
| Database | SQLite |
| Security | bcrypt, Streamlit secrets |
| Data | pandas, requests |
| AI |Groq API |

## Getting Started

**Prerequisites:** Python 3.11+ and Git.

```bash
git clone https://github.com/meenakshi13lal/CST1510_cw2
cd CST1510_cw2
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python fetch_data.py               # download the data
python load_data.py                # load it into the database
streamlit run main.py
```

### Configuration

API keys are stored in `.streamlit/secrets.toml`. **Never commit this file.**

```toml
API_KEY = "your-key-here"
```

## Usage

1. **Register** a new account and **log in**.
2. Open the **Data** page to explore, filter and chart the data.
3. Open the **Dashboard** page to filter data and view charts.
4. Open the **Manage** page to Add, edit or delete records.
5. Open the **Chat AI** page to ask questions about the data.

<img src="docs/screenshot-login.png" alt="Login page" width="400"> <img src="docs/screenshot-chat.png" alt="Chat AI page" width="400">

## Project Structure

```text
CST1510_CW2/
├── main.py              # Streamlit entry point (login / home)
├── pages/
│   ├── 1_Data.py        # Data dashboard and CRUD
│   └── 2_Chat_AI.py     # AI chat assistant
├── app_model/
│   ├── db.py            # Database connection
│   ├── schema.py        # Table definitions
│   ├── users.py         # User registration and login
│   └── records.py       # CRUD functions for records
├── DATA/                # Raw data and SQLite file
├── fetch_data.py        # Downloads data from the source
├── load_data.py         # Cleans data and loads it into SQLite
├── .streamlit/
│   └── secrets.toml     # API keys (not committed)
├── requirements.txt
├── .gitignore
└── README.md
```

## Security

- Passwords are hashed and salted with **bcrypt**; plain-text passwords are never stored.
- All SQL uses **parameterised queries** to prevent SQL injection.
- API keys are kept in `.streamlit/secrets.toml`, which is listed in `.gitignore`.
- Protected pages check `st.session_state` and redirect logged-out users to the login page.

## Deployment (optional)

To deploy on **Streamlit Community Cloud**:

1. Push the repository to GitHub.
2. Create a new app at [share.streamlit.io](https://share.streamlit.io) and select `main.py`.
3. Paste the contents of `secrets.toml` under *Settings → Secrets*.

## Author

**Meenakshi Lal** · M01143395 · [GitHub](https://github.com/meenakshi13lal/CST1510_cw2)
Built for **CST1510**, Middlesex University.

## Acknowledgements

- **Data:** [USGS Earthquake API](https://earthquake.usgs.gov/fdsnws/event/1/query) 
- **Libraries:** [requests](https://docs.python-requests.org/en/latest/index.html),  [Streamlit](https://docs.streamlit.io/), [bcrypt](https://pypi.org/project/bcrypt/), [pandas](https://pandas.pydata.org/)
- **Generative AI:** *ChatGPT was used for debugging some of the codes and for troubleshooting the deployment of the app*
