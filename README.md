# JARVIS Personal AI

A cross-platform real-time voice and desktop AI assistant that can hear, see, understand, and control your computer across Windows, macOS, and Linux.

## Overview

**JARVIS Personal AI** is a local desktop assistant combining Gemini Live real-time voice and tool-calling with OpenRouter-powered action modules. Through natural voice or text commands, it can analyze your screen, process uploaded files, remember personal context, and execute multi-step workflows across your system.

## Core Capabilities

| Feature | Description |
|---|---|
| **Real-Time Voice** | Low-latency voice conversation powered by Gemini Live |
| **System Control** | Launch apps, control settings, manage files, and automate desktop actions |
| **Autonomous Tasks** | Multi-step planning, task queuing, and execution (`agent/` modules) |
| **Visual Awareness** | Screen analysis and visual processing |
| **Persistent Memory** | Retains user preferences, configuration, and project context (`memory/`) |
| **Hybrid Input** | Switch seamlessly between voice commands and keyboard input |
| **OpenRouter Integration** | Routes selected action modules (web search, memory, flight finder, desktop control, etc.) through OpenRouter models |

## Project Structure

- `main.py` — Application entry point
- `ui.py` — Adaptive desktop interface
- `or_client.py` — OpenRouter API client
- `actions/` — Browser control, code helper, computer control/settings, desktop, dev agent, file controller/processor, flight finder, game updater, open app, reminder, screen processor, send message, weather, web search, and YouTube tools
- `agent/` — Planner, executor, task queue, and error handler
- `core/` — Core system prompt (`prompt.txt`)
- `memory/` — Configuration and persistent memory managers
- `config/` — Configuration package

## Requirements

| Requirement | Details |
|---|---|
| **OS** | Windows 10/11, macOS, or Linux |
| **Python** | 3.11 or 3.12 |
| **Microphone** | Required for voice interaction |
| **API Keys** | Gemini API key and OpenRouter API key |

## Quick Start

```bash
git clone [https://github.com/ashokkumarn861054-debug/JARVIS-PERSONAL-AI.git](https://github.com/ashokkumarn861054-debug/JARVIS-PERSONAL-AI.git)
cd JARVIS-PERSONAL-AI
```

If the source is stored in `jarvis-personal Ai.zip`, extract it first, then install dependencies and run:

```bash
pip install -r requirements.txt
playwright install
python main.py
```

> **Note:** Some OS-specific dependencies may not be bundled in `requirements.txt`. If you encounter a `ModuleNotFoundError`, install the missing package with `pip install <module_name>`.

## License & Attribution

Based on **MARK XXXIX-OR (39)** by [FatihMakes](https://github.com/FatihMakes/Mark-XXXIX-OR).  
For personal and non-commercial use only, licensed under **[Creative Commons BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)**.
