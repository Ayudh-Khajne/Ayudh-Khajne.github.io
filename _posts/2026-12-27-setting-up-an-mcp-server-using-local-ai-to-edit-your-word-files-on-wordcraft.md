---
layout: default
title: Setting Up An MCP Server Using Local AI To Edit Your Word Files On WordCraft
date: 2026-12-27 12:00:00 +0530
categories:
  - technology
  - AI
tags:
  - linux
  - productivity
  - AI
  - LLM
  - MCP
  - wordcraft
summary: How to set up an MCP server using local AI models to help you edit Word documents on WordCraft
---

With advanced AI models available for download, using AI to edit Word documents is easier than ever. It has become possible to set up an AI assistant to help you edit documents without sending any of your data to anyone on the internet.

Follow this article, and you will have a running AI assistant helping you edit your Word files in WordCraft on Arch Linux.

The operating system used here is Arch Linux with the KDE Plasma desktop environment.
### Installing WordCraft

If you don't already have WordCraft, you can install it from the [Arch User Repository](https://wiki.archlinux.org/title/Arch_User_Repository) (AUR) using the following command in the Terminal:

```
yay -S wordcraft-bin
```

Note that we are installing the precompiled binary package `wordcraft-bin` instead of `wordcraft`, which would have compiled the package from source. And you don't want to underestimate how much time it takes to compile a package from source on a regular computer.

Also, AppImage or Flatpak versions won't work with AI agents as they lack the ability to connect to the MCP server through the CLI. Only use standard Arch/AUR packages or release tarballs.

> Note: Here we used [YAY](https://jguer.github.io/yay/), which is an [AUR Helper](https://wiki.archlinux.org/title/AUR_helpers) with the `-S` flag.

### Creating a Folder for AI use

You would need to create a folder that would be used by the AI.

Create a folder at `~/home/ayudh/Documents/ArtCraft/Agents` using your file manager. Or you can use the following command in the Terminal:

```
mkdir -p ~/Documents/ArtCraft/Agents/WordCraft
```

This would create the WordCraft folder and any of the missing parent folders. Note that the AI would work in this folder only. It would not be able to access any other folder on your system.

> Note: `mkdir` creates a folder at the mentioned path, including any missing parent folders. `-p` flag prevents it from throwing errors if any of the folders in the path already exist.

### Install an Inference Engine

To run an AI model locally, you would need to download an inference engine. Download and install [llama.cpp](https://llama.app/), which is an inference engine, to run your AI models using [pacman](https://wiki.archlinux.org/title/Pacman) as follows:

```
sudo pacman -S llama-cpp
```

You have successfully installed llama.cpp on your system.

### Download an AI Model

Download an AI model based on your system specifications. Use the following command to download the `Gemma 4 E4B IT Q4KM` AI model:

```
wget -c -P ~/models https://huggingface.co/unsloth/gemma-4-E4B-it-GGUF/resolve/main/gemma-4-E4B-it-Q4_K_M.gguf
```

> This would download the `Gemma 4 E4B IT Q4KM` model from [Hugging Face](https://huggingface.co/) to your `models` folder (determined by the `-P` flag) in your home directory. The `-c` flag ensures that the download resumes after any interruptions.

### Set up an MCP Client

We need an MCP client server so that our AI agent would be able to communicate with WordCraft.

Use the following command to install [OpenCode](https://opencode.ai/), which is an open-source MCP client, on your system:

```
sudo pacman -S opencode
```

This will install the OpenCode MCP client on your system.

Now use the following command to create the global OpenCode configuration directory:

```
mkdir -p ~/.config/opencode
```

Create an `opencode.json` configuration file in the directory you just created (`~/.config/opencode`) and add the following content to it:

```
{
  "$schema": "https://opencode.ai",
  "model": "llamacpp/gemma-4-e4b-it",
  "tools": {
    "bash": false,
    "read": false,
    "write": false,
    "edit": false,
    "grep": false,
    "glob": false,
    "list": false,
    "patch": false,
    "todowrite": false,
    "todoread": false,
    "webfetch": false
  },
  "provider": {
    "llamacpp": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Local llama-server",
      "options": {
        "baseURL": "http://127.0.0.1:9931/v1",
        "apiKey": "no-key"
      },
      "models": {
        "gemma-4-e4b-it": {
          "name": "gemma-4-e4b-it",
          "limit": {
            "context": 16384,
            "output": 1024
          }
        }
      }
    }
  },
  "mcp": {
    "wordcraft": {
      "type": "local",
      "enabled": true,
      "command": [
        "/usr/bin/wordcraft-cli",
        "mcp",
        "--automation-read-root",
        "/home/USER/Documents/ArtCraft/Agents/WordCraft",
        "--automation-write-root",
        "/home/USER/Documents/ArtCraft/Agents/WordCraft",
        "--author",
        "AI-Editor"
      ]
    }
  }
}
```

Replace `USER` with your system username.

We are disabling the built-in model tools in `"tools"` to reduce the context size and improve performance. In `baseURL`, we have put the local-only `host` and the default value (`9931`) used by `llama-server` for the `port`.

A context size of 16384 is used, which we would be using with `llama-server`.

### Start the Inference Engine

Use the following command to start the llama.cpp inference engine:

```
llama-server -m ~/models/gemma-4-E4B-it-Q4_K_M.gguf --jinja -np 1 -t 4 -c 16384 -ctk q8_0 -ctv q8_0
```

This command would launch an OpenAI-compatible HTTP server for the Gemma 4 model, configured for single-user use, a 16k token memory window, and a compressed KV cache to save memory.

### Start the MCP Client

Before starting the MCP client, make sure to open a new Terminal in the `~/Documents/ArtCraft/Agents/WordCraft` directory. Or navigate to that directory in a new Terminal window using:

```
cd ~/Documents/ArtCraft/Agents/WordCraft
```

Use the following command to start the OpenCode MCP client:

```
opencode
```

You have successfully started your MCP client.

### Ready the Document to Edit

Since the MCP client is restricted to only one folder (`~/Documents/ArtCraft/Agents/WordCraft`), you need to move or make a copy of your Word document in that folder. Once you have put the document in the folder, open it using WordCraft.

Go to `File` > `Options`. Make sure the 'Let AI agents use this window' and 'Allow Agent Control' options are enabled.

Your file is ready to be edited using AI. Enter the prompts in the OpenCode Terminal window, and the AI agent will make changes to the Word file accordingly.