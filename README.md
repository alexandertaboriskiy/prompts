# Prompts Collection

System prompts used across projects by [@alexandertaboriskiy](https://github.com/alexandertaboriskiy).

---

## NavixMind — AI Console Agent for Android

Prompts from [NavixMind](https://github.com/alexandertaboriskiy/navixmind) — an AI agent for Android with local code execution, tool use, and offline inference.

| File | Description | Model |
|------|-------------|-------|
| [navixmind-cloud.txt](navixmind-cloud.txt) | Main system prompt for cloud mode (Claude API) | Claude Opus 4.6 / Sonnet 4.5 / Haiku 4.5 |
| [navixmind-offline.txt](navixmind-offline.txt) | Compact prompt for on-device inference | Qwen2.5-Coder, Ministral 3B, Qwen3 4B |
| [navixmind-self-improve.txt](navixmind-self-improve.txt) | Meta-prompt for analyzing conversations and improving the system prompt | Claude Opus (with extended thinking) |

### How They Work

**Cloud Prompt** (`navixmind-cloud.txt`) — The full system prompt sent to Claude API. It defines:
- **21 tools** the agent can call (Python execution, FFmpeg, OCR, PDF, Office docs, web fetch, Google services, etc.)
- **FFmpeg patterns** — exact filter expressions so the model doesn't improvise broken commands
- **Mobile HTML apps** — fullscreen touch-optimized app creation with integrated controls
- **Error handling** — retry strategies, FFmpeg failure recovery, forbidden module guidance
- **Problem-solving** — multi-step approaches, never give up on first attempt
- **Critical rule** — always use tools, never just describe what you'd do

**Offline Prompt** (`navixmind-offline.txt`) — A compact version for small on-device models (0.5B-4B parameters). Key differences:
- Much shorter to fit in limited context windows
- Includes `<tool_call>` XML format (Hermes function calling)
- Tool definitions inline with parameter signatures
- Only essential rules and patterns
- Includes a worked example for the model to follow

**Self-Improve Prompt** (`navixmind-self-improve.txt`) — A meta-prompt used with Claude's extended thinking to analyze past conversations and generate an improved version of the cloud system prompt. Template variables: `{current_prompt}`, `{tool_list_str}`, `{conv_text}`.

---

## Mobile Vibecoder — Touch-Optimized HTML Apps

A standalone prompt for creating fullscreen, mobile-optimized interactive HTML apps with any LLM.

| File | Description | Model |
|------|-------------|-------|
| [mobile-vibecoder.txt](mobile-vibecoder.txt) | Rules for creating touch-first, fullscreen HTML apps | Any |

Covers viewport setup (`100dvh`, `viewport-fit=cover`), integrated touch controls (no separate D-pads), visual feedback on tap, and full-file regeneration on modifications.

---

## 3D Voxel World — LLM-Powered Entity Scripting

Prompts from a multiplayer 3D voxel world where users create entities and give them AI-generated behavior scripts.

| File | Description | Model |
|------|-------------|-------|
| [world-script-generator.txt](world-script-generator.txt) | Entity behavior script generation with full API reference and 40+ examples | Claude Sonnet / Opus, Gemini Flash / Pro |
| [world-intent-classifier.txt](world-intent-classifier.txt) | Classifies user messages into chat, object-creation, or scene-script | Claude Sonnet / Opus, Gemini Flash / Pro |
| [world-query-router.txt](world-query-router.txt) | Fast query routing with cache key extraction for object deduplication | Gemini 2.0 Flash |
| [world-shape-generator.txt](world-shape-generator.txt) | 16x16 pixel art side-view sprite generation | GPT-4o-mini, Gemini Flash |
| [world-inspiration-prompts.txt](world-inspiration-prompts.txt) | 93 pre-written behavior suggestions shown in the lobby UI | N/A (UI content) |

### How They Work

**Script Generator** (`world-script-generator.txt`) — The main prompt for generating JavaScript behavior scripts for voxel entities. Includes:
- Complete API reference (60+ methods for movement, appearance, messaging, collision, HUD, cloning, etc.)
- Physics rules (gravity, hover, flight)
- 40+ worked examples covering movement, user interaction, scoring, cloning, combat, and more
- Common behavior patterns as recipes
- Variable shortcuts for concise scripting

**Intent Classifier** (`world-intent-classifier.txt`) — Classifies user messages into categories (chat, object-creation, scene-script) and extracts structured data. For object-creation, also generates an 8x8 pixel art shape.

**Query Router** (`world-query-router.txt`) — A fast classification layer that runs before the main script generator. Extracts cache keys (normalized object names) to enable shape/script caching, and determines whether the user wants just an object or an object with behavior.

**Shape Generator** (`world-shape-generator.txt`) — Generates 16x16 pixel art side-view sprites from text descriptions. Used when creating new entity types not in the cache.

**Inspiration Prompts** (`world-inspiration-prompts.txt`) — 93 pre-written behavior suggestions organized by category (movement, user interaction, appearance, messaging, scoring, simple behaviors). Shown as clickable chips in the lobby UI.

---

## Context

All prompts are designed for use in ReAct-style agent loops or structured JSON output. They are optimized for:
- **Minimal ambiguity** — exact patterns, worked examples, explicit rules
- **Error recovery** — retry strategies, fallback behaviors
- **Multi-model support** — work across Claude, Gemini, GPT, and small on-device models

## License

Apache 2.0
