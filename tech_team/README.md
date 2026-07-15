# 🤖 Tech Team — An Autonomous AI Engineering Crew

Tech Team is a **multi-agent AI system** that turns a plain-English feature request into a
working Python application — complete with a polished Gradio UI and a passing unit-test suite.
It is built on [CrewAI](https://crewai.com) and runs all generated code inside an isolated
Docker sandbox, so the agents can **write, execute, and self-correct code** without touching
your machine.

Give it requirements like *"build an account-management system for a trading simulator"* and a
team of four specialised agents will design it, implement it, put a UI on it, and test it —
end to end.

---

## ✨ How it works

Four agents collaborate in a sequential pipeline, each handing its output to the next:

| # | Agent | Role | Output |
|---|-------|------|--------|
| 1 | 🧠 **Engineering Lead** | Reads the requirements and produces a detailed technical design (modules, classes, function signatures — no code). Uses the **Context7 MCP** to look up the latest Gradio 6 APIs. | `design.md` |
| 2 | ⚙️ **Backend Engineer** | Implements the design as clean, stdlib-only Python. | backend `.py` module |
| 3 | 🎨 **Frontend Engineer** | Builds a professional Gradio UI (custom `#ecad0a` / `#209dd7` / `#753991` palette, light + dark mode) and validates it constructs without error. | `app.py` |
| 4 | 🧪 **Test Engineer** | Writes and runs `unittest` tests, fixes any defects, and keeps iterating until everything passes. | test file + `test_summary.md` |

Every engineer works in a **shared Docker sandbox** with a set of custom tools
(`list`, `read`, `write`, and `run` files). Generated code is executed in an ephemeral
`uv` + Gradio container, so agents get real feedback and fix their own bugs.

```
Requirements ──▶ Lead (design) ──▶ Backend (code) ──▶ Frontend (Gradio UI) ──▶ Tests ──▶ ✅
                                   └──────────── Docker sandbox ────────────┘
```

---

## 🛠️ Tech Stack

- **[CrewAI](https://crewai.com) 1.14.4** — multi-agent orchestration
- **[Context7 MCP](https://mcp.context7.com)** — live, up-to-date API docs for the agents
- **Docker** — sandboxed code execution
- **[uv](https://docs.astral.sh/uv/)** — Python packaging & dependency management
- **[Gradio](https://gradio.app) 6** — generated front-ends
- Agents powered by OpenAI models (configurable per-agent in `agents.yaml`)

---

## 🚀 Getting Started

### Prerequisites

- Python **>=3.10, <3.14**
- [**uv**](https://docs.astral.sh/uv/) — `pip install uv`
- **Docker** running locally (used to execute generated code)
- An **OpenAI API key**

### 1. Install dependencies

```bash
cd tech_team
crewai install        # or: uv sync
```

### 2. Configure your API key

Create a `.env` file in the `tech_team/` directory:

```env
OPENAI_API_KEY=sk-...
```

### 3. Run the crew

```bash
crewai run
```

The crew will spin up a fresh sandbox and generate the full project (design, backend, Gradio
app, and tests) into the `sandbox/` directory. To try the generated app:

```bash
cd sandbox
uv run app.py
```

---

## 📁 Project Structure

```
tech_team/
├── src/tech_team/
│   ├── config/
│   │   ├── agents.yaml       # Agent roles, goals & LLM assignments
│   │   └── tasks.yaml        # Task pipeline definitions
│   ├── tools/
│   │   └── sandbox_tools.py  # Docker-sandbox file & run tools
│   ├── crew.py               # Crew orchestration (agents + tasks + MCP)
│   ├── main.py               # Entry point + the requirements to build
│   └── patch.py              # Fix for a CrewAI 1.14.4 MCP tool-name bug
├── knowledge/                # Optional knowledge sources for agents
├── sandbox/                  # Generated code lands here (git-ignored)
├── pyproject.toml
└── README.md
```

## 🎯 Customising what gets built

Edit the `requirements` string in [`src/tech_team/main.py`](src/tech_team/main.py) to describe
the system you want the crew to build. You can also:

- Tune agent behaviour, models, and the color palette in [`config/agents.yaml`](src/tech_team/config/agents.yaml)
- Adjust the task pipeline in [`config/tasks.yaml`](src/tech_team/config/tasks.yaml)
- Add or swap tools in [`tools/sandbox_tools.py`](src/tech_team/tools/sandbox_tools.py)

---

## 🙏 Acknowledgements

Built as part of an Agentic AI course project, powered by the excellent
[CrewAI](https://github.com/crewAIInc/crewAI) framework.
