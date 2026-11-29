# Contributing to DroidSentry

Thanks for your interest in improving DroidSentry! 🛡️

## Getting Started

1. Fork the repository and create a feature branch: `git checkout -b feat/my-change`
2. Follow the setup in [`docs/10_Development_Guide.md`](docs/10_Development_Guide.md)
3. Run the backend checks before committing:
   ```bash
   python manage.py check
   python -m pytest
   ```

## Commit Messages

This project uses conventional commits, e.g.:
- `feat(analyzers): add new DEX heuristic`
- `fix(reports): correct PDF pagination`
- `docs: update architecture diagram`

## Pull Requests

- Keep PRs focused and small.
- Describe the change and link related issues.
- Never commit real secrets, APKs, or evidence files.
- 
