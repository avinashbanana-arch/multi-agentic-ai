# Multi-Agent Research Writer

```
topic -> Planner -> Researcher x N (parallel, web search) -> Writer <-> Critic -> report.md
```

| Agent | Job |
|---|---|
| Planner | Breaks the topic into research questions |
| Researcher | Searches the web and takes notes, one per question |
| Writer | Turns the notes into a cited report |
| Critic | Reviews the draft and sends it back if needed |

The `Orchestrator` class controls the order and passes messages between agents.

## Run

Needs Python 3.9+ and an Anthropic API key (usage is billed; web search must be enabled for your organization).

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export ANTHROPIC_API_KEY="your-key"   # PowerShell: $env:ANTHROPIC_API_KEY="your-key"
python main.py "Impact of solar pumps on farming in India"
```

Options: `--questions 4`, `--revisions 1`, `--out solar.md`. Set `MODEL` to use a different model.

## Ideas to extend
- Add a fact-checker agent that opens each cited link.
- Save the research notes to a file for inspection.
- Add a web UI with Streamlit.

## Project structure

```
main.py             agents and orchestrator
tests/              offline tests with a fake API client
.github/workflows/  runs the tests on every push
```

## Tests

```bash
pip install -r requirements-dev.txt
python -m pytest
```

## License

MIT, see [LICENSE](LICENSE).
