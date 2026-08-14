# AI Agent — Clean Loop

A command-line AI agent built with [Groq](https://groq.com/)'s LLM API, using **function/tool calling** in a genuine multi-step agentic loop — not just one tool call and done, but up to 5 rounds of "think, act, observe" before it has to give you a final answer.

## What makes this version different

This is a rewrite of a simpler two-call pattern (ask → maybe call one tool → answer) into an actual loop. The model can call a tool, look at the result, decide it needs *another* tool, call that, and so on — up to 5 steps — before producing its final response. This is closer to how real agentic systems (like coding assistants) actually work: the model isn't limited to "one lookup then answer," it can chain reasoning across multiple actions.

- **`web_search`** — searches the web (via DuckDuckGo) for current or unknown information.
- **`check_weather`** — looks up current conditions and temperature for a named city (via WeatherAPI).
- **`read_memory`** — reads saved user preferences and the last 3 conversation logs for context.
- **`update_preferences`** — appends a new fact/preference about the user to a memory file.

Every exchange is saved to disk as a timestamped Markdown file, so future conversations can be recalled via `read_memory`.

## How the loop works

1. Your message is sent to Groq, running `openai/gpt-oss-120b` (an open-weight model hosted on Groq's fast inference hardware — note this is a different model than Groq's own Llama-based models).
2. If the model requests a tool, the agent runs it locally and appends the result as a `"tool"` message — then loops back to step 1 with the updated conversation, *without* asking for a final answer yet.
3. This repeats for up to 5 steps. If the model stops requesting tools and just returns text, the loop ends immediately and that text is the answer.
4. If it's still calling tools after 5 steps, the agent gives up gracefully with a fallback message rather than looping forever.

```
step 1: user asks → model calls tool A → tool A runs → result appended
step 2: model sees tool A's result → calls tool B → tool B runs → result appended
step 3: model sees both results → writes final answer → loop exits
```

## Project structure

```
.
├── clean_loop.py         # Agent logic: memory, tools, and the multi-step loop
├── requirements.txt        # Python dependencies
├── .env.example              # Template for your API keys
└── vault/                      # Created automatically — stores memory & conversation logs
    ├── user/
    │   └── preferences.md
    └── conversations/
        └── YYYY-MM-DD_HH-MM-SS.md
```

## Requirements

- Python 3.9+
- A free [Groq API key](https://console.groq.com/keys)
- Optional: a free [WeatherAPI key](https://www.weatherapi.com/) for `check_weather`

## Installation

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
pip install -r requirements.txt
cp .env.example .env
```

Open `.env` and fill in your keys:

```
GROQ_API_KEY=your_groq_key_here
WEATHER_API_KEY=your_weatherapi_key_here
```

`WEATHER_API_KEY` is optional — every other tool works without it.

## Usage

```bash
python clean_loop.py
```

```
AI Agent Ready (type 'exit' to quit)

You: what's the weather in Bengaluru and any recent tech news?
Thinking... (step 1)
⚙️ Tool: check_weather
Thinking... (step 2)
⚙️ Tool: web_search
Thinking... (step 3)
AI: It's currently sunny in Bengaluru at 27°C. On the tech front, a few
recent stories are trending around...

You: exit
```

## Notes & limitations

- **Only one tool call per step** — even though the loop runs multiple steps, each individual model response is still limited to `tool_calls[0]`. If the model requests multiple tools in a single response, only the first is executed; the rest are silently dropped. This is a good next thing to fix if you extend the project.
- Web search results come from DuckDuckGo via `ddgs`, capped at 3 results per query.
- Weather data comes from WeatherAPI's free tier; ambiguous or misspelled city names may return unexpected results.
- Memory is simple file-based storage (Markdown files), not a vector database — retrieval is limited to saved preferences plus the last 3 conversation logs.
- `vault/` is created automatically on first run and is git-ignored by default since it contains personal conversation data.

