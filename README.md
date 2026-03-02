# 🚀 Social Media Marketer — AI-Powered Marketing Crew

An automated social media marketing agency built with **CrewAI** and **Groq LLM**. Give it a topic and it generates a complete, platform-optimized social media content package — automatically.

---

## 📌 What It Does

This project runs a crew of 3 specialized AI agents that work sequentially to produce a full social media marketing campaign:

| Agent | Role | Output |
|-------|------|--------|
| 🔍 Trend Analyst | Researches current trends across all platforms | `trend_analysis.md` |
| ✍️ Content Creator | Creates platform-specific posts | `social_media_posts.md` |
| 📈 Engagement Optimizer | Refines posts, adds CTAs, posting schedule | `optimized_social_media_posts.md` |

---

## 🗂️ Project Structure

```
social_media_marketer/
├── knowledge/
│   └── user_preference.txt        # User preferences for content style
├── src/social_media_marketer/
│   ├── config/
│   │   ├── agents.yaml            # Agent roles, goals, and backstories
│   │   └── tasks.yaml             # Task descriptions and expected outputs
│   ├── tools/
│   │   └── custom_tool.py         # Template for adding custom tools
│   ├── crew.py                    # Crew setup and agent/task wiring
│   └── main.py                    # Entry point — set your topic here
├── .env                           # API keys (never push to Git!)
├── .gitignore
├── pyproject.toml
└── uv.lock
```

---

## ⚙️ Setup & Installation

### Prerequisites
- Python 3.12+
- [uv](https://astral.sh/uv) package manager
- A free [Groq API key](https://console.groq.com/keys)

### 1. Install CrewAI
```bash
uv tool install crewai
```

### 2. Create your `.env` file
In the project root (next to `pyproject.toml`), create a `.env` file:
```env
GROQ_API_KEY=gsk_your_key_here
MODEL=groq/llama-3.1-8b-instant
```

### 3. Run the crew
```bash
crewai run
```

---

## 🎯 Changing the Topic

Open `src/social_media_marketer/main.py` and update the inputs:

```python
inputs = {
    'topic': 'Fitness Equipment',   # Change this to any niche
    'current_year': '2026'
}
```

The entire crew will automatically adapt to the new topic — no other changes needed.

---

## 🤖 Agent Pipeline

```
Input: {topic}
       ↓
[Trend Analyst] → trend_analysis.md
       ↓
[Content Creator] → social_media_posts.md
       ↓
[Engagement Optimizer] → optimized_social_media_posts.md
```

Each agent passes its output as context to the next — building on previous results.

---

## 📱 Platforms Covered

- **Instagram** — visual posts with captions, hashtags, image/video descriptions
- **Twitter/X** — concise posts with trending hashtags
- **LinkedIn** — professional thought leadership content
- **Facebook** — detailed posts with conversation starters
- **TikTok** — short-form video concepts with hooks

---

## 🛠️ Adding Real Data (Optional)

Currently agents use LLM knowledge only. To add real-time web data:

```python
# In crew.py
from crewai_tools import SerperDevTool

search_tool = SerperDevTool()

@agent
def trend_analyst(self) -> Agent:
    return Agent(
        config=self.agents_config['trend_analyst'],
        tools=[search_tool],
        llm=self.llm
    )
```

Add to `.env`:
```env
SERPER_API_KEY=your_key_here
```

Get a free key at [serper.dev](https://serper.dev) (2,500 free searches).

---

## ⚠️ Known Limitations

- **Rate limits** — Groq free tier has a 6,000 tokens/minute limit. If the 3rd agent fails, wait 1-2 minutes and retry.
- **Dummy data** — Without real tools, hashtag numbers and metrics are LLM-generated estimates.

---

## 🔐 Security

Never commit your `.env` file. It's already listed in `.gitignore`, but double-check:

```
.env
.venv/
__pycache__/
```

---

## 📦 Tech Stack

- [CrewAI](https://crewai.com) — Multi-agent orchestration framework
- [Groq](https://groq.com) — Fast, free LLM inference
- [LiteLLM](https://litellm.ai) — LLM provider abstraction
- [uv](https://astral.sh/uv) — Fast Python package manager
- `llama-3.1-8b-instant` — Default model (fast, free tier friendly)
