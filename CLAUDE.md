# CLAUDE.md - AI Assistant Guide

This document provides guidance for AI assistants working with this codebase.

## Project Overview

**Hello Flask** is a minimal Flask web application demonstrating Python web development basics. It serves as a simple starting point for Flask projects.

## Codebase Structure

```
hello-flask/
├── app.py              # Main Flask application with routes
├── requirements.txt    # Python dependencies
├── README.md           # User documentation
├── .gitignore          # Git ignore rules
└── CLAUDE.md           # This file (AI assistant guide)
```

## Key Files

- **app.py**: Contains the Flask application instance and all route definitions. Currently has a single route (`/`) returning a greeting message.
- **requirements.txt**: Lists project dependencies (currently only `flask`).

## Development Setup

```bash
# Create virtual environment
python3 -m venv .venv

# Activate virtual environment
source .venv/bin/activate  # macOS/Linux
.venv\Scripts\activate     # Windows

# Install dependencies
pip install -r requirements.txt

# Run the development server
flask run --debug
# OR
python app.py
```

The application runs on `http://localhost:5000` by default.

## Code Conventions

### Python Style
- Follow PEP 8 style guidelines
- Use descriptive function names for route handlers
- Keep route handlers concise and focused

### Flask Patterns
- Application instance named `app`
- Debug mode enabled via `flask run --debug` or `app.run(debug=True)`
- Routes defined using `@app.route()` decorator

### Project Structure
- Single-file application (appropriate for small projects)
- Dependencies listed in `requirements.txt` without version pinning for flexibility

## Common Tasks

### Adding a New Route
```python
@app.route('/new-path')
def new_handler():
    return 'Response content'
```

### Adding a New Dependency
1. Add package name to `requirements.txt`
2. Run `pip install -r requirements.txt`

## Testing

Currently no test suite is configured. When adding tests:
- Use `pytest` as the testing framework
- Create a `tests/` directory
- Name test files with `test_` prefix

## Git Workflow

- Main development happens on the main branch
- Feature branches use the pattern `feature/<description>`
- Commit messages should be clear and descriptive
- Keep commits focused and atomic

## Environment

- Python 3.x required
- Virtual environment usage recommended (`.venv/` is gitignored)
- IDE settings (`.vscode/`, `.idea/`) are gitignored

## Notes for AI Assistants

1. This is a minimal starter project - keep changes simple and focused
2. When modifying `app.py`, maintain the existing code style
3. Always update `requirements.txt` when adding new dependencies
4. Test changes by running the Flask development server
5. The application currently has no database or external service dependencies
