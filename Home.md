# Welcome to the Unofficial-Ollama-Helpers Wiki!

Welcome to the wiki for the **Unofficial Ollama Helpers** project! Here, you'll find comprehensive documentation, tutorials, and resources to help you get the most out of the tools in this repository. This wiki is a living document, and we encourage contributions to make it better for everyone. Below is a roadmap to get you started.

## Table of Contents

- [Introduction](#introduction)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Setting Up the Proxy Server](#setting-up-the-proxy-server)
  - [Using the Availability Checker](#using-the-availability-checker)
  - [Using the Chat Interface](#using-the-chat-interface)
- [Advanced Topics](#advanced-topics)
  - [Handling Model Memory Issues](#handling-model-memory-issues)
  - [Optimizing Performance](#optimizing-performance)
- [Contributing](#contributing)
- [Related Projects](#related-projects)
- [FAQ](#faq)

## Introduction

**Unofficial Ollama Helpers** is a collection of tools designed to assist you in working with the `ollama serve` API. This includes utilities for checking port availability, a proxy server to bypass CORS issues, and a simple chat interface to interact with models.

## Getting Started

### Prerequisites

Before you can use these tools, ensure you have the following:

1. **Python**: Install Python from [python.org](https://www.python.org/downloads/).
2. **Ollama Serve API**: Follow the Ollama documentation to install and configure the Ollama Serve API.

### Setting Up the Proxy Server

The proxy server helps bypass CORS issues when accessing the Ollama Serve API from a browser.

1. **Download the Repository**: Clone or download the repository from GitHub.
2. **Run the Proxy Script**:
   ```sh
   python ollama_proxy.py
   ```
   You should see output indicating that the proxy server is running.

### Using the Availability Checker

1. **Open the File**: Double-click `availability_checker.html` to open it in your default web browser.
2. **Check Ports**: Follow the on-screen instructions to check the availability of the `ollama serve` and proxy ports.

### Using the Chat Interface

1. **Open the Interface**: Double-click `api-chat-interface.html` to open it in your default web browser.
2. **Start Chatting**: Use the interface to interact with the Ollama Serve API.

## Advanced Topics

### Handling Model Memory Issues

If you encounter memory issues when switching models:

1. Run:
   ```sh
   ollama ps
   ```
2. Wait for the unused model to unload from memory.
3. Try loading the new model again.

If the issue persists, the model might be too large for your system. Check the Ollama documentation for more details.

### Optimizing Performance

- **Use Smaller Models**: Start with smaller models like `tinydolphin:1.1b-v2.8-q5_K_M` to ensure your setup is functioning correctly.
- **System Resources**: Ensure your system has sufficient resources to run larger models.

## Contributing

We welcome contributions to improve this project. Please read our [Contributing Guide](CONTRIBUTING.md) to get started.

## Related Projects

For a more advanced chat interface, check out the [promptGenAI](https://github.com/aznight85048/promptgenai) repository.

## FAQ

**Q: What is `ollama serve`?**
A: `ollama serve` is an API for serving machine learning models locally.

**Q: Why do I need a proxy server?**
A: The proxy server helps bypass CORS issues when accessing the Ollama Serve API from a browser.

Feel free to reach out if you have any questions or need further assistance. Enjoy your journey with local LLMs!

---

This wiki is a collaborative space, and your contributions are highly valued. If you have additional information, tips, or corrections, please consider updating this document to help other users.