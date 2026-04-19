# LangChain Practice

This repository contains practice examples and experiments using [LangChain](https://python.langchain.com/) and [LangGraph](https://python.langchain.com/docs/langgraph). It demonstrates various core concepts, patterns, and integrations with different Large Language Models (LLMs).

## Project Structure

The codebase consists of Jupyter notebooks located in the `src/` directory, each focusing on a specific LangChain/LangGraph concept:

- `src/03-tools.ipynb`: Demonstrates how to equip agents with custom tools and functions.
- `src/04-messages.ipynb`: Explores message types (SystemMessage, HumanMessage, AIMessage) and prompt templates.
- `src/05-structured-output.ipynb`: Shows how to enforce structured JSON outputs from LLMs using Pydantic and LangChain's structured output parsers.
- `src/06-middleware.ipynb`: Examples of implementing middleware/interceptors in LangGraph for state management and logging.
- `src/07-human-in-loop-middleware.ipynb`: Demonstrates how to build "human-in-the-loop" workflows using LangGraph, pausing execution to ask for user approval or input.

## Dependencies

This project relies on several key libraries:
- `langchain` & `langchain-community`
- `langgraph`
- LLM Providers: `langchain-openai`, `langchain-groq`, `langchain-google-genai`
- Environment management: `python-dotenv`
- Notebook support: `ipykernel`

## Setup Instructions

### Prerequisites
- Python 3.13 or higher
- [uv](https://docs.astral.sh/uv/) (recommended) or `pip` for package management.

### Installation

1. **Clone the repository:**
   ```bash
   git clone <repository_url>
   cd langchain_practice
   ```

2. **Set up the environment:**

   If using `uv`:
   ```bash
   uv sync
   ```
   
   Alternatively, using `pip`:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows use: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Configure Environment Variables:**
   Create a `.env` file in the root directory and add your API keys for the providers you intend to use:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   GROQ_API_KEY=your_groq_api_key_here
   GOOGLE_API_KEY=your_google_api_key_here
   ```

4. **Run the notebooks:**
   Start Jupyter Notebook or use VS Code's notebook interface to explore the examples in the `src/` directory.

## License

[Add License Information Here]
