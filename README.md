# Gemini Discord Bot

This is a Python-based Discord bot that integrates with Google's Gemini AI. You can mention the bot in a Discord server, and it will respond to your prompts. The bot can be run as a standalone Python application or as a Docker container.

## Features

- **Direct Mentions**: The bot responds when you @mention it in any channel.
- **Thread Support**: The bot remembers conversation history within a thread, allowing for contextual conversations.
- **Dockerized**: The bot can be easily deployed as a Docker container.

## Prerequisites

- Python 3.11+
- A Google Gemini API key
- A Discord bot token
- A Discord server where you have permissions to add bots

## Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/gemini-discord-bot.git
    cd gemini-discord-bot
    ```
2.  **Install the dependencies (for development purposes or running non-dockerized only):**
    ```bash
    pip install -r requirements.txt
    ```

## Configuration

1.  **Create a `config.yaml` file** from the `config-template.yaml`:
    ```bash
    cp config-template.yaml config.yaml
    ```
2.  **Edit `config.yaml`** with your credentials:
    - `gemini_api_key`: Your Google Gemini API key.
    - `discord_bot_token`: Your Discord bot token.
    - `discord_server_id`: The ID of the Discord server where you want to use the bot.
    - `discord_channel_id`: The ID of a specific channel where the bot should be active.

## Usage

1.  **Run the bot:**
    ```bash
    python main.py
    ```
2.  **Invite the bot to your Discord server.**
3.  **Mention the bot in a channel:**
    - In any channel, type `@<bot-name> your prompt`.
    - For conversations with history, create a thread and mention the bot in the thread.

## Docker

You can also run the bot in a Docker container.

1.  **Build the Docker image:**
    ```bash
    docker build -t gemini-discord-bot .
    ```
2.  **Run the Docker container:**
    ```bash
    docker run -it --rm --name gemini-discord-bot \
      -v $(pwd)/config.yaml:/app/config.yaml \
      gemini-discord-bot
    ```
Make sure your `config.yaml` is in the root of the project directory when running the Docker container.
