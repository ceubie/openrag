{\rtf1\ansi\ansicpg1252\cocoartf2822
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 Helvetica;}
{\colortbl;\red255\green255\blue255;}
{\*\expandedcolortbl;;}
\margl1440\margr1440\vieww11520\viewh8400\viewkind0
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0\fs24 \cf0 # OpenRAG Installation Guide\
\
Welcome to the Private Preview of OpenRAG! This guide will help you install and run OpenRAG during this interim period before the GitHub repo is fully public.\
\
## Prerequisites\
\
### Windows Users\
To run OpenRAG on Windows, you must use the Windows Subsystem for Linux (WSL).\
- See `openrag-documentation-05-dec-25.pdf` page 46 for detailed WSL setup instructions.\
\
### Required Access\
Access to either local Ollama or hosted LLMs and embedding models using one of the following:\
- An API Key for Anthropic, OpenAI, or Watson.ai\
- Local models installed via Ollama\
\
### Dependencies\
Either manually install the following or use the automated installer script (recommended):\
- uv\
- Podman (recommended) or Docker\
- podman-compose or docker compose\
- Container size must be set to 8GB or larger\
\
## Installation Method 1: Automated Installer Script (Recommended)\
\
The script installs OpenRAG dependencies, including docker or podman, and then installs and runs OpenRAG with uvx.\
\
### Steps\
\
1. **Create and navigate to your installation directory:**\
```bash\
   mkdir openrag-workspace\
   cd openrag-workspace\
```\
\
2. **Download required files:**\
   Download the following files from this repository and place them in your `openrag-workspace` directory:\
   - `run_openrag_with_prereqs.sh` (install script)\
   - `openrag-0.1.52-py3-none-any.whl` (package file)\
\
3. **Run the installer:**\
```bash\
   bash run_openrag_with_prereqs.sh\
```\
\
4. **Wait for installation:**\
   The installer will prepare your environment and install OpenRAG. You may be prompted to install certain dependencies if they aren't already present. This process can take a few minutes. Once complete, the OpenRAG Terminal User Interface (TUI) will start.\
\
5. **Configure OpenRAG in the TUI:**\
   - Click **Basic Setup**\
   - Click **Generate Passwords**\
   - Click **Save** (all other fields are optional)\
\
6. **Start services:**\
   - Click **Start all Services**\
   - This process can take some time while the TUI pulls and runs container images\
   - Wait for the confirmation message indicating all services started successfully\
\
7. **Verify native services:**\
   - Ensure all services, including native services, are running\
   - If Docling serve hasn't started, click **Start** under Native Services\
\
8. **Launch OpenRAG:**\
   - Return to the TUI main menu by pressing `ESC`\
   - Click **Launch OpenRAG** to start the application and begin onboarding\
\
9. **Complete onboarding:**\
   - Select your model providers and enter API keys or URLs\
   - Ingest sample data\
   - Add your own data to get started\
\
## Installation Method 2: Manual uv Installation\
\
If you prefer to use uv to manage your environments, follow these steps after installing the prerequisites manually.\
\
### Steps\
\
1. **Download the package:**\
   Download `openrag-0.1.52-py3-none-any.whl` to a location of your choice\
\
2. **Create a new uv environment:**\
   Update the path below to point to your .whl file location:\
```bash\
   uv init openrag_version_1_52 --python 3.13\
   cd openrag_version_1_52\
   uv add [path to your .whl]/openrag-0.1.52-py3-none-any.whl\
   uv sync\
   uv run openrag\
```\
\
3. **Configure OpenRAG in the TUI:**\
   - Click **Basic Setup**\
   - Click **Generate Passwords**\
   - Click **Save** (all other fields are optional)\
\
4. **Start services:**\
   - Click **Start all Services**\
   - Wait for the confirmation message\
\
5. **Verify native services:**\
   - Ensure all services are running\
   - If Docling serve hasn't started, click **Start** under Native Services\
\
6. **Launch OpenRAG:**\
   - Press `ESC` to return to the main menu\
   - Click **Launch OpenRAG**\
\
7. **Complete onboarding:**\
   - Select your model providers and enter API keys or URLs\
   - Ingest sample data\
   - Add your own data\
\
## Troubleshooting\
\
If you encounter issues:\
- Ensure all prerequisites are properly installed\
- Verify your container size is set to 8GB or larger\
- Check that all services show as "running" in the TUI\
- Refer to `openrag-documentation-05-dec-25.pdf` for detailed troubleshooting\
\
## Support\
\
For questions or issues during the private preview, please contact via email.}