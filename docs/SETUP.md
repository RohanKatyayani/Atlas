# Development setup

Last updated 25 December 2026.

Everything here is free. Steps marked **(Phase 1)** depend on scripts that arrive in Phase 1.

## 1. Tools

| Tool | Why | Install |
| --- | --- | --- |
| Python 3.12 | Runtime | Installed by uv in step 2 |
| [uv](https://docs.astral.sh/uv/) | Python versions, dependencies, running commands | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| Git | Version control | Usually already installed |
| Docker Desktop | Running the full stack later | [docker.com](https://www.docker.com/products/docker-desktop/) |
| Ollama (optional) | Local fallback model | [ollama.com](https://ollama.com), then `ollama pull llama3.1` |

## 2. Clone and check the project runs

```bash
git clone https://github.com/RohanKatyayani/atlas.git
cd atlas
uv python install 3.12
uv sync
uv run ruff check .
uv run pytest -q
```

All checks should pass. These are the same checks CI runs on every push.

Optional but recommended: install the pre-commit hooks, which format code and block
committed secrets.

```bash
uv tool install pre-commit
pre-commit install
```

## 3. Make your commits count on GitHub

GitHub only links a commit to your profile when its author email is on your account. Use
your GitHub noreply address (find it under GitHub, Settings, Emails):

```bash
git config --global user.name "Your Name"
git config --global user.email "ID+username@users.noreply.github.com"
```

## 4. Environment file

```bash
cp .env.example .env
```

Fill in `.env`. It is git-ignored and must never be committed.

| Key | Where to get it |
| --- | --- |
| `GOOGLE_API_KEY` | Google AI Studio, Get API key (free tier) |
| `GROQ_API_KEY` | console.groq.com, API Keys (free tier) |
| `ATLAS_PRIMARY_MODEL` | Check AI Studio for the current free-tier Gemini models |
| `ATLAS_ALLOWED_RECIPIENT_DOMAIN` | The domain of your demo account |

## 5. Demo Google account and OAuth

Atlas never touches a real inbox (see [ADR 0006](adr/0006-demo-account-with-fictional-data.md)).

1. Create a new Google account used only for Atlas.
2. In the Google Cloud console, signed in as that account, create a project named `atlas`.
3. Enable the **Gmail API** and the **Google Calendar API**.
4. Configure the OAuth consent screen: user type External, publishing status Testing, and add
   the demo account as a test user.
5. Create an OAuth client ID of type **Desktop app** and download it as
   `secrets/credentials.json`.
6. **(Phase 1)** Run `uv run python scripts/auth_google.py` once to create
   `secrets/token.json`.
7. **(Phase 1)** Run `uv run python scripts/seed_dummy_account.py` to fill the account with
   fictional mail and meetings.

In Testing status, Google refresh tokens expire after 7 days. When Atlas reports
`AUTH_EXPIRED`, run step 6 again.

## 6. Working with Claude Code

`CLAUDE.md` in the repo root sets the rules: plan first, small steps, every line explained,
and a checkpoint at the end of each phase. Start each session by asking Claude Code to read
`docs/LLD.md` and pick up the next unchecked item in the roadmap.
