🤝 Agent-to-Agent Protocol (A2A)
A Multi-Agent Travel Planning Demo with Groq and LangChain
Two AI agents. One conversation.
A hands-on project demonstrating how independent AI agents can discover and communicate with each other using the Agent-to-Agent (A2A) protocol.

<p align="left">
  <img src="https://img.shields.io/badge/Python-3.12+-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.12+">
  <img src="https://img.shields.io/badge/LLM-Groq-F55036?style=flat-square" alt="Groq">
  <img src="https://img.shields.io/badge/Framework-LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain">
  <img src="https://img.shields.io/badge/Protocol-A2A-6A5ACD?style=flat-square" alt="A2A">
</p>📖 Table of Contents
- Overview
- Architecture
- How the Workflow Runs
- Key Concepts
- Tech Stack
- Project Structure
- Getting Started
- Running the Notebook
- Environment Variables
- What I Learned
- Future Improvements
- Author
📌 Overview
This project demonstrates how two independent AI agents can work together through the Agent-to-Agent (A2A) protocol.

Rather than placing every responsibility inside one agent, the project separates the work:
Agent	Responsibility
🌦️ Weather Agent	Handles weather-related questions using a weather tool.
✈️ Travel Agent	Plans a trip and contacts the Weather Agent when it needs weather information.


The Travel Agent does not directly execute the Weather Agent's tool. It sends a request through the A2A interface, receives the Weather Agent's response, and uses that information in its travel-planning workflow.

The language models are accessed through Groq, using LangChain's ChatGroq integration.
🏗️ Architecture
The high-level communication flow:
```mermaid
flowchart TD
    U([User]) --> T[Travel Agent]
    T -->|A2A request| W[Weather Agent]
    W -->|Weather response| T
    T --> R[Trip-planning response]
    R --> U
```
The important idea: each agent has its own responsibility. The A2A protocol provides the communication layer that allows the Travel Agent to use the Weather Agent's capability.
🔄 How the Workflow Runs
1. The Weather Agent is created with its weather tool and language model.
2. An Agent Card describes the Weather Agent and the skill it provides.
3. The Weather Agent is exposed through a local HTTP server.
4. The Travel Agent discovers the Weather Agent using its Agent Card.
5. When weather information is needed, the Travel Agent sends an A2A message.
6. The Weather Agent processes the request and returns a response.
7. The Travel Agent uses that response to prepare the trip-planning answer.
🧩 Key Concepts
Concept	What it demonstrates
AI agents	Separate agents with different responsibilities
Agent Card	Describes an agent and the skills it offers
A2A communication	One agent requests a capability from another agent
HTTP server	Makes the Weather Agent available to an A2A client
A2A client	Discovers and communicates with the Weather Agent
Async execution	Supports asynchronous agent communication
Groq + LangChain	Connects the agents to language models through Groq


🛠️ Tech Stack
Technology	Purpose
Python	Main programming language
Groq	LLM inference provider
LangChain	Agent creation and model integration
A2A SDK	Agent discovery and communication
Starlette	HTTP application
Uvicorn	ASGI server
HTTPX	Asynchronous HTTP client
python-dotenv	Environment variable management
uv	Python project and dependency management
Jupyter Notebook	Step-by-step project demonstration


📁 Project Structure
Agent-to-agent-protocol/
│
├── a2a_groq_vs_code.ipynb   # Step-by-step A2A implementation
├── main.py                  # Python application entry point
├── README.md                # Project documentation
├── pyproject.toml           # Project metadata and dependencies
├── uv.lock                  # Locked dependency versions
├── .python-version          # Python version configuration
└── .gitignore               # Files excluded from Git
🚀 Getting Started
1. Clone the repository
git clone https://github.com/mayanknegi22/Agent-to-agent-protocol.git
cd Agent-to-agent-protocol
2. Set up Python
This project environment uses Python 3.12.

If Python 3.12 is not installed, install it with uv:
uv python install 3.12
3. Create a virtual environment
uv venv --python 3.12
Activate it in Windows PowerShell:
.venv\Scripts\Activate.ps1
4. Install dependencies
Install the dependencies recorded in the project lock file:
uv sync
If you are setting up dependencies manually instead, use:
uv add langchain langchain-groq a2a-sdk httpx python-dotenv uvicorn starlette ipykernel
5. Add your Groq API key
Create a .env file in the project root:
GROQ_API_KEY=your_groq_api_key_here
Get your API key from the Groq Console.
🔒 Keep your API key private. Do not commit .env or publish your key. Make sure .env is listed in .gitignore.

▶️ Running the Notebook
The notebook is the guided walkthrough for this project.
1. Open the project folder in Visual Studio Code.
2. Install the Python and Jupyter extensions, if needed.
3. Open a2a_groq_vs_code.ipynb.
4. Select the Python interpreter from the project's .venv as the notebook kernel.
5. Run the notebook cells in order, from top to bottom.
The notebook walks through:
- Configuring the Groq model and environment.
- Creating the Weather Agent and its tool.
- Defining the Weather Agent Card.
- Starting the Weather Agent server.
- Connecting through the A2A client.
- Creating the Travel Agent and its weather-request tool.
- Running the trip-planning examples.
- Shutting down the server with the cleanup cell.
The Weather Agent server runs locally at:
http://127.0.0.1:10001
Note: The notebook uses asynchronous execution and starts a local server. Keep the server-running session active while the Travel Agent communicates with it. Run the notebook's cleanup cell when you finish.

🔐 Environment Variables
Variable	Description
GROQ_API_KEY	API key used to access Groq models


Store credentials in .env and keep that file out of source control.
🎓 What I Learned
Working through this project helped me explore:
- Splitting responsibilities across multiple AI agents.
- Describing agent capabilities through an Agent Card.
- Discovering and calling another agent.
- Communicating between agents over HTTP using A2A.
- Using asynchronous Python for agent-to-agent requests.
- Integrating Groq models with LangChain agents.
🛣️ Future Improvements
- Replace the demonstration weather data with a live weather API.
- Add specialized agents, such as hotel and flight agents.
- Improve input validation and error handling.
- Add logging and tracing for agent-to-agent requests.
- Add automated tests for the A2A communication flow.
- Add deployment configuration for running agents as separate services.
👨‍💻 Author
Mayank Negi
- GitHub: @mayanknegi22
<div align="center">Built to learn, experiment, and understand multi-agent AI systems.

⭐ If you find this project useful, consider giving the repository a star.
</div>