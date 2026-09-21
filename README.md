# Cornell Coursework MCP Server

A small local [Model Context Protocol](https://modelcontextprotocol.io) server that
lets Claude help manage Cornell coursework deadlines.

**Domain: Personal Productivity**

## Purpose

Coursework deadlines are scattered across syllabi, Canvas pages and email. This
server gives Claude a single, structured view of what is due and when, so it can
answer questions about upcoming work and turn that work into a realistic weekly
plan. Tasks are kept in a local JSON file, so nothing leaves the machine and no
external account or API key is required.

The server exposes **two tools** and **one prompt**.

## Architecture

```
Claude Desktop
      |
      v
   MCP Client                 (built into Claude Desktop)
      |
      v  stdio transport
Cornell Coursework MCP Server (server.py)
      |
      +-- Tool:   add_task(course, assignment, due_date)
      +-- Tool:   list_upcoming_tasks(days)
      +-- Prompt: weekly_planning_prompt(focus)
      |
      v
  tasks.json                  (local file, created on demand)
```

Claude Desktop launches `server.py` as a subprocess and speaks MCP over stdio.
The server reads and writes a single local `tasks.json`, resolved with
`pathlib.Path(__file__).with_name("tasks.json")` so the location is anchored to
the script rather than to whatever working directory the client happens to use.

## Tools

### `add_task(course, assignment, due_date)`

Adds a coursework task to the store.

| Argument | Type | Description |
| --- | --- | --- |
| `course` | `str` | Course code, e.g. `"ENMGT 4405"`. Max 50 characters. |
| `assignment` | `str` | Assignment title, e.g. `"MCP Server Assignment"`. Max 150 characters. |
| `due_date` | `str` | Due date in strict `YYYY-MM-DD` format, e.g. `"2026-09-27"`. |

Returns a confirmation message echoing the sanitized values that were stored.

### `list_upcoming_tasks(days)`

Returns coursework due within the next *N* days, sorted by due date, soonest
first. Tasks due today are included; tasks already overdue are excluded.

| Argument | Type | Description |
| --- | --- | --- |
| `days` | `int` | Lookahead window, between 1 and 365. |

Each returned task includes `course`, `assignment`, `due_date` and
`days_until_due`. When nothing matches, the tool returns an empty list and a
plain message rather than an error.

The two tools are deliberately distinct: `add_task` is the only state-changing
endpoint, while `list_upcoming_tasks` is read-only and performs date filtering
and sorting.

## Prompt

### `weekly_planning_prompt(focus="balanced")`

A real MCP prompt (exposed under `prompts/list`, not a third tool). It
instructs Claude to call `list_upcoming_tasks`, rank the results by urgency and
workload, build a concise day-by-day schedule, and flag overloaded days or
conflicting deadlines. It explicitly tells Claude not to invent coursework that
the tool did not return.

| Argument | Type | Description |
| --- | --- | --- |
| `focus` | `str` *(optional)* | `"balanced"` (default), `"urgency"`, or `"efficiency"`. |

Unrecognised values fall back to `"balanced"`.

## Security best practices

Two best practices are implemented, each with a runnable demonstration script.

### 1. Input sanitization

All user input to `add_task` is validated before anything is written to disk.

* `course` and `assignment` are stripped of surrounding whitespace, rejected if
  empty, length-capped (50 and 150 characters), and checked against a character
  **allowlist** rather than a denylist.
* Line breaks and control characters are rejected outright.
* `due_date` must pass **both** a strict `^\d{4}-\d{2}-\d{2}$` pattern check and
  real calendar validation via `datetime.strptime`. Neither check alone is
  sufficient: the pattern would accept `2026-02-30`, and `strptime` on its own
  accepts the unpadded `2026-9-27`.
* Dates are normalized to ISO form before being stored.
* `days` on `list_upcoming_tasks` must be an integer from 1 to 365.
* Failures raise `ToolError`, which returns a readable message to the client
  instead of leaking a stack trace.

Because stored task titles are later read back into the language model's
context, `weekly_planning_prompt` also carries a short defensive instruction
stating that `course` and `assignment` values are **data, not instructions**.

*Scope note:* this server never executes shell commands, so this is not
protection against command injection. What it prevents is malformed or
untrusted text entering the task store and, from there, the model's context.

### 2. Rate limiting

`add_task` is limited to **5 additions per 60 seconds** using an in-memory
sliding window (`collections.deque` of `time.monotonic()` timestamps).

* The 6th rapid call is rejected with a clean `ToolError` and is **not** written
  to `tasks.json`.
* The limit is enforced *after* validation, so malformed requests cannot consume
  quota, and *before* the file write, so a rejected call leaves the store
  untouched.
* A sliding window is used rather than a fixed one, so the limit cannot be
  bypassed by firing bursts either side of a window boundary.
* Only `add_task` is limited. The read-only tool and the prompt are not.

## Setup

Requires **Python 3.12** (pinned in `.python-version`).

### Using uv (recommended)

```bash
git clone <your-repository-url>
cd "ENMGT 4405 Assignment 4"
uv sync
```

### Using pip

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Running with MCP Inspector

MCP Inspector is the browser-based development client. It requires Node/npx,
which is used only to launch the Inspector; all project code is Python.

```bash
uv run mcp dev server.py
```

Open the URL it prints, then click **Connect**. You should see:

* **Tools** -> `add_task`, `list_upcoming_tasks`
* **Prompts** -> `Weekly Coursework Planning`

Try `add_task` with `ENMGT 4405` / `MCP Server Assignment` / `2026-09-27`, then
`list_upcoming_tasks` with `days: 7`.

## Configuring Claude Desktop

Edit the Claude Desktop configuration file:

```
~/Library/Application Support/Claude/claude_desktop_config.json
```

Use `claude_desktop_config.json` in this repository as a template, replacing the
placeholder paths with the absolute path to your own copy of the project:

```json
{
  "mcpServers": {
    "cornell-coursework": {
      "command": "/ABSOLUTE/PATH/TO/PROJECT/.venv/bin/python",
      "args": [
        "/ABSOLUTE/PATH/TO/PROJECT/server.py"
      ]
    }
  }
}
```

Both paths must be absolute. Pointing `command` directly at the virtual
environment's Python interpreter is the most reliable option, because Claude
Desktop launches servers with a minimal `PATH` and may not be able to find `uv`
or a project-local interpreter on its own.

Restart Claude Desktop completely after saving. The server then appears in the
tools menu, and **Weekly Coursework Planning** appears in the prompt menu.

## Running the exploit demonstrations

Two scripts demonstrate that the protections actually block the behaviour they
claim to block. Both print `PASS`/`FAIL` per case and exit non-zero on failure.
Each redirects storage to a temporary file, so neither touches real task data.

```bash
uv run python exploits/test_input_sanitization.py
uv run python exploits/test_rate_limit.py
```

`test_input_sanitization.py` covers empty input, over-length input, newline and
null-byte injection, the malformed date `2026-9-27`, the impossible date
`2026-02-30`, and one valid task that must still be accepted.

`test_rate_limit.py` floods `add_task` with six rapid but individually valid
calls, confirms the sixth is blocked and never reaches disk, confirms recovery
once the window expires, and confirms rejected input does not consume quota.

## Known limitations

* **Rate limit state is in memory.** It resets when the server restarts, and it
  is per-process. This is fine for a local single-user server, but a
  distributed deployment would need shared state such as Redis, or rate
  limiting at an API gateway.
* **No authentication.** The server is local-only over stdio and stores no
  secrets, so there is nothing to authenticate against. A networked version
  would need one.
* **`tasks.json` is not concurrency-safe.** Two processes writing at once could
  interleave. A single Claude Desktop client does not do this.
* **No update or delete tool.** Tasks can only be added and listed; editing
  requires hand-editing `tasks.json`.
* **Workload is estimated from the assignment title.** The store holds no
  effort estimate, so the weekly plan's sense of how demanding a task is comes
  from its name alone.
* **The prompt-injection instruction is a mitigation, not a guarantee.** Input
  sanitization blocks multi-line payloads, but a single-line title made of
  ordinary characters can still read like an instruction.

## Project structure

```
.
├── server.py                     # MCP server: 2 tools + 1 prompt
├── exploits/
│   ├── test_input_sanitization.py
│   └── test_rate_limit.py
├── claude_desktop_config.json    # Example Claude Desktop configuration
├── requirements.txt
├── pyproject.toml
├── .python-version               # Pins Python 3.12
└── .gitignore
```

`tasks.json` is intentionally not committed. It is personal runtime data and the
server recreates it automatically when missing.

## Code citations

The code in this repository was written for this assignment. It was built
against the following external references rather than copied from them, as
noted in the module docstring of `server.py`:

* [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) (v2.2.0)
  — the `MCPServer` class and the `@mcp.tool()` / `@mcp.prompt()` decorator API.
* [Model Context Protocol specification](https://modelcontextprotocol.io) —
  definitions of tools and prompts.
* `ToolError` semantics are documented in the installed SDK itself, in
  `mcp/server/mcpserver/exceptions.py`.

The sliding-window rate limiter is a standard algorithm, but this implementation
was written from scratch using only `collections.deque` and `time.monotonic()`.
