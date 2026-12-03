# Python Telegram Echo Bot

An asynchronous Telegram bot demonstrating command handling, text responses and long polling.

## Requirements

Python 3 compatible with python-telegram-bot 22.8; internet access and a BotFather token.

## Getting started

```bash
git clone https://github.com/MisaghMomeniB/telegram-bot-python.git
cd telegram-bot-python
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
# Create .env with TOKEN=your_bot_token
python bot.py
```

## Features and usage

Send /start to receive a personalized greeting. Send ordinary text to receive You said: followed by the message. The application uses ApplicationBuilder, asynchronous handlers, logging and polling. Stop with Ctrl+C.

## Project structure

bot.py — configuration, handlers and polling; requirements.txt — pinned dependencies; .gitignore — exclusions.

## Limitations and development notes

Never commit the token; rotate it if exposed. Incoming text is logged, so avoid sensitive messages and restrict log access. This is an echo bot, not an AI chatbot; no persistence or webhook deployment is implemented.

## Contributing

Report issues with reproducible steps and submit focused pull requests describing the change and validation performed. Respect existing project licenses and attribution.
