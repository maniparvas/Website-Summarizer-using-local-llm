# Website Summarizer (Local LLM)

A project that fetches a webpage, extracts readable text, and summarizes it using **Ollama** with **Llama 3.2** running locally—no cloud API calls for summarization.

## Overview

Given a URL, the notebook:

1. Downloads the page HTML with `requests`
2. Parses and cleans content with **BeautifulSoup** (removes scripts, styles, images, etc.)
3. Sends the text to a local **Llama 3.2** model via Ollama’s OpenAI-compatible API
4. Displays a short summary in the notebook as rendered Markdown

Implementation lives in [`week1/day2.ipynb`](week1/day2.ipynb).

## How it works

```
URL → fetch_website_contents() → plain text
     → messages_for() + user prompt
     → ollama.chat.completions.create(model="llama3.2")
     → summarize() / display_summary()
```

### Main functions

| Function | Purpose |
|----------|---------|
| `fetch_website_contents(url)` | GET the page, extract title + body text (truncated to 100,000 chars) |
| `messages_for(website)` | Build chat messages with the summarization prompt |
| `summarize(url)` | Fetch content and return the LLM summary string |
| `display_summary(url)` | Show the summary as formatted Markdown in Jupyter |

### Model

- **Provider:** [Ollama](https://ollama.com/) at `http://localhost:11434`
- **Model:** `llama3.2`
- **Client:** OpenAI Python SDK pointed at Ollama’s API (`base_url="http://localhost:11434/v1"`)

## Prerequisites

- Python 3.10+ (e.g. conda env `llms`)
- [Ollama](https://ollama.com/) installed and running
- Llama 3.2 pulled locally:

  ```bash
  ollama pull llama3.2
  ```

- Verify Ollama is up:

  ```bash
  curl http://localhost:11434
  # Expected: Ollama is running
  ```

### Python packages

```bash
pip install requests beautifulsoup4 openai python-dotenv ipython
```

Early cells in `day2.ipynb` also explore OpenAI API usage; summarization uses **only** the local Ollama client.

## Usage

1. Start Ollama (it usually runs in the background after install).
2. Open `week1/day2.ipynb` in Jupyter or VS Code.
3. Run cells in order through the Ollama setup and `fetch_website_contents` definitions.
4. Summarize a site:

   ```python
   summarize("https://www.theguardian.com/...")
   ```

5. Or render in the notebook:

   ```python
   display_summary("https://example.com")
   ```

## Example prompt

The model is instructed to:

- Provide a short summary of the website
- Summarize any news or announcements if present
