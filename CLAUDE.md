# Pythonwork - Cognitive Node: Program & Content Management

## What this node does
This is a Windows 11 workstation serving as the program management and content management node for a small content creation factory. Primary languages: Python and HTML.

## Environment
- Python 3.12 (winget install, system-wide)
- Node.js 24 LTS (winget install)
- GitHub CLI (for Claude's use in PR/issue management)
- Package manager: winget (no choco/scoop)

## Content Pipeline
- Content creation is MCP-driven (Gemini images, OpenRouter image models, Leonardo API)
- No local media tools (ffmpeg, imagemagick etc.) - processing happens via APIs
- Docker lives in the homelab/NAS, not locally

## Key Python packages available
- **Web/HTML**: flask, jinja2, beautifulsoup4, requests, httpx
- **Documents**: python-docx, openpyxl, python-pptx, Pillow
- **Data science**: pandas, numpy, matplotlib, seaborn, scikit-learn, jupyter
- **LLM providers**: anthropic, openai (OpenRouter-compatible), google-generativeai, litellm
- **Utilities**: pydantic, python-dotenv, rich, aiohttp

## Conventions
- Use `python -m pip` for package management (not bare `pip`)
- PATH refresh needed in new shells: Python at `AppData/Local/Programs/Python/Python312`
- Keep secrets in `.env` files (never commit)
