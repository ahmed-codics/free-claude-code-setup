# Free Claude Code Implementation Guide

## Overview
A local proxy setup to run Anthropic's Claude Code CLI tool for free using NVIDIA NIM's API. 

## Prerequisites
1. **Node.js**: Installed and added to system PATH.
2. **Python Package Manager (uv)**: Installed via terminal.
3. **NVIDIA API Key**: Generated from build.nvidia.com.

## Installation Steps (Windows)
1. Install `uv`:
   `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`
2. Restart PowerShell and install the proxy globally:
   `uv tool install --force git+https://github.com/Alishahryar1/free-claude-code.git`

## Installation Steps (Linux/macOS)
1. Install `uv`:
   `curl -LsSf https://astral.sh/uv/install.sh | sh`
2. Refresh your shell environment:
   `source ~/.bashrc` (or `source ~/.zshrc` depending on your terminal)
3. Install the proxy globally:
   `uv tool install --force git+https://github.com/Alishahryar1/free-claude-code.git`

## Execution (All Platforms)
1. Start the proxy server: `fcc-server`
2. Open the Admin UI (usually `http://127.0.0.1:8082/admin`).
3. Set Provider to `nvidia`, paste the API Key, and apply.
4. Open a new terminal in your target project folder.
5. Launch the tool: `fcc-claude`