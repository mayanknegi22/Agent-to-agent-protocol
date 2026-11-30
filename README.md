::: {align="center"}
# 🤝 Agent-to-Agent Protocol (A2A)

### A Multi-Agent Travel Planning Demo Powered by Groq + LangChain

**Two AI agents. One conversation. A practical introduction to
agent-to-agent communication.**

```{=html}
<p>
```
`<img src="https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">`{=html}
`<img src="https://img.shields.io/badge/LLM-Groq-F55036?style=for-the-badge" alt="Groq">`{=html}
`<img src="https://img.shields.io/badge/Framework-LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain">`{=html}
`<img src="https://img.shields.io/badge/Protocol-A2A-6A5ACD?style=for-the-badge" alt="A2A">`{=html}
```{=html}
</p>
```
:::📌 Overview
This project demonstrates how independent AI agents can communicate with
one another using the Agent-to-Agent (A2A) protocol.

Instead of building one large agent that handles every task, this
project separates responsibilities between two agents:
- Weather Agent --- answers weather-related questions using a
  weather tool.
- Travel Agent --- plans a trip and communicates with the Weather
  Agent when it needs weather information.
The Travel Agent does not directly run the Weather Agent's tool. It
sends a request to the Weather Agent through the A2A interface, receives
the response, and uses that information in its travel-planning workflow.

The language models are accessed through Groq using LangChain's
ChatGroq integration.
🧠 How It Works
                 User
                   |
                   v
          +------------------+
          |   Travel Agent   |
          |  Trip planning   |
          +------------------+
                   |
                   | A2A request
                   v
          +------------------+
          |   Weather Agent  |
          | Weather lookup   |
          +------------------+
                   |
                   | Weather response
                   v
          +------------------+
          |   Travel Agent   |
          | Uses the weather |
          | in trip planning |
          +------------------+
                   |
                   v
             Final response
                   |
                   v
                  User
Request lifecycle
1. The Weather Agent is created with its weather tool and language
   model.
2. An A2A Agent Card describes the Weather Agent and the skill it
   provides.
3. The Weather Agent is exposed through an HTTP server.
4. The Travel Agent discovers the Weather Agent using its Agent Card.
5. When the Travel Agent needs weather information, it sends an A2A
   message.
6. The Weather Agent processes the request and returns a response.
7. The Travel Agent uses that response to prepare the trip-planning
   answer.
✨ Key Concepts Demonstrated
  Concept                             What it demonstrates
  AI Agents                       Separate agents with different
responsibilities

  Agent Card                      Describes an agent and the skills
it offers

  A2A communication               One agent requests a capability
from another agent

  HTTP server                     Makes the Weather Agent available
to an A2A client

  A2A client                      Discovers and communicates with the
remote agent

  Async execution                 Handles asynchronous agent
communication
Groq + LangChain                Runs the language models through
Groq
🛠️ Technology Stack
- Python --- application language
- Groq --- LLM inference provider
- LangChain --- agent creation and model integration
- A2A SDK --- agent discovery and communication
- Starlette --- HTTP application
- Uvicorn --- ASGI server
- HTTPX --- asynchronous HTTP client
- python-dotenv --- environment variable management
- uv --- Python project and dependency management
- Jupyter Notebook --- step-by-step demonstration
📁 Project Structure
A2A project/
│
├── a2a_groq_vs_code.ipynb   # Step-by-step A2A implementation
├── main.py                  # Python application entry point
├── README.md                # Project documentation
├── pyproject.toml           # Project metadata and dependencies
├── uv.lock                  # Locked dependency versions
├── .python-version          # Python version configuration
└── .gitignore               # Files excluded from Git
⚙️ Getting Started
1. Clone the repository
git clone https://github.com/mayanknegi22/Agent-to-agent-protocol.git
cd Agent-to-agent-protocol
2. Install Python
Use Python 3.12 for this project environment.

If Python 3.12 is not installed, you can install it using uv:
uv python install 3.12
3. Create and activate a virtual environment
uv venv --python 3.12
On Windows PowerShell:
.venv\Scripts\Activate.ps1
4. Install project dependencies
uv sync
If you are setting up the dependencies manually instead of using the
lock file:
uv add langchain langchain-groq a2a-sdk httpx python-dotenv uvicorn starlette ipykernel
5. Configure your Groq API key
Create a file named .env in the project root:
GROQ_API_KEY=your_groq_api_key_here
Get an API key from the Groq Console.

Important: Never commit your .env file or publish your API key.
The repository's .gitignore should exclude .env.
6. Open the notebook in VS Code
1. Open the project folder in VS Code.
2. Install the Python and Jupyter extensions if they are not
   already installed.
3. Open a2a_groq_vs_code.ipynb.
4. Select the project's .venv Python interpreter as the notebook
   kernel.
5. Run the cells in order, from top to bottom.
Note: The notebook uses asynchronous execution and starts a local
Weather Agent server. Keep the server-running session active while the
Travel Agent communicates with it. Run the notebook's cleanup cell
when you finish.

▶️ Running the Project
The notebook is the guided demonstration for this project. Follow its
cells in sequence:
- Set up the Groq model and environment.
- Create the Weather Agent and its tool.
- Define the Weather Agent Card.
- Start the Weather Agent server.
- Connect to it using the A2A client.
- Create the Travel Agent and its weather-request tool.
- Run the trip-planning examples.
- Shut down the server using the cleanup cell.
The Weather Agent server is configured to run locally at:
http://127.0.0.1:10001
🔐 Environment Variables
  Variable         Description
  GROQ_API_KEY   API key used to access Groq models

Keep credentials in .env and out of source control.
🎯 What I Learned
Through this project, I explored:
- How to split responsibilities across multiple AI agents.
- How an agent can expose its capabilities through an Agent Card.
- How one agent can discover and call another agent.
- How A2A communication works over HTTP.
- How asynchronous Python supports agent-to-agent requests.
- How to integrate Groq models with LangChain agents.
🚀 Possible Next Improvements
- Replace the demonstration weather data with a live weather API.
- Add more specialized agents, such as hotel and flight agents.
- Add stronger input validation and error handling.
- Add logging and tracing for agent-to-agent requests.
- Add automated tests for the A2A communication flow.
- Add deployment configuration for running agents as separate
  services.
👨‍💻 Author
Mayank Negi
- GitHub: @mayanknegi22
::: {align="center"}
**Built to learn, experiment, and understand multi-agent AI systems.**

⭐ If you find this project useful, consider giving the repository a
star.
:::