# Soc Ops Guidelines

## Mandatory Development Checklist

Before committing or deploying:
- [ ] Lint: `uv run ruff check .`
- [ ] Test: `uv run pytest`
- [ ] Install: `uv sync` (if dependencies changed)

## Code Style & Architecture

- **Python**: ruff rules (E,F,I,N,W), type hints, functional patterns (e.g., `model_copy()`). See `app/game_logic.py`.
- **Frontend**: Tailwind utilities, HTMX for interactions, Jinja2 templates. See `app/templates/base.html`.
- **Backend**: FastAPI async endpoints, session-based state with `itsdangerous`.
- **Game Logic**: Pure functions in `game_logic.py`, data in `data.py`, service in `game_service.py`.

## Conventions

- **Browser**: Never use Simple Browser—HTMX needs full browser. Use `open http://localhost:8000`.
- **Testing**: Write pytest tests for new features. Follow async patterns in `tests/`.
- **Structure**: App logic in `app/`, templates in `app/templates/`, static in `app/static/`.

See `workshop/` for lab guides and `docs/` for documentation.
