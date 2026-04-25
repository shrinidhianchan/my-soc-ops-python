# Project Guidelines

## Development Checklist
- [ ] Lint: `uv run ruff check .`
- [ ] Test: `uv run pytest`
- [ ] Build: `uv sync`

## Code Style
- Python with Ruff linting/formatting and type hints
- See `app/main.py` and `app/game_logic.py` for examples

## Architecture
- FastAPI backend with HTMX frontend (no full JS framework)
- Core logic in `app/game_logic.py`, API in `app/main.py`
- Assets in `app/static/`, templates in `app/templates/`
- Use HTMX for interactions; avoid VS Code Simple Browser—use `$BROWSER http://localhost:8000`