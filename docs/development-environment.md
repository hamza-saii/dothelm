# Development environment

How to start the dothelm Dev Container and use the AI tools inside it. The container keeps the tools and their configuration off your machine.

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/), running
- [VS Code](https://code.visualstudio.com/) with the [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension
- For local models only: [LM Studio](https://lmstudio.ai/) and enough memory for the model (Qwen3 Coder 30B takes about 16 GiB once loaded)

The setup has been tested on macOS (Apple silicon) only.

## Start the container

1. Open the repository folder in VS Code.
2. Open the Command Palette (`Cmd+Shift+P`, or `Ctrl+Shift+P` on Windows and Linux) and run **Dev Containers: Reopen in Container**. The first build takes longer.
3. Open a terminal in VS Code. It runs inside the container.

To go back to your machine, run **Dev Containers: Reopen Folder Locally**.

## Use the AI tools

Run these commands in the container terminal:

| Command | Tool | First run |
|---|---|---|
| `claude` | Claude Code | Sign in with your own account or API key |
| `gemini` | Gemini CLI | Choose the API key option |
| `opencode` | OpenCode with a local Qwen model | No account; start the model first (see below) |

Claude and Gemini settings are stored in Docker volumes, so they are kept when the container is rebuilt.

Google [announced](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/) that Gemini CLI stays available with paid API keys, and that other users move to Antigravity CLI, which is not installed here.

### Local models

Models run on the host, because containers on macOS cannot use the GPU. OpenCode reaches LM Studio from the container on port 1234.

1. In LM Studio, download `qwen/qwen3-coder-30b` (the default) or `qwen/qwen3.8-27b`.
2. In a terminal **on the host**, not in the container, run:

   ```sh
   lms server start
   lms load qwen/qwen3-coder-30b --context-length 32768
   ```

3. In the container, run `opencode`.

When you are done, free the memory on the host:

```sh
lms unload qwen/qwen3-coder-30b
lms server stop
```

## Stay safe

The container is **not a security boundary**:

- The repository folder is shared: a file deleted in the container is deleted on your machine.
- VS Code may forward your Git and SSH credentials: an agent could push in your name.

Review what agents do, and do not let them run unattended here. Never write API keys into the repository.

## Add or remove a tool

1. Edit [.devcontainer/Dockerfile](../.devcontainer/Dockerfile) and follow the rules at the top of the file.
2. Run **Dev Containers: Rebuild Container**.
3. Update this page.
