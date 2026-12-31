# Development environment for dothelm. Kept minimal on purpose: add a tool
# only when we are about to try it, and remove it if we do not keep it.
#
# Rules for each tool:
#   - pin an exact version;
#   - check its license and maintenance first (security-baseline skill);
#   - never put API keys here: pass them at runtime.
#
# This isolates tools from the host's home directory. It is not a security
# boundary for unattended agents.
FROM mcr.microsoft.com/devcontainers/base:2.2.7-trixie

# Node.js: runtime required by the agent CLIs below.
COPY --from=node:26.15.1-trixie-slim /usr/local/ /usr/local/

# Agent CLIs. Licenses: Claude Code is proprietary (the user's own unmodified
# install), Gemini CLI is Apache-2.0, OpenCode is MIT.
RUN npm install -g \
    @anthropic-ai/claude-code@2.1.358 \
    @google/gemini-cli@0.74.1 \
    opencode-ai@1.19.6

# OpenCode drives the local models served by LM Studio on the host.
COPY opencode.json /etc/dothelm/opencode.json

# Mount points for the login volumes, owned by the non-root user.
RUN install -d -o vscode -g vscode /home/vscode/.claude /home/vscode/.gemini
