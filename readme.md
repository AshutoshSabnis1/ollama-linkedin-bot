Local Ollama Chatbot — Quiet Version

A local chatbot interface using Ollama (llama3.2) to answer questions about Ashutosh Sabnis’ career, skills, and background. The bot also supports Pushover notifications for logging contact requests or unknown questions.

Features

Local AI chat using Ollama llama3.2.
Integrates LinkedIn PDF and summary.txt for context-aware answers.
Automatic detection of emails and contact requests.
Logs unknown questions for future reference.
Sends optional Pushover notifications.
Gradio-based web UI for chat interactions.
Quiet logging for third-party libraries (no verbose ollama or urllib3 logs).

How It Works

Loads LinkedIn PDF and summary.txt to provide context.
Constructs a system prompt for the Ollama model.
Detects if the user is sharing an email or requesting contact and logs it via record_user_details.
Calls the local Ollama model for generating replies.
Parses potential JSON tool calls for structured logging.
Automatically logs unknown questions if the model cannot answer.

Gemini vs. Ollama (llama3.2)

Gemini (Google’s API)
Built to follow instructions more strictly.
When you say “Only use my LinkedIn and summary,” Gemini usually respects that and answers “I don’t know” if the info isn’t there.
It has function calling / tool enforcement features (like OpenAI) that make it easier to control behavior.
Ollama local models (like llama3.2)
Great at generating text, but don’t have those “hard guardrails.”
By default, they always try to say something, even when they shouldn’t.
Instead of saying “I don’t know,” they may hallucinate (make something up).

Why Gemini feels “correct”

Gemini is trained and fine-tuned with alignment data (“don’t make things up when told not to”).
It understands your system prompt more literally.
Ollama’s llama3.2 is more of a raw model — it listens, but if your rules conflict with its habit of answering, it often ignores the rules.

Analogy

Gemini = a disciplined student who follows the teacher’s rules. ✋
Llama3.2 = a very talkative kid who wants to answer every question, even if he has to guess. 🗣️

Use a template
Create a file like .env.example:

PUSHOVER_USER=your_pushover_user_key
PUSHOVER_TOKEN=your_pushover_app_token

Users can copy it to .env and fill in their own keys.
Link to Pushover - https://pushover.net/
Link to Gemini if you want to use =  https://ai.google.dev/gemini-api/docs/api-key