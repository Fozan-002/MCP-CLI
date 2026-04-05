# MCP Chat

MCP Chat is a command-line interface application that enables interactive chat with AI models through the Anthropic API. It supports document retrieval, command-based prompts, and extensible tool integrations via the MCP (Model Context Protocol) architecture.

## Prerequisites

- Python 3.10+
- Anthropic API key

## Setup

### Step 1: Configure the environment variables

1. Create or edit the `.env` file in the project root and set the following variables:

```
ANTHROPIC_API_KEY=""   # Your Anthropic API secret key
CLAUDE_MODEL=""        # Model id, e.g. claude-sonnet-4-20250514
```

Optional: set `USE_UV=1` so the app launches the bundled MCP server with `uv run mcp_server.py` instead of `python mcp_server.py`.

### Step 2: Install dependencies

#### Option 1: Setup with uv (Recommended)

[uv](https://github.com/astral-sh/uv) is a fast Python package installer and resolver.

1. Install uv, if not already installed:

```bash
pip install uv
```

2. Create and activate a virtual environment:

```bash
uv venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

3. Install dependencies:

```bash
uv pip install -e .
```

4. Run the project

```bash
uv run main.py
```

#### Option 2: Setup without uv

1. Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

2. Install dependencies:

```bash
pip install anthropic python-dotenv prompt-toolkit "mcp[cli]==1.8.0"
```

3. Run the project

```bash
python main.py
```

## Usage

### Basic Interaction

Simply type your message and press Enter to chat with the model.

### Document Retrieval

Use the @ symbol followed by a document ID to include document content in your query:

```
> Tell me about @deposition.md
```

### Commands

Use the `/` prefix to run MCP prompts registered by the server (for example, the `format` prompt):

```
> /format deposition.md
```

Commands will auto-complete when you press Tab.

## Development

### Adding New Documents

Edit `mcp_server.py` and add entries to the `docs` dictionary.

### Extending MCP Behavior

- **Server:** In `mcp_server.py`, add or adjust tools (`@mcp.tool`), resources (`@mcp.resource`), and prompts (`@mcp.prompt`) on the shared `FastMCP` instance.
- **Client:** In `mcp_client.py`, `MCPClient` wraps the MCP session (tools, prompts, resources). Extend it if you need custom connection behavior or additional protocol helpers.
