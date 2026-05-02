# CrewAI Procurement Agent

This project demonstrates an automated procurement workflow using **CrewAI**, **Tavily**, and **Scrapegraph**. It orchestrates a crew of AI agents to search for, extract details about, and compare products across various e-commerce websites, ultimately generating a comprehensive procurement report.

## Overview

The notebook (`AI-Agent.ipynb`) sets up a sequential process involving four specialized AI agents to help a company find the best deals on a specific product (e.g., a coffee machine for the office).

### The Crew (Agents)

1. **Search Queries Recommendation Agent**: 
   - **Goal**: Generate a targeted list of search queries based on the requested product, target country, and preferred e-commerce websites (Amazon, Jumia, Noon).
   - **Output**: A JSON array of optimized search queries.

2. **Search Engine Agent**:
   - **Goal**: Execute the generated queries using the **Tavily** search engine.
   - **Tool**: `search_engine_tool` (Custom Tavily implementation)
   - **Output**: A JSON object containing relevant, high-confidence search results pointing to individual product pages.

3. **Web Scraping Agent**:
   - **Goal**: Extract detailed product information (title, image URL, current/original prices, discount percentage, specifications) from the identified product pages using **Scrapegraph**.
   - **Tool**: `web_scraping_tool` (Custom Scrapegraph implementation)
   - **Output**: A JSON object containing structured data for the top recommended products, including AI-generated recommendation notes and rankings.

4. **Procurement Report Author Agent**:
   - **Goal**: Synthesize the extracted data into a professional, Bootstrap-styled HTML procurement report.
   - **Output**: An HTML document featuring an executive summary, methodology, detailed findings, analysis, and final recommendations.

## Prerequisites

To run this notebook, you need the following API keys configured in your environment (e.g., Google Colab secrets if running in Colab):

- `openai-colab`: OpenAI API key (for `gpt-4o`).
- `agentops-colab`: AgentOps API key (for monitoring and tracing).
- `tvly-search`: Tavily API key (for web search).
- `scrapegraph`: Scrapegraph API key (for smart web scraping).

## Installation

The notebook installs the required dependencies:

```bash
pip install -qU crewai[tools,agentops]==0.114.0
pip install -qU tavily-python scrapegraph-py
```

## Usage

1. Open the `AI-Agent.ipynb` notebook.
2. Ensure your API keys are set up correctly in the environment (as `userdata` if using Google Colab, or environment variables).
3. Run the cells sequentially.
4. The final cell kicks off the crew with specific inputs (e.g., looking for a "coffee machine for the office" in "Egypt" across specific websites).
5. The agents will execute their tasks sequentially, saving intermediate JSON results and the final HTML report in the `./ai-agent-output` directory.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
