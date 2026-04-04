# Android Log Analysis Knowledge Base Design

**Date:** 2026-04-04
**Topic:** CLI tool for Android log analysis with grep + local LLM
**Status:** Design Approved

## Overview

A CLI tool that builds a knowledge base from Android log analysis markdown files and provides intelligent search using grep for pattern matching and a local Gemma-4 LLM for contextual analysis and suggestions.

## Problem Statement

Users manually record Android error analyses in markdown files (Error + Context + Solution format). When facing new errors, there's no systematic way to find similar past analyses and reuse learned solutions. The goal is to build a knowledge base that can quickly surface relevant historical analyses and provide AI-generated insights.

## System Architecture

The system consists of four main components:

1. **Local LLM Manager** - Manages Gemma-4-E4B-it-GGUF model via llama.cpp for analysis generation
2. **Grep Search Engine** - Uses system grep for fast keyword-based search across markdown files
3. **LLM Analysis Engine** - Takes grep search results and generates contextual insights and suggestions
4. **CLI Interface** - Commands for searching, analyzing, and configuration management

All components run locally on the user's machine. No external APIs or cloud services required.

## Data Flow

### Search Flow (grep-only)
1. User runs `android-log-kb search "error query"`
2. Grep searches configured data directory for matching keywords
3. Results displayed as table: filename, match count, key snippets
4. Direct file access for detailed review

### Analysis Flow (grep + LLM)
1. User runs `android-log-kb analyze "error query"`
2. Grep searches data directory for matching keywords
3. Top 10 matching files (by match count) extracted with 5 lines of context per match
4. Results formatted into prompt for Gemma-4 LLM with task: analyze patterns and suggest solutions
5. LLM generates: (a) Summary of similar errors found, (b) Pattern analysis across matches, (c) Suggested solutions with reasoning
6. Output combines: grep results table + LLM-generated insights section

### Configuration Flow
1. User runs `android-log-kb config` commands
2. Config updates written to YAML file
3. CLI hot-reloads config on next command
4. Validation on all config values

## Core Components

### Local LLM (Gemma-4-E4B-it-GGUF)
- **Model:** 4-bit quantized instruction-tuned Gemma-4
- **Size:** ~3-4GB
- **Runtime:** llama.cpp
- **Capabilities:**
  - Chinese/English bilingual analysis
  - Contextual understanding from search results
  - Pattern recognition across multiple error reports
  - Solution suggestion generation
- **Storage:** `~/.android-log-kb/models/gemma-4-E4B-it-GGUF`

### Grep Search Engine
- **Method:** Native system grep command
- **Search Scope:** Configured data directory
- **File Pattern:** `*.md` (configurable)
- **Options:**
  - Case-insensitive by default
  - Regex support
  - Context lines extraction
- **Performance:** Real-time, no indexing required

### LLM Analysis Engine
- **Input:** Grep search results (file paths, snippets, context)
- **Processing:**
  - Prompt engineering for analysis task (system prompt + user context)
  - Context window management (4096 tokens, truncating if needed)
  - Temperature control (0.7 for balanced creativity)
  - Prompt format: "You are analyzing Android log errors. Here are matching historical analyses: [context]. User query: [query]. Provide: summary, patterns, and suggested solutions."
- **Output:**
  - Summary of matching errors (2-3 sentences)
  - Identified patterns across similar issues
  - Actionable solution suggestions ranked by relevance
  - References to specific files and line numbers for verification

### CLI Parser
- **Commands:**
  - `android-log-kb search <query>` - Keyword search only
  - `android-log-kb analyze <query>` - Search + LLM analysis
  - `android-log-kb config --set <key>=<value>` - Set configuration
  - `android-log-kb config --show` - Display current config
- **Options:**
  - `--pattern <regex>` - Custom grep pattern
  - `--limit <N>` - Max results to analyze
  - `--model-path <path>` - Override LLM model path
  - `--data-dir <path>` - Override data directory
- **Output Format:**
  - Search: Formatted table with filename, matches, snippets
  - Analyze: Structured sections with LLM insights

### Configuration Manager
- **Location:** `~/.android-log-kb/config.yaml`
- **Schema:**
  ```yaml
  data_dir: ~/android-logs/
  model_path: ~/models/gemma-4-E4B-it-GGUF
  grep_options:
    case_sensitive: false
    include_patterns: ["*.md"]
    max_context_lines: 5
  llm_options:
    context_length: 4096
    temperature: 0.7
    max_tokens: 512
  ```
- **Features:**
  - YAML validation on load
  - Default config generation
  - Hot-reload support

## File Structure

```
android-log-kb/
├── src/
│   ├── cli.py              # CLI argument parsing and commands
│   ├── config.py           # Configuration management
│   ├── grep_engine.py      # Grep search wrapper
│   ├── llm_engine.py       # LLM interaction via llama.cpp
│   └── analysis.py         # Analysis orchestration
├── tests/
│   ├── test_cli.py
│   ├── test_grep_engine.py
│   └── test_llm_engine.py
├── pyproject.toml          # Python project configuration
├── requirements.txt        # Dependencies
└── README.md
```

## Dependencies

- **Python:** 3.9+
- **llama-cpp-python:** Python bindings for llama.cpp
- **pyyaml:** YAML configuration handling
- **rich:** Terminal formatting and tables
- **click:** CLI framework

## Error Handling

- **Missing config:** Auto-generate default config
- **Invalid config path:** Clear error message with valid locations
- **Model not found:** Error with download instructions
- **No search results:** Inform user and suggest alternative keywords
- **LLM error:** Graceful degradation to grep-only results
- **Data directory empty:** Warn user and check directory path

## Testing Strategy

- **Unit tests:** Each component in isolation
- **Integration tests:** End-to-end search and analyze workflows
- **Mock tests:** LLM responses for consistent testing
- **Edge cases:** Empty results, special characters, large files

## Success Criteria

- Grep search completes within 1 second for queries returning < 100 files
- LLM analysis returns within 10 seconds for top 10 matching files
- CLI commands are discoverable and have clear help text
- All errors have clear user-facing messages with next steps
- System runs completely offline with only llama-cpp-python external dependency

## Future Enhancements

- Vector embeddings as optional enhancement
- Web UI for browsing knowledge base
- Export/import of analyses
- Collaborative sharing of analyses
- Integration with CI/CD pipelines
