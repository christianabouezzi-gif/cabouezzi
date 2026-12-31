# Lola — Personal AI Assistant

**An ongoing personal engineering project focused on building a more useful, natural, and personalized AI assistant.**

Lola is a voice and text assistant that runs primarily on my own computer. I am developing her to understand everyday conversations, remember useful information, help with projects, and complete tasks through simple spoken requests.

My goal is to make her feel less like a chatbot and more like an assistant that can understand context, adapt to my needs, and help me throughout the day.

> This folder is a public project overview. Lola's source code and personal data are kept private.

## How Lola works

```mermaid
flowchart TD
    A[You speak] --> B[Speech recognition]
    B --> C[Lola understands your request]
    T[You type] --> C
    C --> D[Local AI model]
    D <--> E[Memory and knowledge]
    D <--> F[Tools and information lookup]
    D --> G[Response]
    G --> H[Spoken or written answer]
```

1. **Listening:** Lola listens for her name and converts spoken words into text. She also accepts typed messages.
2. **Understanding:** Her system decides whether the request is a conversation, question, or task.
3. **Thinking:** A local AI model works out an answer, using more reasoning time for difficult questions when needed.
4. **Remembering:** Lola retrieves relevant information from previous conversations and saved facts.
5. **Taking action:** She can use dedicated tools for tasks such as setting reminders, controlling lights, or looking up information.
6. **Responding:** Lola returns a written answer or speaks it using a generated voice.

## What Lola can do today

| Capability | Example |
| --- | --- |
| Conversation | Ask a question and continue with a follow-up. |
| Memory | Recall a detail from a previous conversation. |
| Reminders and timers | "Remind me in 30 minutes to check my project." |
| Smart-home control | "Turn the lights on." |
| Information retrieval | Ask about a recent sports game or another changing fact. |
| Engineering assistance | Get help with circuit calculations, simulations, and troubleshooting. |
| Typed chat | Use a text interface instead of speaking. |

These systems are implemented and are still being refined. Features may depend on the computer, connected devices, and available online services.

## A look inside Lola

These screenshots show Lola's actual interfaces running in demo mode with fictional data. The neural map uses Lola's built-in synthetic demo graph. No personal conversations or real account information are shown.

### Typed chat

![Screenshot of Lola's typed chat in demo mode with a sample signal-processing study conversation](images/chat-actual.jpg)

Lola also works through a text-based chat. It uses the same assistant system and memory as the voice interface, so I can hold a longer conversation or ask for help with an engineering problem.

### Agent hub

![Actual Lola agent hub in demo mode, with the central orb, specialist tools, and activity feed](images/hub-actual.jpg)

The hub represents the different tools that Lola can use. Instead of asking the language model to do every task, Lola can direct a request to a specialized part of the system, such as lights, reminders, research, or circuit simulation.

### Neural map

**Brain view**

![Actual Lola neural map in brain view with fictional topic clusters](images/neural-brain-actual.jpg)

**Web view**

![Actual Lola neural map in web view with topic clusters and highlighted relationships](images/neural-web-actual.jpg)

The neural map visualizes how stored information connects. Each node represents a conversation, idea, topic, or other item; a line shows a relationship. This is a memory-network visualization, not a view of the neural network weights inside the language model. The example shown contains 1,068 fictional nodes and 4,792 connections. The Brain and Web views display the same underlying memory network in different layouts.

## How Lola remembers

An AI model does not automatically remember everything from previous conversations. I built a memory system to retrieve useful information when Lola needs it.

- **Saved facts:** Stores individual details and updates them when information changes.
- **RAG (retrieval-augmented generation):** Searches previous conversations for relevant information, then gives it to the AI model before it answers.
- **Knowledge graph:** Connects related information, such as a project, the tools used for it, and its goals.
- **Memory manager:** Decides which of these sources is most useful for the current conversation.

For example, if I mention a new project and ask about it later, Lola can retrieve the relevant information instead of requiring me to explain everything again. She also supports correcting and forgetting remembered information.

I am experimenting with **GraphRAG**, a technique that combines connected information with retrieval to help answer broader questions. It is currently a memory-benchmark experiment rather than a default feature.

## Technology

| Technology | What it does |
| --- | --- |
| Python | Connects and manages the different parts of Lola. |
| Ollama | Runs AI models locally on the computer. |
| Local language models | Understand questions and generate responses. |
| Faster-Whisper | Converts speech into text. |
| Kokoro | Converts text into spoken responses. |
| Codex | Provides optional assistance with difficult questions and information lookup. |

Lola is designed to work locally first, rather than depend on paid API calls for ordinary conversations. Some lookups and selected assistance use online services. Privacy safeguards are part of the design, and improving them remains an ongoing goal.

## How I test Lola

I use automated tests and real conversations to find problems before making changes. For memory testing, I compare several approaches using the same AI model and fictional conversations, without using personal chat history as the benchmark data.

I evaluate:

- **Accuracy:** Does Lola provide the correct answer?
- **Memory:** Can she find relevant information and distinguish old facts from updated ones?
- **Reasoning:** Can she connect information and solve problems?
- **Speed:** How long does she take to respond?
- **Reliability:** Does she behave correctly when information is missing or a tool fails?

## Future improvements

- [ ] Make conversations more natural and improve follow-up understanding.
- [ ] Improve speech recognition in noisy environments and reduce false wake-ups.
- [ ] Strengthen long-term memory and prevent incorrect or outdated memories.
- [ ] Evaluate GraphRAG and other memory approaches against the existing system.
- [ ] Improve reasoning, fact-checking, and handling of uncertain answers.
- [ ] Expand engineering and productivity tools.
- [ ] Reduce response delays and make local models more efficient.
- [ ] Improve privacy controls, automated testing, and reliable 24/7 operation.

## Project goals

Through Lola, I am exploring how speech processing, AI models, information retrieval, automation, and software testing can work together as one system. The project is a continuous learning experience, and I plan to improve Lola through measurable testing rather than simply adding features.

**Developed by Christian Abou-Ezzi.**
