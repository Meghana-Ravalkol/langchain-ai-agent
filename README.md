# LangChain AI Agent with Gemini

This project demonstrates how to build a conversational AI agent using LangChain, LangGraph, and Google's Gemini model.

The agent supports:

- Tool calling
- Memory management
- Multi-turn conversations
- Thread-based chat sessions
- Gemini integration

---

## Features

### Custom Search Tool

A simple tool is created and provided to the agent.

```python
@tool
def search(query: str) -> str:
    """Search for information."""
    return f"Simulated results for: {query}"
```

### Gemini Integration

```python
LLM = ChatGoogleGenerativeAI(
    model="gemini-2.5-flash"
)
```

### Agent Creation

```python
agent = create_agent(
    model=LLM,
    tools=[search],
    checkpointer=InMemorySaver(),
)
```

### Conversation Memory

The project uses:

```python
InMemorySaver()
```

to maintain chat history during a conversation.

### Unique Thread IDs

Each conversation receives a unique UUID:

```python
uuid7()
```

This allows separate conversation sessions.

---

## Technologies Used

- Python
- LangChain
- LangGraph
- Gemini 2.5 Flash
- Tool Calling
- Agent Frameworks

---

## Installation

```bash
pip install -r requirements.txt
```

---

## Run

Open:

```bash
agent.ipynb
```

Run all cells and start chatting with the agent.

---

## Learning Outcomes

Through this project I learned:

- How AI agents differ from standard chatbots
- How to build tools for agents
- How memory works in agent systems
- How LangGraph manages conversations
- How Gemini integrates with LangChain
- How thread-based sessions work

---

## Author

Meghana Ravalkol