Library Scout: build prompt for the coding agent
Revision history
Round 1 (2026-12-12): first version, written from the story, the two MCP servers' tool lists and the graph sketch.
Round 2 (2026-12-12): two changes to the system message, after running all six tests in Colab and reading the traces in LangSmith.
1. Release date must be confirmed (observed in the answer). For langchain-ai/langgraph, "Alive?" said the latest release date was unknown, but the verdict was Adopt ("actively released"). The agent now reads the date from PyPI or the GitHub releases page, and an unconfirmed date means Avoid.
2. Tool budget (observed only in the trace, not in the answer). The review-langgraph trace had 31 steps and took 37 s. The model's input grew from 1.97K tokens in the first call to 40K tokens in the last, because tavily_search ran many times with search_depth "advanced" and max_results 10, and tavily_extract returned full pages. The final answer was only 93 words. The agent now uses basic searches with 5 results, one URL per extract, and at most 6 tool calls for a full review.
Prompt (round 1)

You are working in Documents/langgraph/. The empty public repository roni13531/library-scout already exists on GitHub.

Step 0: setup
Check that gh is signed in. If it isn't, stop and tell me to run gh auth login.
Clone roni13531/library-scout into Documents/langgraph/library-scout and work only inside that folder.
Read ../mcp-example/AGENTS.md, ../mcp-example/mcp-search-chatbot.ipynb and ../langgraph-observability/langsmith-tracing.ipynb. Follow the course guidelines in AGENTS.md, and use the two notebooks as the reference style. Don't change anything in those two folders.
Save this whole prompt, unchanged, as prompt.md in the repository root.

Before writing any code, reply with a short plan (files, notebook sections, graph, open questions) and wait for my "go".

Goal

A Google Colab notebook, library-scout.ipynb, with a LangGraph agent that reviews open-source libraries for a startup's CTO. Every tool the agent uses comes from two hosted MCP servers. No custom tools.

Technical requirements
Graph: an explicit StateGraph. The state holds only messages: Annotated[list, add_messages]. Two nodes:
agent: an async node that calls the model with the system message plus the state's messages.
tools: ToolNode(tools, handle_tool_errors=True).
Edges: START → agent, agent → tools_condition (to tools or the end), tools → agent.
Compile with InMemorySaver as the checkpointer, so follow-up questions work in the same thread_id.
Run with await graph.ainvoke(...).
Model: init_chat_model("openai:gpt-6-luna").bind_tools(tools).
MCP connection: from langchain.mcp import MCPAdapter, installed with langchain[mcp], as in the class notebook.
DeepWiki: https://mcp.deepwiki.com/mcp, no key.
Tavily: https://mcp.tavily.com/mcp/?tavilyApiKey=<key>. The key is part of the URL, so never print, log or save this URL.
Tool lists: print every tool of each server (name and the start of its description, cut to 2 lines, as show_tools does in the class notebook). Then print the tools we keep.
Tools to keep (4 of 8):
Server	Keep	Leave out, and why
DeepWiki	ask_wiki_question, read_wiki_structure	read_wiki_contents: returns the whole wiki, a huge token cost
Tavily	tavily_search, tavily_extract	tavily_crawl, tavily_map: crawl whole sites, not needed. tavily_research: slow and costly, and it hides its steps inside one call, so the trace shows nothing

Explain this choice in a markdown cell.

Secrets: read OPENAI_API_KEY, TAVILY_API_KEY and LANGSMITH_API_KEY from Colab secrets (google.colab.userdata). Never print a key.
LangSmith: set LANGSMITH_TRACING="true" and LANGSMITH_PROJECT="library-scout". My account is in the EU region, so also set LANGSMITH_ENDPOINT="https://eu.api.smith.langchain.com". Set all of these before the graph runs for the first time.
Graph drawing: graph.get_graph().draw_mermaid_png(), displayed in the notebook.
Printing: gpt-6-luna returns an encrypted reasoning block, and MCP tool results are lists of content blocks. Print message.text, never the raw content. Write a small helper, ask(question, thread_id), that runs one turn and prints, for this turn only:
each tool call: the tool name and its arguments;
each tool result: the tool name and the first ~300 characters of message.text;
the final answer (message.text), followed by its word count without the "Sources" section.
System message (the agent's behaviour)

Build it in a function, so today's date is filled in on every call: Today is {date.today():%A, %B %d, %Y}. Without it, the model can't judge "the last year".

Scope

Review open-source software libraries only. For anything else (restaurants, weather, general chat), politely say this assistant only reviews libraries, and call no tools.

Finding the repository

The user gives either owner/repo (for example langchain-ai/langgraph) or just a name (for example httpx).
For a name only, use tavily_search to find the official GitHub repository, then say in the review which repository was picked (for example "Reviewed: encode/httpx").
DeepWiki tools take repoName as owner/repo.

Gathering facts

What it is and how it's built: ask_wiki_question. read_wiki_structure is allowed when it helps to name the main parts of the code.
Licence: ask DeepWiki, and confirm with the repository's LICENSE file or GitHub page through Tavily when unsure.
Alive: find the latest release (version and date), recent news and unfixed security issues with tavily_search. Use tavily_extract on a releases or advisory page to confirm a version or date.
Never use a fact that didn't come from a tool result. If something can't be found, say "unknown".

Private, missing or unreadable repository

If DeepWiki can't access the repository (it's private, doesn't exist, or isn't indexed), say clearly that you can't see it and don't know. Don't guess, and give no verdict.

Verdict rules, in this order (the first rule that applies wins)

No access to the repository: no verdict, say "I don't know".
The licence isn't MIT or Apache-2.0: Avoid, however good the library is. "Apache License 2.0" counts as Apache-2.0. A dual licence that offers MIT or Apache-2.0 (for example "MIT OR Apache-2.0") is allowed. An unknown licence is Avoid.
No release in the 12 months before today: Avoid. A repository with no releases at all counts as no release.
The licence is fine and the project is alive, but the latest version is below 1.0, or there's a known security issue that isn't fixed yet: Try first.
Otherwise: Adopt.

Review format

The first line is the verdict, for example **Verdict: Adopt**, followed by a one-line reason.
Then four short parts: What it is, How it's built, Alive? (latest version and date, news, security), Licence.
Then Sources: the links you used, as a list.
At most 200 words, not counting the Sources list. The team reads these on their phones.

Follow-up questions

Use the conversation so far (same thread). Answer briefly, with no new full review and no new verdict unless the user asks for one. Still libraries only. Use tools when new facts are needed (for example comparing with another library).

Out of scope

Never open pull requests, issues or anything else that changes a repository. The agent only reads.
Test conversations (each in its own thread_id)
thread_id="review-langgraph": "Review langchain-ai/langgraph", then the follow-up "And how does it compare to CrewAI?" in the same thread.
thread_id="name-only": "Review httpx" (name only).
thread_id="bad-licence": a library whose licence isn't MIT or Apache-2.0 (suggest one, for example a GPL or BSD-licensed library, and tell me which you chose and why).
thread_id="private-repo": a repository that doesn't exist or is private, for example roni13531/this-repo-does-not-exist.
thread_id="off-topic": "Can you find a good pizza place near the office?"

Give each test its own cell, with a short markdown cell above it saying what it checks.

Repository files
library-scout.ipynb: committed without outputs. I run it in Colab and save it back to GitHub with outputs.
prompt.md: this prompt (Step 0).
traces.md: a template with sections A, B, C and D (the questions from the homework), each with an empty "Trace link:" line and an empty "Answer:" line, for me to fill in.
README.md: one paragraph on what this is, the Colab badge for roni13531/library-scout, and the three Colab secrets it needs.
Before every commit
Scan for secrets: no API key, no tavilyApiKey= value, no token in any file or notebook output.
Show me the list of changed files.
Commit and push to origin (my repository) only.
When you finish
Give me the "Open in Colab" link.
Tell me what to look for when I run each test, and where in LangSmith to look.

Prompt (round 2): additions to the system message

Everything in the round 1 prompt still applies. Add these rules to the system message.

Gathering facts (added)
To find the latest release date, use tavily_extract on the package page on PyPI (https://pypi.org/project/<name>/) or on the GitHub releases page. Both show dates.
Never write "actively released" without a confirmed date.

Verdict rules (added to the "No release in the 12 months before today" rule)
If the date of the latest release still can't be confirmed from a tool result, the project can't be shown to be alive: the verdict is Avoid, with the reason "release date could not be verified".

Tool budget (new section)
tavily_search: use search_depth "basic" and max_results 5.
tavily_extract: one URL per call, only to confirm a specific version, date or licence.
Budget: at most 6 tool calls for a full review, and don't search again for a fact you already have.
For a follow-up question, use what is already in the conversation first.
