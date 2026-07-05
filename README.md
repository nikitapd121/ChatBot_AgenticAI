# ChatBot_AgenticAI
# LangGraph Chatbot

A simple conversational AI chatbot built using LangGraph, LangChain, Google Gemini, and Streamlit.

The goal of this project was to understand how LangGraph manages state, conversation flow, and memory while building a chatbot from scratch instead of relying on pre-built frameworks.

## What it does

- Accepts user input through a Streamlit interface
- Sends messages to Google Gemini 2.5 Flash
- Maintains conversation history using LangGraph memory
- Displays responses in a simple chat UI

## Project Structure

```
.
├── langgraph_backend.py
├── streamlit_frontend.py
├── requirements.txt
├── .env
└── README.md
```

## Getting Started

Clone the repository:

```bash
git clone https://github.com/your-username/langgraph-chatbot.git
cd langgraph-chatbot
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it:

Windows

```bash
venv\Scripts\activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file and add your Gemini API key.

```text
GOOGLE_API_KEY=your_api_key
```

Run the application:

```bash
streamlit run streamlit_frontend.py
```

## Built With

- Python
- LangGraph
- LangChain
- Google Gemini
- Streamlit

## What I Learned

While building this project, I explored:

- Graph-based application design using LangGraph
- Managing conversational state
- Checkpoint-based memory
- Integrating Google Gemini with LangChain
- Building a simple frontend using Streamlit

## Possible Improvements

There are several features that could be added in the future:

- Tool calling
- Retrieval-Augmented Generation (RAG)
- Persistent database memory
- Chat history export
- File upload support
- Multiple conversation threads

## Screenshot

_Add a screenshot of the chatbot here._

## License

This project is available under the MIT License.
