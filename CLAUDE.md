# CLAUDE.md — AI Assistant Guide for langgraph-deepagents

This file provides guidance for AI coding assistants (Claude, Copilot, etc.) working in this repository. It describes the project's intent, expected structure, development conventions, and workflow requirements.

---

## Project Overview

**langgraph-deepagents** is a project built around [LangGraph](https://github.com/langchain-ai/langgraph) for constructing stateful, multi-step AI agent workflows. The name "deep agents" refers to agents that operate across multiple layers of reasoning, tool use, and sub-agent delegation — supporting complex, long-horizon tasks.

### Current Status

This repository is in its **initial scaffolding phase**. Only a `README.md` exists. All architecture, source code, tests, and configuration are yet to be added.

---

## Intended Architecture

When implemented, the project is expected to follow this general structure:

```
langgraph-deepagents/
├── CLAUDE.md               # This file
├── README.md               # Human-facing project overview
├── pyproject.toml          # Python project configuration (Poetry or Hatch)
├── requirements.txt        # Or requirements/dev.txt, requirements/prod.txt
├── src/
│   └── langgraph_deepagents/
│       ├── __init__.py
│       ├── agents/         # Individual agent definitions
│       ├── graphs/         # LangGraph graph definitions
│       ├── nodes/          # Graph node implementations
│       ├── tools/          # Tool definitions for agents
│       ├── state/          # State schemas and reducers
│       └── utils/          # Shared utilities
├── tests/
│   ├── unit/               # Fast, isolated tests
│   └── integration/        # Tests requiring LLM/API calls
├── examples/               # Runnable example scripts
├── .github/
│   └── workflows/          # CI/CD pipelines
├── .env.example            # Template for environment variables
└── docs/                   # Extended documentation
```

---

## Development Workflow

### Git Branching

- **Main branch**: `master`
- **Feature branches**: `feature/<description>`
- **Fix branches**: `fix/<description>`
- **Claude-generated branches**: `claude/<session-id>` (auto-managed by Claude Code)
- Always commit to the designated feature branch — never directly to `master` without a PR

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short description>

[optional body]
```

**Types**: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`

Examples:
```
feat(agents): add research agent with web search tools
fix(graphs): correct state merge in parallel node execution
docs: update README with quickstart instructions
test(nodes): add unit tests for tool-calling node
```

### Setting Up the Environment

Once dependencies are defined, setup will follow this pattern:

```bash
# Python (expected)
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"

# Or with Poetry
poetry install --with dev
```

### Running Tests

```bash
# Unit tests (no API calls)
pytest tests/unit/

# All tests (requires API keys)
pytest tests/

# With coverage
pytest --cov=src/langgraph_deepagents tests/
```

### Linting and Formatting

Expected tooling (to be confirmed when configured):

```bash
# Format
ruff format .

# Lint
ruff check .

# Type checking
mypy src/
```

---

## Key Conventions

### Python

- **Python version**: 3.11+ (expected; confirm in `pyproject.toml` when added)
- **Type hints**: Required on all public functions and class methods
- **Docstrings**: Google-style for all public modules, classes, and functions
- **Imports**: Use absolute imports within the package (`from langgraph_deepagents.agents import ...`)
- **Formatting**: `ruff format` (Black-compatible, line length 88)
- **Linting**: `ruff check` with strict rules

### LangGraph Patterns

When implementing LangGraph components:

- **State**: Define typed `TypedDict` or Pydantic schemas in `src/langgraph_deepagents/state/`
- **Nodes**: Each node is a plain Python function `(state: State) -> dict` or `(state: State) -> Command`
- **Edges**: Prefer conditional edges for routing; document routing logic clearly
- **Graphs**: Compile graphs with `graph.compile()` at module level for reuse
- **Checkpointing**: Use `MemorySaver` for dev/test; persistent checkpointers (e.g., PostgreSQL) for production
- **Streaming**: Design nodes to support `stream_mode="values"` and `stream_mode="updates"`

### Agent Design

- Each agent should be self-contained in its own module under `src/langgraph_deepagents/agents/`
- Tools should be defined in `src/langgraph_deepagents/tools/` and imported into agents
- Prefer `@tool` decorator from LangChain for tool definitions
- Sub-agents (multi-agent patterns) should communicate via shared state or message passing

### Environment Variables

- All secrets and API keys go in `.env` (never committed)
- Document all required env vars in `.env.example`
- Use `python-dotenv` or equivalent to load `.env` in development
- Required variables will include (at minimum):
  - `ANTHROPIC_API_KEY` — for Claude models
  - `LANGCHAIN_API_KEY` — for LangSmith tracing (optional but recommended)
  - `LANGCHAIN_TRACING_V2=true` — enable LangSmith tracing

### Testing

- Unit tests must not make real LLM calls — use mocks or `FakeChatModel`
- Integration tests are tagged and skipped in CI unless API keys are present
- Test file naming: `test_<module_name>.py`
- Use `pytest` fixtures for shared setup (graphs, mock LLMs, state)

---

## AI Assistant Instructions

When working in this repository as an AI assistant:

1. **Do not over-engineer** — implement only what is explicitly requested
2. **Read before editing** — always read existing files before modifying them
3. **No unnecessary files** — avoid creating stub files, placeholders, or documentation beyond what's asked
4. **Follow existing patterns** — once code exists, match its style, naming, and structure
5. **Security** — never commit secrets; never log sensitive values; validate inputs at system boundaries
6. **Commit atomically** — one logical change per commit with a clear conventional commit message
7. **Push to the correct branch** — always push to the designated `claude/<session-id>` branch, never to `master`

### When Adding New Agents

1. Create `src/langgraph_deepagents/agents/<agent_name>.py`
2. Define state schema in `src/langgraph_deepagents/state/<agent_name>_state.py` if agent-specific
3. Add corresponding test in `tests/unit/agents/test_<agent_name>.py`
4. Export from `src/langgraph_deepagents/agents/__init__.py`
5. Add a usage example to `examples/` if the agent is a primary deliverable

### When Adding New Tools

1. Create or add to `src/langgraph_deepagents/tools/<category>.py`
2. Use the `@tool` decorator with a clear docstring (used as the tool description by the LLM)
3. Add unit tests that mock external calls
4. Export from `src/langgraph_deepagents/tools/__init__.py`

---

## Repository Metadata

- **Primary language**: Python (expected)
- **Framework**: LangGraph (LangChain ecosystem)
- **Model provider**: Anthropic (Claude) — primary; others may be added
- **Git remote**: `http://local_proxy@127.0.0.1:56302/git/rbadisa24/langgraph-deepagents`
- **Initial commit author**: Rajendra Badisa
- **Current date of this file**: 2026-02-25

---

*This CLAUDE.md will be updated as the project evolves. When significant new patterns, dependencies, or workflows are established, update this file to reflect the current state.*
