# Contributing to DocuMind

Thanks for helping improve DocuMind.

## Local setup

1. Copy `.env.example` to `.env` and add your own local values. Never commit real API keys or database credentials.
2. Install dependencies: `pip install -r requirements.txt`
3. Run the API or Docker Compose setup described in the README.

## Tests

```bash
python -m pytest -q
```

Tests should not require a real Gemini API key or a production database.

## Pull requests

- Fork the repository and create a focused branch.
- Keep changes small and explain the problem, change, and test result.
- Add or update tests when behaviour changes.
- Update the README when setup, API behaviour, or limitations change.
- Never commit `.env`, uploaded documents, generated data, or secrets.

## Issues

Include the endpoint or workflow involved, steps to reproduce, expected behaviour, actual behaviour, and relevant logs with secrets removed.
