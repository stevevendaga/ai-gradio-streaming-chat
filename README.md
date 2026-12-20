# Streaming AI chat with conversation history

A Gradio callback rebuilds the message list on each turn and streams an accumulating Markdown response.

[Read the notebook](main.ipynb)

## Try it

Introduce yourself as Ada and ask for your name in the next turn. Start a fresh session and repeat the question.

## Setup

Copy `.env.example` to `.env` and fill in OPENAI_API_KEY. Keep this file local.

Use an activated Python 3.11 virtual environment in the repository root. Run the cells in order.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab main.ipynb
```

OpenAI requests may incur charges. Use non-sensitive inputs and check model access before running.
