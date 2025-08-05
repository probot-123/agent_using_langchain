# LangChain Agents Project

This project demonstrates the implementation of intelligent agents using LangChain, showcasing how to create agents that can perform complex tasks by combining multiple tools and reasoning capabilities.

## 🚀 Features

- **ReAct Agent**: Implements the ReAct (Reasoning and Acting) agent pattern for intelligent task execution
- **Multi-Tool Integration**: Combines search capabilities with weather data retrieval
- **DuckDuckGo Search**: Real-time web search functionality
- **Weather API Integration**: Current weather data retrieval for any city
- **OpenAI Integration**: Powered by OpenAI's language models for natural language understanding

## 📋 Prerequisites

- Python 3.8+
- OpenAI API key
- WeatherStack API key (optional, for weather functionality)

## 🛠️ Installation

1. **Clone the repository:**

   ```bash
   git clone <repository-url>
   cd agent_using_langchain
   ```

2. **Install required dependencies:**

   ```bash
   pip install langchain-openai langchain-community langchain-core requests duckduckgo-search
   ```

3. **Set up environment variables:**
   Create a `.env` file in the project root and add your API keys:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   WEATHER_API_KEY=your_weatherstack_api_key_here
   ```

## 🎯 Usage

### Running the Jupyter Notebook

1. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

2. Open `agents_in_langchain.ipynb`

3. Run all cells to see the agent in action

### Example Usage

The agent can handle complex queries like:

- "Find the capital of Madhya Pradesh, then find its current weather condition"

The agent will:

1. Search for the capital city (Bhopal)
2. Retrieve current weather data for that city
3. Provide a comprehensive response

## 🔧 Configuration

### Tools Available

1. **DuckDuckGo Search Tool**: Performs real-time web searches
2. **Weather Data Tool**: Fetches current weather information for any city

### Agent Setup

The project uses the ReAct agent pattern with:

- **LLM**: OpenAI's ChatOpenAI
- **Prompt**: Standard ReAct prompt from LangChain Hub
- **Tools**: Search and weather data retrieval
- **Executor**: AgentExecutor for streamlined execution

## 📁 Project Structure

```
agent_using_langchain/
├── agents_in_langchain.ipynb    # Main Jupyter notebook
├── README.md                    # This file
└── .env                        # Environment variables (create this)
```

## 🔍 How It Works

1. **Tool Definition**: Custom tools are created using the `@tool` decorator
2. **Agent Creation**: ReAct agent is created with the specified tools and LLM
3. **Prompt Engineering**: Uses the standard ReAct prompt for reasoning and action
4. **Execution**: AgentExecutor handles the interaction flow
5. **Response**: Returns structured responses with reasoning steps

## 🛡️ Security Notes

- Never commit your API keys to version control
- Use environment variables for sensitive information
- The weather API key is optional but recommended for full functionality

