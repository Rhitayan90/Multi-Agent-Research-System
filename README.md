Multi-Agent Research System
A Python-based research assistant that uses multiple AI agents to search
the web, read source pages, prepare a research report, and review the
final output.
Features
- Search Agent -- finds relevant information on the web.
- Reader Agent -- opens and extracts useful information from
  selected URLs.
- Writer Chain -- organizes the collected information into a
  research report.
- Critic Chain -- reviews and scores the generated report.
- Streamlit interface -- provides a browser-based interface for
  running the research workflow.
Project Structure

Multi-agent-research-system/
├── agents.py           # Defines the AI agents
├── app.py              # Streamlit application
├── pipeline.py         # Connects and runs the research workflow
├── tools.py            # Web-search and URL-scraping tools
├── requirements.txt    # Python dependencies
├── .gitignore
└── .env                # Local API keys (create this file; do not commit it)

Requirements
- Windows, macOS, or Linux
- Python 3.12 recommended
- Git
- API access for the services configured in tools.py and agents.py

