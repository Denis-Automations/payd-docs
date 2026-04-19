# Payd API Documentation

A structured, interactive, and AI-optimized documentation portal for the **Payd API**, a Pan-African payment processing platform.

## 🚀 Overview

This repository transforms the raw Payd API documentation into a modern documentation system designed for both human developers and coding agents.

### Key Features

*   **Premium Web Portal:** An interactive `index.html` with a modern UI, dark mode, and sidebar navigation.
*   **AI-Optimized Markdown:** The documentation is split into logical modules in the \`docs/\` directory, making it perfect for LLM context windows and RAG systems.
*   **Zero Dependencies:** The web portal is fully self-contained and works offline (via the \`file://\` protocol).

## 📂 Project Structure

- \`index.html\`: The interactive web documentation portal.
- \`docs/\`: Individual Markdown files for each API section.
  - \`getting-started.md\`
  - \`authentication.md\`
  - \`webhooks.md\`
  - \`collections-kenya.md\`
  - \`collections-pan-african.md\`
  - \`card-payments.md\`
  - \`payouts-kenya.md\`
  - \`payouts-pan-african.md\`
  - \`merchant-payouts.md\`
  - \`p2p-transfers.md\`
  - \`status-api.md\`
  - \`balances-api.md\`
  - \`network-discovery.md\`

## 📖 How to Use

### For Humans
Simply open \`index.html\` in any modern web browser to explore the documentation with a professional UI.

### For AI Agents
Direct your agent to the \`docs/\` folder. The modular nature of the files allows agents to fetch only the relevant information (e.g., just the webhook specs) without consuming unnecessary tokens.

---
*Created with ❤️ by Denis Automations*
