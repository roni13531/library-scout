# Library Scout

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/roni13531/library-scout/blob/main/library-scout.ipynb)

Library Scout is a LangGraph agent, in one Google Colab notebook, that reviews open-source libraries for a startup's CTO. Give it a GitHub repository (`owner/repo`) or just a library's name, and it writes a short review that fits on a phone screen: what the library is, how it's built, whether it's still alive, its licence, and a verdict (Adopt, Try first or Avoid). The agent has no tools of its own. All four of its tools come from two hosted MCP servers: DeepWiki, which reads the repository, and Tavily, which searches the web for releases, news and security advisories. Every run is traced in LangSmith.

Before running, add these three Colab secrets (the key icon in the left sidebar) and enable notebook access for each:

- `OPENAI_API_KEY`: your OpenAI key.
- `TAVILY_API_KEY`: a free key from [app.tavily.com](https://app.tavily.com).
- `LANGSMITH_API_KEY`: a key from [smith.langchain.com](https://smith.langchain.com) (Settings → API Keys).
