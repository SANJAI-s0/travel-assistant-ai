# Travel Assistant AI

An intelligent Travel Assistant built with LangChain that provides real-time weather forecasts and top tourist attractions for any destination.

## Features

- Current weather + 3-day forecast via WeatherAPI.com
- Top tourist attractions via DuckDuckGo search
- Powered by Google Gemini LLM with LangChain tool-calling agent

## Architecture

```
User Input (destination)
        │
        ▼
  AgentExecutor (LangChain)
        │
        ├──► get_weather tool  ──► WeatherAPI.com
        │
        └──► search_attractions tool ──► DuckDuckGo
        │
        ▼
  Gemini LLM synthesizes results
        │
        ▼
  Clean travel summary printed to user
```

## Setup

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Configure API keys

Copy `.env.example` to `.env` and fill in your keys:

```bash
cp .env.example .env
```

| Key | Where to get it |
|---|---|
| `GEMINI_API_KEY` | https://aistudio.google.com/ |
| `WEATHER_API_KEY` | https://www.weatherapi.com/ (free tier) |

### 3. Run

```bash
python travel_assistant.py
```

## Usage

```
Enter your travel destination: Tokyo

Weather in Tokyo, Japan:
  Current: 18°C, Partly cloudy ...

Top Attractions:
  - Senso-ji Temple
  - Shibuya Crossing
  ...
```

Type `quit` or `exit` to stop.

## Project Structure

```
Travel_Assistant_AI/
├── travel_assistant.py   # Main agent script
├── report.md             # Explanation of LLM reasoning and code flow
├── requirements.txt      # Python dependencies
├── .env                  # API keys (not committed)
└── .env.example          # API keys template
```
