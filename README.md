# AI_INFUSED_1

## Overview

`AI_INFUSED_1` is a small AI demo project built around:
- a website summarizer using OpenAI chat completion APIs
- an LLM battle arena comparing OpenAI and Groq models

The project shows how to fetch webpage text, clean it, and then summarize the content with an AI model. It also includes a second demo that sends the same prompt to two different chat models for comparison.

## Key files

- `app.py`: Gradio web interface for the website summarizer
- `Scraper.py`: Fetches and cleans website text from a URL
- `summarizer.py`: Sends website content to the OpenAI chat API and returns a summary
- `arena_app.py`: Gradio UI for comparing two LLM responses side-by-side
- `arena.py`: Core battle logic for the arena demo
- `groq_call.py`: Example of calling Groq's OpenAI-compatible API

## How it works

### Website summarizer flow

1. User enters a website URL in `app.py`
2. `Scraper.py` fetches the URL and extracts page text
3. `summarizer.py` sends the cleaned content to the OpenAI chat API
4. The model returns a friendly summary in Markdown
5. Gradio displays the summary to the user

### LLM arena flow

1. User types a prompt in `arena_app.py`
2. The app sends the prompt to both OpenAI and Groq clients
3. Each model responds with its answer
4. Results appear side-by-side for comparison
5. Users can vote for a preferred answer

## Setup

1. Install Python dependencies:
   ```bash
   pip install gradio openai python-dotenv requests beautifulsoup4
   ```

2. Create a `.env` file in the project root with:
   ```env
   OPENAI_API_KEY=your_openai_api_key
   GROQ_API_KEY=your_groq_api_key  # optional, only needed for Groq examples
   ```

3. Run the summarizer app:
   ```bash
   python app.py
   ```

4. Run the arena app:
   ```bash
   python arena_app.py
   ```

## Flow Chart

```mermaid
flowchart TD
    A[User opens app] --> B{Choose demo}
    B --> |Summarizer| C[Enter website URL]
    C --> D[Scraper.py fetches page]
    D --> E[Clean HTML and extract text]
    E --> F[summarizer.py sends text to OpenAI]
    F --> G[Receive AI summary]
    G --> H[Gradio displays summary]
    B --> |LLM Arena| I[Enter prompt]
    I --> J[Send prompt to OpenAI and Groq clients]
    J --> K[Receive both model answers]
    K --> L[Display side-by-side results]
    L --> M[User votes for winner]
```

## Notes

- `Scraper.py` removes scripts, styles, navigation, and other non-content tags before summarization.
- `groq_call.py` demonstrates how to use the same OpenAI-compatible interface with the Groq API.
- `arena_app.py` is a fun way to compare model responses and get feedback from users.

## Project goal

This repository is designed as an AI-infused utility/demo to explore web content summarization and compare large language model outputs in an interactive UI.
