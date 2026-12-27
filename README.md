# leetcode-coach

A personal LeetCode coach: it remembers what you solved and *how*, tells you when to solve it
again, finds your own past solutions by technique, and plans each day around your weak patterns.

Solving 20–30 problems a week leaks. Nothing records which patterns are strong, nothing notices a
problem that was solved without learning what it teaches, and nothing brings it back before it is
forgotten. The coach does all three, and it measures the AI it relies on instead of trusting it.

**Stack:** Python 3.12, FastAPI, Pydantic, SQLite (raw SQL, no ORM), NumPy, sentence-transformers
(local embeddings), Claude API / OpenRouter (structured outputs), vanilla JavaScript (no build
step), uv, pytest, Playwright, Ruff.

![Home page: progress, reviews due and per-pattern mastery](docs/images/home.png)

## How it works

```mermaid
flowchart LR
    solve([Solve pasted<br/>in the browser]) --> db[(SQLite:<br/>every solve)]
    db -- "code" --> ai[AI: tags the pattern,<br/>reviews on request]
    ai -- "tags, review" --> db
    db --> plan[Daily Plan]
    db --> mastery[Mastery per pattern]
    db --> similar[Similar past solves]
```

- **Tagging:** the AI names the approach your code used and the one the problem teaches. If they
  don't match, the problem comes back for practice.
- **Scheduling:** spaced repetition (SM-2) brings each problem back at growing intervals, and
  sooner after a failure or a review that finds a bug.
- **Mastery:** each pattern has a score from 1 to 5, built from how your solves went and what their
  reviews found. Low scores decide which new problems you get.
- **Without the AI:** a solve is saved before the AI is called, so it is never lost.
  `coach enrich` tags it later.

The design in depth: [docs/DESIGN.md](docs/DESIGN.md), with a page each for the
[database](docs/database.md), [practice history](docs/history.md), [logic](docs/logic.md),
[language model](docs/llm.md), [search](docs/search.md), [web](docs/web.md),
[tests](docs/testing.md) and [evals](docs/evals.md).

## Challenges

- **Trusting a reviewer that always sounds right.** Reading a few reviews doesn't show how often
  the AI is wrong, so flaws are planted in correct code, and running it decides what each one is. The
  prompt caught 97% on problems it was tuned on but 82% on new ones, so only new ones count.
- **Finding solves that share an idea, not text.** Two sliding-window solutions can look nothing
  alike as code. So each solve is compared as a card that names its pattern and key trick, which
  found the related problem in 79% of searches in a small test, against 62% for raw code. A problem
  solved two ways keeps a card for each, so either approach finds it.
- **Store the mastery score, or compute it?** A review can arrive days after its solve and change
  the past, and a stored score went stale whenever an update failed. Computing it from the whole
  history on every read takes 83 ms even with ten years of simulated solves, so nothing is stored.

The full reasoning: [evals](docs/evals.md#dev-and-test-and-what-the-results-taught),
[search](docs/search.md#an-embedded-card-not-raw-code),
[mastery](docs/logic.md#mastery-per-pattern).

## How good is the AI?

Reviews by Claude Sonnet 5, on 32 problems the prompt was never tuned on:

| | Result | 95% interval |
|---|---:|---:|
| Planted flaws caught | 88% (74/84) | 79–93% |
| Correct solutions called wrong | 3% (2/59) | 1–12% |

The problems were drawn by a fixed seed, and every correct solution was written outside this repo.
The prompt in use has gained one rule since and is not scored yet, and no free model is scored.
Every run: [evals/RESULTS.md](evals/RESULTS.md).

## The pages

| Page | What it is for |
|---|---|
| **Daily Plan** | **Start here.** Up to ten problems under each of three headings: reviews that are due, problems solved with the wrong approach, and new problems for weak patterns |
| **Home** | Progress, and the mastery score of every pattern you have practised |
| **Log a solve** | Paste a solution: it is saved, tagged, scheduled, and compared with similar past solves |
| **Solutions** | Every solve with its code, and an AI review on request: bugs, edge cases, complexity, a better approach |
| **Weekly Review** | The last seven days, and whether each pattern is going well or needs work |

![Daily Plan: reviews due by spaced repetition, most overdue first](docs/images/daily-plan.png)

![Log a solve: paste a solution, and it is tagged by pattern and scheduled for review](docs/images/log-a-solve.png)

![AI review of a solve: pattern tag, complexity and what went well](docs/images/ai-review.png)

## Running it

Needs Linux, git and [uv](https://docs.astral.sh/uv/), which downloads a matching Python by itself.
To install uv, run this and then open a new terminal:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Then:

```bash
git clone https://github.com/AvivE453/leetcode-coach.git
cd leetcode-coach
uv sync --extra embed      # leave out --extra embed to skip torch (no similar solves)
cp .env.example .env       # then add an Anthropic or OpenRouter API key
uv run coach init          # creates the database, loads the problem catalog
uv run coach-web           # http://127.0.0.1:8000
```

- **`uv: command not found`:** uv is installed in `~/.local/bin`, and your terminal doesn't look
  there. Add `export PATH="$HOME/.local/bin:$PATH"` to `~/.bashrc` and open a new terminal.
- **`address already in use`:** another program holds port 8000. Pick another port:
  `COACH_WEB_PORT=8001 uv run coach-web`.
- **The model:** `COACH_MODEL` in `.env` picks it: Claude Sonnet 5 by default, or a free model
  through [OpenRouter](https://openrouter.ai). [.env.example](.env.example) explains both. Only
  tagging and reviews call it; opening a page never does.
- **Your data:** `data/coach.db` is gitignored and is the only copy of your history, so back it up.
  `COACH_DB=/tmp/scratch.db` runs any command on a throwaway database.
- **Local only:** the server has no authentication and listens on localhost, so keep it there.
- **From the terminal:** `uv run coach enrich` tags what the AI missed, and
  `uv run coach similar <number>` lists the five most similar problems you solved. After an upgrade, run
  `uv run coach init` again.

## Tests

```bash
uv run playwright install chromium   # once, for the browser tests; without it they skip
uv run pytest                        # no network, no API keys: every AI call is mocked
uv run ruff check .
```

How the tests are built: [docs/testing.md](docs/testing.md).
