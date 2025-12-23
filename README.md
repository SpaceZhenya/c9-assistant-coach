# Assistant Coach: Micro-to-Macro Esports Analyzer

Assistant Coach is a data-driven tool for League of Legends / VALORANT coaches that connects **micro** player actions and mistakes to **macro** strategic outcomes. It is built for the Sky's the Limit – Cloud9 x JetBrains Hackathon, using GRID esports data.

## Overview

Given historical match data from GRID, the app:
- Tracks recurring individual mistakes and patterns (positioning, utility usage, deaths, etc.)
- Links those events to macro consequences (lost rounds, objective control, tempo swings)
- Surfaces actionable insights and suggestions for coaches and players

Coaches can quickly answer questions like:
- "Which player's early deaths most often lead to lost rounds?"
- "On which maps/comps are our site hits consistently too slow?"
- "Which recurring mistakes cost us the most win probability over a series?"

## Features

- Per-player error detection and clustering (micro layer)
- Team-level impact metrics (rounds lost, objectives lost, economy swings)
- Timeline and heatmap visualizations of key mistakes
- Filter by map, side, opponent, patch, and comp
- Exportable session reports for VOD review

## Tech Stack

- **Backend**: Python / FastAPI
- **Data**: GRID esports API (GraphQL) for LoL / VALORANT match data
- **Frontend**: React / Web-based dashboard
- **Storage**: PostgreSQL / SQLite for processed metrics
- **Deployment**: Docker-ready

## Architecture

### 1. Ingestion Layer
Fetches match, round, and event data from GRID via GraphQL. Normalizes and stores data in a local database.

### 2. Analysis Layer
Extracts micro events per player (deaths, missed utilities, bad trades, etc.). Groups and scores mistakes using pattern matching. Aggregates impact on macro outcomes (round win rate, map results, economy).

### 3. API Layer
Exposes endpoints such as:
- `/players/{id}/mistakes`
- `/teams/{id}/macro-impact`
- `/matches/{id}/timeline`

### 4. Frontend / UI
Dashboards for:
- Player mistake summaries
- Team macro impact views
- Match timeline and filters
- Designed for quick use during review sessions

## Getting Started

### Prerequisites

- Python 3.11+
- Node.js 18+ (for frontend)
- Git
- A GRID API key and credentials
- Docker (optional)

### Setup

```bash
# Clone the repository
git clone https://github.com/SpaceZhenya/c9-assistant-coach.git
cd c9-assistant-coach

# Backend setup
cd backend
python -m venv venv
source venv/bin/activate  # or `venv\\Scripts\\activate` on Windows
pip install -r requirements.txt
cp .env.example .env       # Fill in GRID API key and settings

# Frontend setup
cd ../frontend
npm install
```

### Running Locally

```bash
# Terminal 1: Backend
cd backend
source venv/bin/activate
uvicorn app.main:app --reload

# Terminal 2: Frontend
cd frontend
npm run dev
```

The app should be available at:
- **Frontend**: `http://localhost:3000`
- **API**: `http://localhost:8000`

## GRID Data Usage

This project uses GRID's esports data to retrieve:
- Match and series information
- Round / game states and player events
- Drafts / comps and map information (where available)

You must configure your GRID credentials according to the hackathon Quickstart documentation and terms of use.

## Hackathon Notes

- Built for the **Category 1 – Assistant Coach powered by Data Science and AI** track of the Cloud9 x JetBrains hackathon.
- The repository is **public** and licensed under an OSI-approved open-source license, as required by the event.
- All non-code assets (images, fonts, sounds) are either created by the team, licensed appropriately, or open source.

## Project Structure

```
c9-assistant-coach/
├── backend/              # FastAPI backend
│   ├── app/
│   │   ├── main.py      # App entry point
│   │   ├── models.py    # Data models
│   │   └── routes.py    # API endpoints
│   ├── requirements.txt
│   └── .env.example
├── frontend/            # React web UI
│   ├── src/
│   ├── public/
│   └── package.json
├── notebooks/           # Jupyter notebooks for analysis
├── docs/                # Documentation & diagrams
├── README.md
└── LICENSE
```

## Contributing

Contributions are welcome! Please feel free to open issues and pull requests. For significant changes, please open an issue first to discuss what you would like to change.

## License

This project is licensed under the [MIT License](./LICENSE).

## Contact & Support

For questions or support, please open an issue on this repository or contact the team through the Cloud9 x JetBrains hackathon channels.
