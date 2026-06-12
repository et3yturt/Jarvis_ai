Jarvis AI Chatbot

A simple desktop AI chatbot built with Python, Tkinter, and the Anthropic Claude API. The application provides a clean graphical user interface that allows users to chat with Claude in real time with streamed responses.

Features
Modern dark-themed GUI
Real-time streaming AI responses
Conversation history maintained during the session
Multi-threaded response handling to keep the UI responsive
Clear chat functionality
Enter key support for sending messages
Screenshot

Add a screenshot of your application here.

Requirements
Python 3.9+
Anthropic Python SDK

Install dependencies:

pip install anthropic
Setup
1. Get an Anthropic API Key

Create an account and generate an API key from Anthropic's developer dashboard.

2. Set Your API Key
Windows (PowerShell)
$env:ANTHROPIC_API_KEY="your_api_key_here"
Linux / macOS
export ANTHROPIC_API_KEY="your_api_key_here"
Running the Application

Run the chatbot with:

python main.py

The application window will open and you can begin chatting with Claude.

Project Structure
project/
│
├── main.py
├── README.md
└── requirements.txt
How It Works
User enters a message.
Message is added to the conversation history.
A background thread sends the conversation to Claude.
Claude's response is streamed back token-by-token.
The UI updates in real time without freezing.
Configuration

The system prompt can be modified here:

SYSTEM_PROMPT = "you are helpful ai assistant"

You can customize this prompt to change the assistant's personality and behavior.

Technologies Used
Python
Tkinter
Anthropic Claude API
Threading
Known Issues
The Clear Chat button currently uses:
self.chat_area.config(state='delete')

This should be replaced with:

self.chat_area.config(state='normal')
self.chat_area.delete("1.0", tk.END)
The imported statement:
from operator import truediv

is unused and can be removed.

Consider adding error handling for:
Missing API keys
Network failures
API rate limits
Future Improvements
Save chat history to files
Export conversations
Theme customization
Typing indicator
"clear chat" button




License

This project is open source and available under the MIT License.
<img width="437" height="496" alt="image" src="https://github.com/user-attachments/assets/693450cc-d97f-41d1-8c39-cc0be8ce9505" />



Author

Created as a Python GUI chatbot powered by Anthropic Claude.
