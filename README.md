# 🎯 Soc Ops

[![Python](https://img.shields.io/badge/Python-3.13+-blue.svg)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-green.svg)](https://fastapi.tiangolo.com)
[![HTMX](https://img.shields.io/badge/HTMX-1.9+-orange.svg)](https://htmx.org)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Break the ice at your next in-person mixer!** Soc Ops is a fun, interactive Social Bingo game where players find people who match quirky questions and compete to get 5 in a row. Perfect for conferences, meetups, and team-building events.

![Game Screenshot](docs/screenshot.png)

## ✨ Features

- 🎲 **Dynamic Bingo Boards**: Unique questions shuffled for each game
- 👥 **Social Interaction**: Encourages conversations and connections
- 📱 **Responsive Design**: Works great on desktop and mobile
- ⚡ **Real-time Updates**: Powered by HTMX for instant interactions
- 🏆 **Bingo Detection**: Automatic win detection for rows, columns, and diagonals
- 🎨 **Modern UI**: Clean, accessible interface with smooth animations

## 🚀 Quick Start

Get up and running in minutes:

```bash
# Install dependencies
uv sync

# Run tests
uv run pytest

# Start the development server
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# Open in browser
$BROWSER http://localhost:8000
```

## 🎮 How to Play

1. **Start a Game**: Click "Start New Game" to generate your bingo board
2. **Find Matches**: Talk to people and find someone who matches each question
3. **Mark Squares**: Click squares when you find a match
4. **Get Bingo**: First to 5 in a row (horizontal, vertical, or diagonal) wins!
5. **Celebrate**: Share your bingo moment with the group

## 🛠️ Tech Stack

- **Backend**: FastAPI (Python async web framework)
- **Frontend**: HTMX (for dynamic interactions without JavaScript)
- **Styling**: Custom CSS with responsive design
- **Testing**: Pytest with comprehensive test coverage
- **Package Management**: uv (fast Python package installer)

## 📚 Lab Guide

This project serves as a hands-on workshop for learning modern web development with AI assistance:

| Part | Title | Focus |
|------|-------|-------|
| [**00**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview) | Overview & Checklist | Project setup and goals |
| [**01**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=01-setup) | Setup & Context Engineering | Development environment |
| [**02**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=02-design) | Design-First Frontend | UI/UX design principles |
| [**03**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=03-quiz-master) | Custom Quiz Master | AI-powered content generation |
| [**04**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=04-multi-agent) | Multi-Agent Development | Advanced AI collaboration |

> 📝 Lab guides are also available in the [`workshop/`](workshop/) folder for offline reading.

## 🌍 Languages

- [English](README.md)
- [Español](README.es.md)
- [Português (BR)](README.pt_BR.md)

## 🤝 Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**Ready to break the ice?** Start your Soc Ops game now! 🎉
