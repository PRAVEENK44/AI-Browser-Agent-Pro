# Agentic Browser Automation System

A state-of-the-art intelligent web automation framework that bridges the grap between natural language requests and real-world browser execution.

## Overview
Agentic Browser Automation System leverages open-weight LLMs (like Qwen, GLM-4, and Llama) via Ollama, alongside Playwright and `browser-use`, to dynamically navigate, extract, and manipulate web elements using semantic visual reasoning.

Instead of writing brittle CSS-selector scripts, you simply provide a natural language prompt. The AI Orchestrator acts as an autonomous digital worker—translating instructions into live DOM interactions, detecting potential hallucinations, and rendering a final `.docx` report of its actions.

## Key Features
* **Semantic Vision & Interaction:** Uses local models to actively "see" and interact with UI elements just like a human.
* **Hallucination Circuit Breakers:** Built-in safeguards that automatically detect and halt execution if the agent gets stuck in an infinite interaction loop.
* **Auto-Script Generation:** The framework automatically converts the AI's autonomous browser actions into a standalone, repeatable Playwright Python script.
* **Offline Execution:** Configured to run entirely locally using Ollama inference, preserving deep privacy and eliminating API costs.
* **Gradio Web UI:** Features a cleanly designed orchestration dashboard for prompt input, real-time logging, configuration, and playback.

## Architecture
This project integrates the following technologies:
* **Core Automation:** Microsoft Playwright
* **Agent Intelligence:** `browser-use` framework
* **Local Inference Environment:** Ollama (Recommended: `glm-4.7-flash` or `qwen3.5:latest`)
* **Dashboard / Orchestrator:** Gradio

## Quickstart
1. Clone this repository and move into the source direction.
2. Initialize and activate a Python virtual environment.
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Copy the environment variables:
   ```bash
   cp .env.example .env
   ```
5. Ensure `ollama` is running locally with your desired models.
6. Launch the Gradio UI:
   ```bash
   python webui.py
   ```
