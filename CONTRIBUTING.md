# Contributing to DocuMind

Thanks for helping improve DocuMind.

## Local setup

1. Copy `.env.example` to `.env` and add your own local values.
2. Install dependencies: `pip install -r requirements.txt`
3. Run the API or Docker Compose setup described in the README.

## Tests

Run:

```bash
python -m pytest -q
```

Tests should not require a real Gemini API key or a production database.

## Pull requests

- Fork the repository and create a focused branch.
- Keep changes small and explain the problem, change, and test result.
- Add or update tests when behaviour changes.
- Update the README when setup, behaviour, or limitations change.
- Never commit `.env` files, API keys, passwords, private data, or generated outputs.

## Issues

Include steps to reproduce, expected behaviour, actual behaviour, and relevant logs with secrets removed.
