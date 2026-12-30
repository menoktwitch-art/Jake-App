# Jake

A desktop AI agent for Windows and Mac. Jake plans a task, does it with your files and commands, then checks the result.

## Download

Get the file for your computer from the [latest release](https://github.com/menoktwitch-art/Jake-App/releases/latest):

| Computer | File |
|---|---|
| Windows (64-bit) | **Jake-Setup.exe** |
| Mac with Apple Silicon (M1 or newer) | **Jake-Mac-arm64.dmg** |
| Mac with Intel (not tested yet) | **Jake-Mac-x64.dmg** |

Macs need macOS 13 or newer.

**Windows:** run the file. Windows may show "Windows protected your PC", because the installer is not signed. Choose **More info**, then **Run anyway**.

**Mac:** open the file and drag Jake into Applications. The first time you open Jake, macOS blocks it, because it is not signed by a registered Apple developer. Click **Done**, then go to **System Settings > Privacy & Security** and click **Open Anyway**. Live Control also needs the Microphone, Screen Recording and Accessibility permissions.

## What it does

- **Agent**: plans, writes files, runs commands and verifies its work. Risky commands wait for your approval.
- **Fast**: one quick answer, without tools.
- **`/btw`**: ask a side question while a task is running.
- **Preview**: see web pages, 3D models, pictures, videos and PDFs from your project.
- **Live Control**: talk to Jake while it sees your screen. Needs a Gemini key.

## Your AI

Jake uses your own account with Gemini, OpenAI, Anthropic, OpenRouter, NVIDIA or Groq, or a model on your computer through Ollama or LM Studio. Setup asks for a key the first time you open it.

Keys are encrypted and stay on your computer, as do your conversations. What you ask, and the files Jake needs for it, are sent to the AI service you choose. In Live Control, so are your screen and voice.
