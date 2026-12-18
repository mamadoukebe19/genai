# Module 9 — AI Agents: Tools, MCP, Strands & CrewAI

This module has 5 demo files showing progressively more advanced agent patterns.

---

## Demo 1 — Converse API with Tools (`module9-converse_with_tools.ipynb`)

### What it covers
Building a ReAct agent manually using the Bedrock Converse API with a calculator and DuckDuckGo search tool.

### Prerequisites

```bash
pip install boto3 langchain-community duckduckgo-search
```

Set the `AWS_DEFAULT_REGION` environment variable:
```bash
export AWS_DEFAULT_REGION=us-east-1
```

### How to run
```bash
jupyter notebook module9-converse_with_tools.ipynb
```

### Demo steps
1. Run **Environment setup** — creates the Bedrock client
2. Run **calculator function** cell — defines add/subtract/multiply/divide
3. Run **duckduckgo_search function** cell — wraps DuckDuckGo search
4. Run **tool_config** cell — registers both tools as Bedrock tool specs
5. Run **generate_text** cell — defines the Converse API call with tools
6. Run **run_the_tools** cell — defines the tool execution dispatcher
7. Run **converse** cell — defines the ReAct loop
8. Run the **query cell** with `"What is Amazon SageMaker? What is launch year multiplied by 2"` — watch the model:
   - Search for SageMaker info
   - Search for the launch year
   - Call the calculator with `2017 * 2`
   - Return the final answer

### Key talking point
The model decides which tools to call and in what order — you only define the tools and the loop.

---

## Demo 2 — Converse API with MCP (`module9-converse_mcp.ipynb`)

### What it covers
Same ReAct agent but tools are served by an MCP (Model Context Protocol) server instead of being defined inline.

### Prerequisites

```bash
pip install boto3 mcp uv
```

The MCP server file `module9-mcp_server.py` must be in the same directory.

### How to run
```bash
jupyter notebook module9-converse_mcp.ipynb
```

### Demo steps
1. Run **Environment setup** — creates the Bedrock client
2. Run **MCPClient definition** cell — defines the async MCP client class
3. Run **connect** cell — starts the MCP server subprocess and connects
4. Run **get_tool_list** cell — fetches tool definitions dynamically from the server
5. Run **generate_text**, **run_the_tools**, **converse** cells
6. Run the **query cell** — same query as Demo 1, but tools come from the MCP server

### Key talking point
MCP decouples tool definitions from the agent code — tools can be updated or swapped without changing the agent.

---

## Demo 3 — Strands Agents (`module9-strands-agents.ipynb`)

### What it covers
Same agent rebuilt with the AWS Strands Agents SDK — much less boilerplate.

### Prerequisites

```bash
pip install strands-agents strands-agents-tools langchain-community duckduckgo-search
```

### How to run
```bash
jupyter notebook module9-strands-agents.ipynb
```

### Demo steps
1. Run **Environment setup** — imports Strands components
2. Run **my_calculator_tool** cell — defines calculator with `@tool` decorator
3. Run **duckduckgo_search** cell — defines search with `@tool` decorator
4. Run **Create Strands Agent** cell — creates agent with `Agent(model, tools, system_prompt)`
5. Run **Test the Strands Agent** cell — same query, Strands handles the ReAct loop automatically
6. (Optional) Run the additional test cells for calculation-only and search-only queries

### Key talking point
Compare with Demo 1 — Strands eliminates the manual `while True` loop, tool dispatcher, and message list management.

---

## Demo 4 — Strands Agents with MCP (`module9-strands-agents-mcp.ipynb`)

### What it covers
Strands agent that gets its tools from an MCP server — combining the simplicity of Strands with the flexibility of MCP.

### Prerequisites

```bash
pip install strands-agents mcp uv
```

The MCP server file `module9-mcp_server.py` must be in the same directory.

### How to run
```bash
jupyter notebook module9-strands-agents-mcp.ipynb
```

### Demo steps
1. Run **Environment setup** — imports Strands MCP components
2. Run **Define the MCP Server command** cell — configures the stdio MCP client
3. Run **Instantiate the MCP Client and create the Strands Agent** cell:
   - Opens the MCP connection with `with stdio_mcp_client:`
   - Lists tools from the server
   - Creates the agent and runs the query in one block

### Key talking point
The `with` context manager handles MCP server lifecycle automatically.

---

## Demo 5 — CrewAI Agents (`module9-crewai-agents.ipynb`)

### What it covers
Same agent task implemented with CrewAI — a multi-agent framework with role-based agents and tasks.

### Prerequisites

```bash
pip install crewai langchain-community duckduckgo-search
```

### How to run
```bash
jupyter notebook module9-crewai-agents.ipynb
```

### Demo steps
1. Run **Environment setup** — imports CrewAI components
2. Run **calculator_tool** cell — defines calculator with CrewAI's `@tool` decorator
3. Run **search_tool** cell — defines DuckDuckGo search
4. Run **Create CrewAI Agents and Tasks** cell — creates an `Agent` with role, goal, backstory, and tools
5. Run **run_crew_task function** cell — wraps task + crew creation
6. Run the **test cell** with the SageMaker query — watch the verbose CrewAI output showing Thought/Action/Observation steps

### Key talking point
CrewAI is designed for multi-agent workflows — each agent has a role and goal, and a Crew orchestrates multiple agents working together on complex tasks.

---

## MCP Server (`module9-mcp_server.py`)

Standalone MCP server used by Demo 2 and Demo 4. Exposes `calculator` and `duckduckgo_search` as MCP tools.

Run it directly to test:
```bash
uv run module9-mcp_server.py
```

Or it is started automatically as a subprocess by the notebooks.
