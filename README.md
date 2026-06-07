# ResearchMind: Multi-Agent AI Research System

<div align="center">

**An intelligent research automation platform leveraging multiple AI agents to conduct comprehensive research, synthesize information, and generate polished research reports.**

![ResearchMind Banner](assests/img1.png)

</div>

---

## 📋 Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [System Requirements](#system-requirements)
- [Quick Start](#quick-start)
  - [Installation](#installation)
  - [Configuration](#configuration)
  - [Running the Application](#running-the-application)
- [Usage Guide](#usage-guide)
  - [Web Interface](#web-interface)
  - [Command Line](#command-line-interface)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [Output & Results](#output--results)
- [API Configuration](#api-configuration)
- [Performance & Optimization](#performance--optimization)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

ResearchMind is a sophisticated multi-agent research automation system designed to streamline the research process. It orchestrates four specialized AI agents that collaborate seamlessly to search the web, extract relevant information, synthesize findings into comprehensive reports, and provide critical evaluation—all without human intervention.

### Why ResearchMind?

- **Fully Automated**: From research to report generation in minutes
- **Multi-Agent Collaboration**: Specialized agents working in harmony
- **High-Quality Output**: Structured, well-researched, professionally formatted reports
- **Flexible Interface**: Choose between web UI or command-line
- **Cost-Effective**: Uses GitHub's free OpenAI inference endpoint
- **Transparent Process**: Real-time visibility into each pipeline stage

---

## Key Features

✨ **Four Coordinated AI Agents**
- **Search Agent**: Finds recent, reliable information using Tavily Search API
- **Reader Agent**: Extracts and cleans content from web pages
- **Writer Agent**: Synthesizes information into structured research reports
- **Critic Agent**: Evaluates quality and provides improvement suggestions

🎨 **Beautiful Web Interface**
- Modern, responsive Streamlit-based UI
- Real-time pipeline status visualization
- Download research reports in Markdown format
- Example research topics for quick start

⚙️ **Robust Architecture**
- Automatic rate limiting and retry logic
- 3-second delays between API calls
- Error handling and fallback mechanisms
- Session state management

📊 **Comprehensive Output**
- Search results with URLs and snippets
- Extracted web content
- Formatted research reports
- Critical feedback and scoring

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    User Input (Topic)                        │
└────────────────────────┬────────────────────────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        v                v                v
    ┌────────────┐  ┌──────────────┐  ┌──────────────┐
    │   Web UI   │  │  CLI Tool    │  │   Pipeline   │
    └────────────┘  └──────────────┘  └──────────────┘
        │                │                │
        └────────────────┼────────────────┘
                         │
        ┌────────────────v────────────────┐
        │   LangChain Agent Orchestration │
        └────────────────┬────────────────┘
                         │
    ┌────────────┬───────┼───────┬──────────────┐
    │            │       │       │              │
    v            v       v       v              v
┌────────┐  ┌──────┐ ┌──────┐ ┌──────┐    ┌──────────┐
│ Search │  │Tavily│ │HTTP  │ │OpenAI│    │ GitHub   │
│ Agent  │→ │API   │ │Client│ │gpt-4o│ ← │ Token    │
└────────┘  └──────┘ └──────┘ └──────┘    └──────────┘
                         │
    ┌────────────┬───────┼───────┬──────────────┐
    │            │       │       │              │
    v            v       v       v              v
┌────────┐  ┌──────┐ ┌──────┐ ┌──────┐    ┌──────────┐
│ Reader │  │HTML  │ │Writer│ │Critic│    │ Research │
│ Agent  │→ │Parse │ │Chain │ │Chain │ ← │ Report   │
└────────┘  └──────┘ └──────┘ └──────┘    └──────────┘
                         │
        ┌────────────────v────────────────┐
        │        Final Output              │
        │  - Report (Markdown)             │
        │  - Score & Feedback              │
        │  - Source References             │
        └─────────────────────────────────┘
```

### Agent Pipeline

1. **Search Agent** queries Tavily for top 5 results
2. **Reader Agent** scrapes the most relevant URL
3. **Writer Agent** synthesizes search + scraped content into a structured report
4. **Critic Agent** evaluates the report and provides feedback

---

## System Requirements

- **Python**: 3.8 or higher
- **Operating System**: Windows, macOS, or Linux
- **RAM**: Minimum 2GB (4GB recommended)
- **Internet Connection**: Required for API calls
- **API Keys**:
  - GitHub Token (free, for OpenAI inference endpoint)
  - Tavily Search API Key (free tier available)

---

## Quick Start

### Installation

1. **Clone the repository**:
```bash
git clone <repository-url>
cd ResearchMind
```

2. **Create a Python virtual environment**:
```bash
# Windows
python -m venv venv
venv\Scripts\Activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

3. **Install dependencies**:
```bash
pip install -r requirements.txt
```

### Configuration

1. **Create a `.env` file** in the project root (or copy from `.env.example`):
```bash
cp .env.example .env
```

2. **Obtain API Keys**:

   **GitHub Token** (Free OpenAI Inference Endpoint):
   - Go to https://github.com/settings/tokens
   - Click "Generate new token"
   - Select scope: `read:packages`
   - Copy the token

   **Tavily Search API Key** (Free):
   - Sign up at https://tavily.com
   - Navigate to your dashboard
   - Copy your API key

3. **Add credentials to `.env`**:
```env
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxx
TAVILY_API_KEY=tvly-xxxxxxxxxxxxxxxxxxxxxxxx
```

### Running the Application

#### Option 1: Web Interface (Recommended)

```bash
streamlit run app.py
```

The interface will open at `http://localhost:8501`

#### Option 2: Command Line

```bash
python pipeline.py
```

Enter your research topic when prompted.

---

## Usage Guide

### Web Interface

The Streamlit web interface provides a modern, interactive experience:

![Research Interface](assests/img2.png)

**Steps:**

1. Enter your research topic in the input field
2. Click "⚡ Run Research Pipeline"
3. Watch the pipeline progress in real-time:
   - 🔍 Search Agent finds sources
   - 📄 Reader Agent extracts content
   - ✍️ Writer compiles the report
   - 🧐 Critic evaluates quality
4. View results in expandable panels
5. Download the report as Markdown

**Example Topics:**
- "Quantum Computing Applications in Healthcare"
- "Recent Breakthroughs in CRISPR Gene Therapy"
- "The Future of Renewable Energy in 2025"
- "AI Safety and Alignment Research"

### Command Line Interface

```bash
$ python pipeline.py

==================================================
Enter a research topic: Machine Learning in Agriculture
==================================================

==================================================
Step 1 - Search Agent is working ...
==================================================

Search result: Title: AI in Farming...
...

==================================================
Step 2 - Reader Agent is scraping top resources ...
==================================================

Scraped content: Machine learning is revolutionizing agriculture...
...

==================================================
Step 3 - Writer is drafting the report ...
==================================================

Final Report:
# Research Report: Machine Learning in Agriculture

## Introduction
...

==================================================
Step 4 - Critic is reviewing the report
==================================================

Critic report:
Score: 8.5/10
Strengths:
- Well-researched...
```

---

## Project Structure

```
Multi-Agent-AI-Research-System-main/
│
├── agents.py                 # Agent definitions & LLM configuration
│                             # - Search Agent
│                             # - Reader Agent
│                             # - Writer Chain
│                             # - Critic Chain
│
├── pipeline.py               # Main research workflow orchestration
│                             # Runs all 4 agents sequentially
│
├── tools.py                  # Search and scraping utilities
│                             # - Tavily web_search tool
│                             # - BeautifulSoup scrape_url tool
│
├── app.py                    # Streamlit web interface
│                             # Beautiful UI with real-time feedback
│
├── requirements.txt          # Python dependencies
│                             # LangChain, Streamlit, Tavily, etc.
│
├── .env                      # Environment variables (local, not in git)
│                             # API credentials
│
├── .env.example              # Example .env template
│                             # Copy this to create .env
│
├── .gitignore                # Git ignore patterns
│
├── assests/                  # Static assets
│   ├── img1.png             # Architecture/feature image
│   └── img2.png             # Interface/workflow image
│
└── README.md                 # This file
```

---

## How It Works

### Detailed Pipeline Flow

**Phase 1: Discovery** (Search Agent)
- Takes user's research topic
- Queries Tavily with optimized search query
- Retrieves top 5 relevant sources
- Extracts title, URL, and snippet from each

**Phase 2: Extraction** (Reader Agent)
- Receives search results
- Selects most relevant URL
- Fetches the webpage
- Removes boilerplate (scripts, styles, nav, footer)
- Extracts clean text content (up to 3000 characters)

**Phase 3: Synthesis** (Writer Agent)
- Receives search results + scraped content
- Crafts comprehensive research report
- Structures output as:
  - Introduction
  - Key Findings (minimum 3 points)
  - Conclusion
  - Source References
- Uses professional, academic tone

**Phase 4: Evaluation** (Critic Agent)
- Reviews generated report
- Scores on quality (0-10)
- Identifies strengths
- Suggests areas for improvement
- Provides single-line verdict

### Code Example

```python
from pipeline import run_research_pipeline

# Run the complete pipeline
results = run_research_pipeline("Artificial Intelligence in Healthcare")

# Access results
print("Search Results:", results["search_results"])
print("Scraped Content:", results["scraped_content"])
print("Report:", results["report"])
print("Feedback:", results["feedback"])
```

---

## Output & Results

The system generates:

### 1. Search Results
```
Title: [Article Title]
URL: [Link to source]
Snippet: [Preview text up to 300 chars]
```

### 2. Scraped Content
```
[Full extracted text from webpage]
[Up to 3000 characters]
[Cleaned of ads, scripts, navigation]
```

### 3. Research Report
```markdown
# [Topic] Research Report

## Introduction
[Overview of the topic]

## Key Findings
1. [Finding 1 with details]
2. [Finding 2 with details]
3. [Finding 3+ with details]

## Conclusion
[Summary and implications]

## Sources
- [Source 1]
- [Source 2]
- [Source 3]
```

### 4. Critical Feedback
```
Score: 7.5/10

Strengths:
- Well-structured and easy to follow
- Good use of recent sources
- Clear key findings

Areas to Improve:
- Add more specific examples
- Include statistical data where possible
- Expand conclusion with future implications

One line verdict:
Solid research report with good structure; could benefit from deeper analysis and more data points.
```

---

## API Configuration

### GitHub Token Setup

The system uses GitHub's free OpenAI inference endpoint (via `openai/gpt-4o-mini`):

**Advantages:**
- Free tier available
- No credit card required
- No usage limits for light usage
- Access to GPT-4o mini model

**Obtaining Token:**
1. Go to https://github.com/settings/tokens
2. Select "Generate new token (classic)"
3. Choose scope: `read:packages`
4. Set expiration: 7 days or longer
5. Generate and copy token

### Tavily Search API

**Free Tier Includes:**
- 100 searches per month
- Basic search functionality
- JSON response format

**Getting Started:**
1. Sign up at https://tavily.com
2. Navigate to dashboard
3. Copy API key
4. Add to `.env` as `TAVILY_API_KEY`

### Customizing the Model

To modify the LLM configuration in `agents.py`:

```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    model="openai/gpt-4o-mini",  # Currently using gpt-4o-mini
    api_key=os.getenv("GITHUB_TOKEN"),
    base_url="https://models.github.ai/inference",
    temperature=0,              # Set to 0 for deterministic output
    max_retries=3,              # Automatic retries on failure
)
```

---

## Performance & Optimization

### Typical Execution Time

```
Search Agent:     30-60 seconds
Reader Agent:     20-40 seconds
Writer Agent:     30-90 seconds
Critic Agent:     20-50 seconds
───────────────────────────────
Total:            2-4 minutes
```

### Optimization Tips

1. **Reduce API Delays**
   - Modify sleep duration in `pipeline.py` (currently 3 seconds)
   - Risk: Higher rate limit errors

2. **Cache Results**
   - Implement result caching for repeated topics
   - Reduces API calls

3. **Parallel Agents** (Future Enhancement)
   - Run search + reader in parallel after initial search
   - Potential 30% time savings

4. **Model Selection**
   - Current: `gpt-4o-mini` (balanced quality/speed)
   - Consider switching if available

### Rate Limiting Considerations

- Tavily: 100 searches/month (free tier)
- GitHub OpenAI: No strict limits for light usage
- Built-in 3-second delays between steps
- Automatic exponential backoff on failure

---

## Troubleshooting

### Common Issues

**Error: "API key not found"**
```
Solution: Verify .env file exists and contains GITHUB_TOKEN and TAVILY_API_KEY
Check: cat .env  # or type .env on Windows
```

**Error: "Rate limit exceeded (HTTP 429)"**
```
Solution 1: Increase sleep duration in pipeline.py
Solution 2: Wait 30 minutes before retrying
Solution 3: Reduce search scope
```

**Error: "Connection timeout"**
```
Solution: Check internet connection
Verify: ping -c 1 google.com
Retry after 2 minutes
```

**Error: "BeautifulSoup parse error"**
```
Solution: Automatic fallback triggers
The reader agent handles most edge cases
Try a different search topic if specific URL fails
```

**Streamlit: "No module named 'streamlit'"**
```
Solution: Reinstall dependencies
pip install -r requirements.txt --force-reinstall
```

### Debug Mode

Add debugging to pipeline.py:

```python
import logging
logging.basicConfig(level=logging.DEBUG)

# Now all LangChain operations log in detail
```

---

## Contributing

We welcome contributions! Please follow these guidelines:

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/your-feature`
3. **Make changes** and test thoroughly
4. **Commit with clear messages**: `git commit -m "Add: detailed description"`
5. **Push to your fork**: `git push origin feature/your-feature`
6. **Submit a Pull Request** with description of changes

### Code Style

- Use consistent formatting (4 spaces indentation)
- Add docstrings to functions
- Follow PEP 8 guidelines
- Test before submitting PR

### Ideas for Improvement

- [ ] Multi-language support
- [ ] Custom prompt templates
- [ ] Result caching system
- [ ] Batch processing mode
- [ ] Enhanced error recovery
- [ ] Custom output formats (PDF, HTML)
- [ ] Report templates
- [ ] Comparison mode (multiple topics)

---

## License

This project is provided as-is for educational and research purposes. Please refer to the LICENSE file for complete terms.

---

## Support & Resources

- **Issues**: Report bugs on GitHub Issues
- **Documentation**: See README.md and inline code comments
- **LangChain Docs**: https://python.langchain.com/
- **Streamlit Docs**: https://docs.streamlit.io/
- **Tavily API**: https://tavily.com/api/

---

<div align="center">

**Built with ❤️ using LangChain, Streamlit, and Open-Source AI**

*ResearchMind: Democratizing AI-Powered Research*

</div>
