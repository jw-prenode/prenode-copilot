# Prenode Company Copilot

A monorepo for deploying an enterprise-wide AI assistant based on Open WebUI and Docling-Serve on local GPU server infrastructure. Currently using Ollama for local LLM deployment. This is a temporary solution.

## Architecture

This project combines two main components:
- **Open WebUI**: Modern chat interface for LLM interactions
- **Docling-Serve**: Document processing and analysis service

Deployment is done via Docker Compose on local GPU server infrastructure.

## Project Structure

```
prenode-copilot/
├── README.md
├── docker-compose.yml          # Main configuration for deployment
├── open-webui/                 # Open WebUI submodule
│   └── [Open WebUI Code]
└── docling-serve/              # Docling-Serve submodule
    └── [Docling-Serve Code]
```

## Submodules

The project contains two Git submodules:

### Open WebUI
- **Repository**: [open-webui/open-webui](https://github.com/open-webui/open-webui)
- **Purpose**: User-friendly web interface for LLM interactions
- **Local Path**: `./open-webui/`

### Docling-Serve
- **Repository**: [docling-project/docling-serve](https://github.com/docling-project/docling-serve)
- **Purpose**: Document processing and analysis service
- **Local Path**: `./docling-serve/`

## Prerequisites
- Docker and Docker Compose
- GPU server with NVIDIA drivers
- Ollama (Accessible to Docker containers via http://host.docker.internal:11434)

### Current Architecture
- **Local LLM Provider**: Ollama (runs directly on GPU server)
- **AI Assistant (Frontend / Backend / Vector Store / RAG Pipeline)**: Open WebUI
- **Local Document Processing**: Docling-Serve
- **Orchestration**: Docker (Compose)

### Open WebUI
- **Port**: 3000
- **Dependencies**: Ollama, Docling-Serve
- **GPU**: Not required

### Docling-Serve
- **Port**: 5001
- **GPU**: Yes, for accelerated processing

### Ollama (External)
- **Host**: GPU Server
- **Port**: 11434
- **GPU**: Yes, for accelerated processing
- **Status**: Already running on server

## URLs
- **Open WebUI**: http://localhost:3000
- **Docling-Serve**: http://localhost:5001/ui

## License

This project is subject to the licenses of the respective submodules:
- Open WebUI: [BSD-3-Clause](https://github.com/open-webui/open-webui/blob/main/LICENSE)
- Docling-Serve: [MIT License](https://github.com/docling-project/docling-serve/blob/main/LICENSE)

**Note**: This project is under active development

## Planned Improvements
- [ ] **vLLM Migration**: Replace Ollama with vLLM or similar for better performance
- [ ] **Monitoring & Logging**
- [ ] **Auto-Scaling**
