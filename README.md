# Ace

**A minimalistic Discord bot built with Python.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Discord](https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white)
![Status](https://img.shields.io/badge/Status-In%20Development-orange?style=flat-square)

## Overview

Ace is a Python-based Discord bot designed with simplicity, modularity and extensibility in mind.

Ace-rewrite is a rewritten implementation of Ace, focusing on a cleaner codebase, separation of responsibilities and a maintainable foundation for future features.

## Features

- Minimalistic bot architecture.
- Modular Python package structure.
- Dedicated bot initialisation and execution.
- Separation of core bot logic from the application entry point.
- Extensible foundation for additional Discord functionality.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Discord API | Discord platform integration |
| Git & GitHub | Version control |

## Project Structure

```text
Ace-rewrite/
├── AceS/
│   ├── core/
│   │   ├── __init__.py
│   │   └── bot.py
│   │
│   ├── database/
│   │   ├── __init__.py
│   │   └── main.py
│   │
│   ├── extensions/
│   │   ├── admin.py
│   │   ├── apis.py
│   │   ├── events.py
│   │   ├── general.py
│   │   ├── messages.py
│   │   └── users.py
│   │
│   ├── __init__.py
│   ├── ext.py
│   └── settings.py
│
├── .gitignore
├── README.md
└── main.py
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Samarthh2601/Ace-rewrite.git
cd Ace-rewrite
```

### 2. Create a virtual environment

```bash
python3 -m venv venv
```

Activate the virtual environment.

**macOS / Linux**

```bash
source venv/bin/activate
```

**Windows**

```bash
venv\Scripts\activate
```

### 3. Configure the bot

- Create an application through the [Discord Developer Portal](https://discord.com/developers/applications).
- Create a bot and configure the required permissions.
- Install the dependencies required by the bot.
- Configure your Discord bot token.

Never expose or commit your bot token to version control.

### 4. Run the bot

```bash
python main.py
```

## Architecture

Ace encapsulates its core functionality within the `AceBot` class, keeping the application entry point concise and independent of the underlying implementation.

```python
from AceS import AceBot

bot = AceBot()
bot.run()
```

This structure provides a foundation for extending bot functionality without introducing unnecessary complexity into the main application.

## Roadmap

- [ ] Expand command functionality.
- [ ] Add server moderation utilities.
- [ ] Improve error handling and logging.
- [ ] Introduce configurable server preferences.
- [ ] Add automated testing.
- [ ] Improve documentation and deployment support.

## Contributing

Suggestions, bug reports and improvements are welcome. Feel free to open an issue or submit a pull request.

## Author

**Samarth Dhir**

[GitHub Profile](https://github.com/Samarthh2601)

---

