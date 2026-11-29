# Contributing to Drawlog

Thanks for your interest in Drawlog. The project is currently a small,
personal-use application; focused fixes and improvements are welcome.

## Development setup

```bash
git clone https://github.com/tpc-pascal/drawlog.git
cd drawlog
python3 -m http.server 8000
```

Open <http://localhost:8000> to try the interface. Node.js is required to run
the game validation tests:

```bash
node --test
```

## Workflow

1. Create a focused branch, such as `feat/short-description` or
   `fix/short-description`.
2. Keep changes small and update tests when behavior changes.
3. Run the tests and JavaScript syntax checks before submitting changes.
4. Describe the motivation and user-visible effect in the pull request.

## Data and commits

Never commit ticket or draw CSV files, credentials, or private ticket records.
This repository is public, and its GitHub Releases and attached assets are
public as well. Keep personal data in a separate private repository or private
storage.

## Repository profiles and exceptions

Selected profiles: Application or service, Automation or CI, Documentation or content.

Exception: Drawlog has no server-side storage and does not publish versioned
releases. Ticket records and imported CSV contents stay in the browser or in
private storage, draw results are refreshed continuously on `main`, and the
changelog documents release-ready changes without introducing release tags.
Safeguards: CI checks run on every push and pull request, personal CSV data is
kept out of the repository and Git history, and Space deployment runs only after
checks pass.
