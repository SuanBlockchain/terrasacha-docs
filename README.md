# Terrasacha Documentation

Official documentation for Terrasacha - Cardano smart contracts for carbon credit tokens and NFTs built with OpShin.

## Overview

This repository contains the comprehensive documentation for the Terrasacha project, including:

- **Business Process Documentation**: Detailed workflows for platform registry, certification, and token marketplaces (grey and green tokens)
- **Architecture Guide**: Smart contract architecture, validators, and minting policies
- **API Reference**: Complete API documentation for contracts and utilities
- **Getting Started**: Installation, quick start, and development guides
- **Reference Materials**: Glossary, stakeholders, and project timeline

## Building the Documentation

### Prerequisites

- Python 3.11 or higher
- pip or uv package manager

### Installation

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Or using uv:

```bash
uv pip install -r requirements.txt
```

### Local Development

To serve the documentation locally with live reloading:

```bash
mkdocs serve
```

Then open your browser to `http://127.0.0.1:8000`

### Building Static Site

To build the static documentation site:

```bash
mkdocs build
```

The built site will be in the `site/` directory.

## Documentation Structure

```
docs/
├── index.md                    # Home page
├── business-process/           # Business process workflows
│   ├── en/                     # English documentation
│   └── es/                     # Spanish documentation
├── architecture/               # System architecture
├── contracts/                  # Smart contract details
├── api/                        # API reference
├── getting-started/            # Getting started guides
├── testing/                    # Testing documentation
├── development/                # Development guides
├── reference/                  # Reference materials
└── stylesheets/               # Custom CSS styles
```

## Contributing

Please see the main [terrasacha-contracts](https://github.com/SuanBlockchain/terrasacha-contracts) repository for contribution guidelines.

## License

MIT License - Copyright © 2024 Terrasacha

## Links

- **Documentation Site**: https://suanblockchain.github.io/terrasacha-docs/
- **Main Repository**: https://github.com/SuanBlockchain/terrasacha-contracts
- **GitHub Organization**: https://github.com/SuanBlockchain
