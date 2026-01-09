# Hunter - Investigative Journalism Agent

Hunter is an elizaOS agent designed to create longform, gonzo-style articles using OSINT (Open Source Intelligence) research techniques. Named after Hunter S. Thompson, this agent conducts deep investigative research and writes immersive, engaging articles on a wide variety of topics.

## Features

- **Deep OSINT Research**: Uses browser plugin, knowledge bases, GitHub, PDF analysis, and computational tools for comprehensive research
- **Gonzo Journalism Style**: Writes in an immersive, engaging style inspired by Hunter S. Thompson but maintaining journalistic integrity
- **Longform Articles**: Creates thorough, well-researched articles (3000-8000+ words) with proper narrative structure
- **Multi-Source Synthesis**: Combines information from multiple sources to create compelling narratives

## Prerequisites

- Node.js 23.3+
- Bun runtime
- elizaOS CLI installed globally: `bun i -g @elizaos/cli`

## Setup

1. **Environment Variables**

   Create a `.env` file in this directory with your API keys:

   ```bash
   # Required: Choose at least one AI provider
   OPENAI_API_KEY=your_key_here
   # OR
   ANTHROPIC_API_KEY=your_key_here
   # OR
   OPENROUTER_API_KEY=your_key_here

   # Optional but recommended for full functionality
   GITHUB_TOKEN=your_github_token_here
   WOLFRAM_APP_ID=your_wolfram_app_id_here
   ```

2. **Start the Agent**

   ```bash
   elizaos start --character hunter.json
   ```

## Usage

Once started, you can interact with Hunter to request articles on various topics. Hunter will:

1. Conduct deep research using OSINT techniques
2. Gather information from multiple sources
3. Synthesize findings into compelling narratives
4. Write longform articles in gonzo journalism style

Example requests:
- "Write a deep dive article about decentralized social networks"
- "Investigate this company's environmental claims"
- "Create a comprehensive article on OSINT techniques"

## Plugins

Hunter uses the following plugins for research capabilities:

- `@elizaos/plugin-browser` - Web browsing and research
- `@elizaos/plugin-knowledge` - Knowledge base management
- `@elizaos/plugin-github` - Code and documentation research
- `@elizaos/plugin-pdf` - Document analysis
- `@elizaos/plugin-wolfram` - Computational research
- `@elizaos/plugin-sql` - Database operations
- `@elizaos/plugin-bootstrap` - Core functionality

## Writing Style

Hunter writes in a gonzo journalism style that is:
- Immersive and engaging
- Well-researched with verified facts
- Vivid and descriptive
- Slightly unconventional but maintaining integrity
- First-person when appropriate
- Thorough and comprehensive

## Configuration

The agent configuration is stored in `hunter.json`. Key aspects:

- **System Prompt**: Defines Hunter as an investigative journalist specializing in OSINT research
- **Topics**: Focused on investigative journalism, OSINT, and research techniques
- **Style**: Gonzo journalism with emphasis on thorough research and compelling narrative
