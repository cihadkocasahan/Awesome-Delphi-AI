# Awesome Delphi AI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![Verified Tools](https://img.shields.io/badge/Projects-184%2B%20Verified-blue?style=flat-square)](https://github.com/cihadkocasahan/Awesome-Delphi-AI) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](https://github.com/cihadkocasahan/Awesome-Delphi-AI/pulls) [![Last Commit](https://img.shields.io/github/last-commit/cihadkocasahan/Awesome-Delphi-AI?style=flat-square)](https://github.com/cihadkocasahan/Awesome-Delphi-AI/commits)

<a href="README.md"><img src="https://flagcdn.com/20x15/gb.png" width="20" height="15" alt=""> <strong>English</strong></a> &nbsp;·&nbsp; <a href="README.tr.md"><img src="https://flagcdn.com/20x15/tr.png" width="20" height="15" alt=""> Türkçe</a>

> A comprehensive open-source directory and catalog of tools, libraries, MCP servers, LSP implementations, and AI-driven workflows for modern Delphi and Object Pascal development.
>
> 🔍 **Community-Curated:** Periodically scanned and updated to include the latest open-source Delphi AI projects.

This directory focuses on modernizing the **development experience (DevEx) and engineering workflows** of Delphi developers. All resources are organized by category in the contents below.

---

## Contents

- [Agent Tooling & MCP (Model Context Protocol)](#agent-tooling--mcp-model-context-protocol) (87)
- [Agent Skills, Prompts & DevEx](#agent-skills-prompts--devex) (23)
- [Code Intelligence & LSP (Language Server Protocol)](#code-intelligence--lsp-language-server-protocol) (11)
- [AST, DFM & Codebase Analysis](#ast-dfm--codebase-analysis) (16)
- [Legacy Workflows & Encoding Bridges](#legacy-workflows--encoding-bridges) (5)
- [IDE Plugins & In-Editor Assistants](#ide-plugins--in-editor-assistants) (15)
- [AI Frameworks & Multi-Agent Orchestration](#ai-frameworks--multi-agent-orchestration) (5)
- [Local / On-Device Inference (Delphi-Native)](#local--on-device-inference-delphi-native) (8)
- [Cloud LLM API Clients](#cloud-llm-api-clients) (11)
- [Testing & GUI Automation](#testing--gui-automation) (1)
- [Curated Lists & Community Directories](#curated-lists--community-directories) (2)
- [Community & Resources (Extras)](#community--resources-extras)
- [Contributing](#contributing)
- [Security & Disclaimer](#security--disclaimer)

---

## Agent Tooling & MCP (Model Context Protocol)

*MCP servers allow autonomous AI coding agents (Claude Code, Cursor, Codex) to interact directly with Delphi compilers, debuggers, running processes, and project structures.*

🔍 **Live GitHub Searches:** [`delphi mcp`](https://github.com/search?q=delphi+mcp&type=repositories&s=updated&o=desc) · [`pascal mcp`](https://github.com/search?q=pascal+mcp&type=repositories&s=updated&o=desc) · [`delphi model context protocol`](https://github.com/search?q=delphi+model+context+protocol&type=repositories&s=updated&o=desc)

- **[Atlas-IDE-Expert](https://github.com/xKnockOut/Atlas-IDE-Expert)** — Atlas IDE Expert – a RAD Studio IDE plugin with its own language server for smarter code completion, navigation and refactoring in Object Pascal projects `#pascal`
- **[pdfcraft_pascal](https://github.com/ntlinhkana/pdfcraft_pascal)** — A native Windows x64 PDF viewer and editor built in Lazarus/Free Pascal that exposes document operations (open, rotate, combine, OCR, redact, export) through a shared CLI and an MCP server, enabling AI agents to manipulate PDFs programmatically. It also includes local OCR via Tesseract and a JSON tool-call automation interface. `#mcp` `#lazarus` `#freepascal` `#cli`
- **[PasAI](https://github.com/herux/PasAI)** — An AI engineering library written from scratch in Free Pascal that aims to provide foundational AI capabilities with planned Delphi support. It serves as a native Object Pascal toolset for developers building AI-integrated applications. `#freepascal` `#lazarus`
- **[delphi-ide-remote-mcp](https://github.com/soporte-defontsoft/delphi-ide-remote-mcp)** — Model Context Protocol server exposing RAD Studio toolchains directly to AI coding agents. Enables remote MSBuild execution, PAServer deployment, and DelphiLSP code navigation under per-workspace security boundaries. `#mcp` `#lsp` `#msbuild` `#paserver`
- **[pascal-mcp-sdk](https://github.com/frostney/pascal-mcp-sdk)** — FreePascal-native MCP (Model Context Protocol) server library — expose tools, resources, and prompts from Pascal programs to AI agents. Zero third-party dependencies, stdio + Streamable HTTP. `#pascal`
- **[Short-Long-Memory-LLM](https://github.com/FMXExpress/Short-Long-Memory-LLM)** — Short term long term AI agent memory system using fine-tuning, priors, and RAG. `#pascal`
- **[Delphi-RAG-Lint](https://github.com/Alexl-git/Delphi-RAG-Lint)** — Delphi-native RAG engine and static linter combining symbol-exact analysis, fuzzy search, and Tree-sitter parsing with zero external runtime dependencies. `#rag` `#linter` `#tree-sitter` `#static-analysis`
- **[delphi-visual-studio-code-debugger](https://github.com/csm101/delphi-visual-studio-code-debugger)** — Delphi debugger integration with an embedded MCP server, giving AI assistants the ability to autonomously launch, inspect, and debug compiled Delphi binaries inside modern editors. `#mcp` `#vscode` `#dap`
- **[mormot2-ai](https://github.com/landrix/mormot2-ai)** — Comprehensive AI extension for mORMot 2 featuring native MCP server implementation, multi-provider LLM clients, vector embeddings, and RAG pipelines in Delphi and Free Pascal. `#mormot2` `#mcp` `#rag` `#vector-store`
- **[MARS](https://github.com/andrea-magni/MARS)** — High-performance Delphi REST framework with native Model Context Protocol (MCP) server support. Exposes Delphi business logic, database queries, and custom functions directly as tools for AI agents with Server-Sent Events (SSE). `#mcp` `#sse` `#delphi-12` `#openapi`
- **[MCPConnect](https://github.com/delphi-blocks/MCPConnect)** — Native Object Pascal implementation of the Model Context Protocol. Simplifies creating custom MCP tools and resource providers directly inside Delphi desktop and server applications. `#mcp` `#agent-tooling` `#delphi`
- **[xp-gate](https://github.com/boyingliu01/xp-gate)** — Deterministic 12-check quality gate verifying AI-generated Delphi code against architectural rules, requirement alignment, and test pass criteria for Claude Code workflows. `#quality-gate` `#claude-code` `#devex` `#code-review`
- **[lazagent_mcp](https://github.com/denis-1337/lazagent_mcp)** — A design-time Lazarus IDE package that exposes 86 MCP tools over Streamable HTTP, letting AI agents drive builds, the debugger, CodeTools, editors, and the form designer of a running IDE. It requires no Lazarus fork and uses stable package interfaces, making it a practical agent-integration layer for FreePascal/Lazarus development. `#mcp` `#lazarus` `#freepascal` `#ai-agent-tooling`
- **[pastree-mcp](https://github.com/SkliarOleksandr/pastree-mcp)** — Model Context Protocol server providing AI coding agents with a semantic AST index and navigation graph of Delphi project groups via PasTree. `#mcp` `#ast` `#claude-code` `#delphi`
- **[pastree-mcp](https://github.com/oskliar83/pastree-mcp)** — An MCP server that gives an AI coding agent (Claude Code, or any MCP client) a semantic index of a Delphi / Object Pascal project group, built by PasTree. `#pascal`
- **[object-pascal-tree](https://github.com/oskliar83/object-pascal-tree)** — object pascal AST parser `#pascal`
- **[VecMath](https://github.com/transportmodelling/VecMath)** — A Delphi library for high-performance vector math `#pascal`
- **[pastree-lsp](https://github.com/SkliarOleksandr/pastree-lsp)** — PasTree LSP Server and Delphi IDE/VS Code LSP clients `#pascal`
- **[pastree-lsp](https://github.com/oskliar83/pastree-lsp)** — PasTree LSP Server and Delphi IDE/VS Code LSP clients `#pascal`
- **[hybrid-code-rag-mcp](https://github.com/jakubstuglik/hybrid-code-rag-mcp)** — A local hybrid code-search MCP server (BM25 + dense embeddings in Qdrant, tree-sitter chunking) that explicitly supports Delphi/Pascal sources, letting AI agents like Claude retrieve and reason over Delphi codebases via incremental indexing and git branch/tag overlays. `#mcp` `#delphi` `#freepascal` `#tree-sitter`
- **[lazarus-mcp-assistant](https://github.com/tnt4brain/lazarus-mcp-assistant)** — Provides a Model Context Protocol (MCP) server specifically for the Lazarus IDE, enabling AI assistants to natively manipulate Object Pascal code, refactor, debug, and design forms. It bridges the gap between LLM tooling and Free Pascal/Lazarus development workflows. `#mcp` `#lazarus` `#freepascal` `#claude-code`
- **[mxLore](https://github.com/MicrotronX/mxLore)** — Native Pascal Model Context Protocol server providing persistent memory, session tracking, and tool execution for AI coding agents across Delphi and FreePascal/Lazarus. `#mcp` `#claude-code` `#freepascal` `#lazarus`
- **[MCPAuth4D](https://github.com/GDKsoftware/MCPAuth4D)** — OAuth 2.1 authorization server and client units that let multiple Delphi MCP servers share sign-in and link accounts from upstream identity providers. `#delphi` `#mcp` `#oauth`
- **[MustDevLLM](https://github.com/mustafaserghni/MustDevLLM)** — A Pascal module for RAD Studio/Delphi that unifies access to local (Ollama, LM Studio) and cloud LLM providers (OpenAI, Gemini, Claude, Qwen, DeepSeek), including an IDE-embedded active coding assistant with editor shortcuts. Useful for adding multi-provider LLM integration and AI-assisted editing directly into Delphi workflows. `#delphi` `#ollama` `#lm-studio` `#openai`
- **[DAI](https://github.com/geheimniswelten/DAI)** — DelphiAI - MCP for the Delphi IDE `#pascal`
- **[Delphi-RAG-Lint-Graph](https://github.com/Alexl-git/Delphi-RAG-Lint-Graph)** — Experimental pure-VCL interactive graph viewer for the Delphi-RAG-Lint symbol index: drill-in graph, structure panel (uses/init-final), search, click-to-jump into RAD Studio. Alpha. `#pascal`
- **[LingoFuse-Tools](https://github.com/PassByYou888/LingoFuse-Tools)** — LingoFuse 的接口生成层。一份 Pascal/C 声明，生成 20 种语言的 Service/Call、测试、构建脚本与知识库。零 IDL，零漂移。 `#pascal`
- **[delphi-mcp-forms](https://github.com/drcrck/delphi-mcp-forms)** — Exposes Delphi VCL and FireMonkey functions or forms as MCP tools. Form-based tools populate controls and wait for the user to confirm the action. `#delphi` `#mcp` `#vcl` `#fmx`
- **[ppm-mcp-tools](https://github.com/gustavoeenriquez/ppm-mcp-tools)** — Implements Model Context Protocol (MCP) servers in Object Pascal specifically designed for integration with Anthropic's Claude Code. Enables Delphi/Pascal developers to build and deploy native MCP tooling, bridging AI agents with local Pascal development workflows. `#mcp` `#claude-code` `#pascal` `#delphi`
- **[Delphi-MCP-Server](https://github.com/GDKsoftware/Delphi-MCP-Server)** — Pure Delphi MCP server listening on localhost:3000/mcp. Integrates with Claude Desktop, Cursor, and Claude Code to provide Delphi project context. `#mcp` `#claude-code` `#claude-desktop`
- **[LingoFuse-pasAgent-v3](https://github.com/PassByYou888/LingoFuse-pasAgent-v3)** — Industrial-grade agent framework v3 bringing multimodal (vision + text) agent capabilities and cross-language MCP-API generation to Pascal. Enables LLMs to invoke Pascal functions and process image inputs with zero client-side changes. `#mcp` `#multimodal` `#agents` `#delphi`
- **[VIE](https://github.com/gladir/VIE)** — Commande écrit en Pascal d'aide à l'Intelligence artificielle `#pascal`
- **[mcp-firebird](https://github.com/danieleteti/mcp-firebird)** — Delphi-native Model Context Protocol server interfacing with Firebird databases via fbclient. Enables LLMs to inspect schemas, optimize queries, and analyze execution plans safely using read-only defaults. `#mcp` `#firebird` `#database-ai` `#agent-tooling`
- **[delphi-compiler](https://github.com/JavierusTk/delphi-compiler)** — Wraps Delphi compiler execution into structured tool interfaces optimized for autonomous AI coding agents like Claude Code. It automates error feedback loops to allow LLMs to iteratively fix Object Pascal build errors. `#agent-tooling` `#claude-code` `#compiler` `#cli`
- **[daofy](https://github.com/chinawsb/daofy)** — Model Context Protocol server enabling AI assistants to compile Delphi projects and query domain-specific knowledge bases. Facilitates automated build validation and contextual code assistance in Object Pascal workflows. `#mcp` `#delphi` `#tooling` `#rag`
- **[MCP2Delphi](https://github.com/ThomasBornhaupt/MCP2Delphi)** — MCP2Delphi is a Delphi/VCL bridge that exposes forms, controls, diagnostics, and tools from existing Delphi applications to AI agents via the Model Context Protocol over a local Indy-based HTTP endpoint. It includes a drop-in TMcpFormBridge component, RTTI-based tool discovery, token-protected JSON-RPC, and an experimental ToolsAPI IDE automation package. `#mcp` `#vcl` `#delphi-12` `#indy`
- **[EncodingMCP](https://github.com/thvedel/EncodingMCP)** — A Delphi-built MCP server that gives AI coding assistants encoding-aware file read/write access, preserving Windows-1252, ISO-8859-x, UTF-16 and BOM/line-ending details that LLM tools would otherwise corrupt. Written in pure RTL Pascal with a DUnitX test suite, it is a practical example of Delphi-native MCP tooling for legacy codebases including Delphi projects. `#mcp` `#delphi-12` `#windows` `#encoding`
- **[Gemini-LLM-Client-for-Delphi](https://github.com/GabrielOnDelphi/Gemini-LLM-Client-for-Delphi)** — Provides a native Delphi client for interacting with the Google Gemini LLM API. Enables Delphi applications to integrate generative AI capabilities via REST calls. `#gemini` `#rest` `#llm` `#delphi`
- **[astronom](https://github.com/frncsgd/astronom)** — Free Pascal Lazarus project for astronomical calculations `#pascal`
- **[Delphi11LlamaCppBindings](https://github.com/Cypheros-de/Delphi11LlamaCppBindings)** — Modernized Delphi 11+ bindings for llama.cpp featuring full NVIDIA GPU/CUDA acceleration, Flash Attention, quantized KV cache, and multimodal vision inference via mtmd API. `#llama-cpp` `#cuda` `#gpu-acceleration` `#vision-ai`
- **[DPT — Delphi Processing Tools](https://github.com/WladiD/WDDelphiTools/tree/master/Projects/DPT)** — CLI Swiss Army knife for Delphi featuring a dedicated MCP debugger server. Enables Claude Code and other agents to start/stop debug sessions, set hardware breakpoints, inspect call stacks, read registers/memory, and run automated linting without opening the IDE. `#mcp` `#cli` `#debugger`
- **[mcp-server-delphi](https://github.com/danieleteti/mcp-server-delphi)** — Delphi implementation of the Model Context Protocol built on DMVCFramework. Uses RTTI and attributes to expose tools, resources, and prompts over stdio or HTTP streaming transports. `#mcp` `#dmvcframework` `#tools` `#delphi-12`
- **[velox-ui](https://github.com/amafjarkasi/velox-ui)** — VeloxUI — High-velocity, zero-dependency Object Pascal (Delphi VCL & Lazarus/Free Pascal LCL) desktop MVVM & Windows 11 Fluent UI micro-framework: DWM Mica, undocumented uxtheme dark scrollbars, GDI+ vector cards, High-DPI control fixers, flicker-free generic OwnerData virtual grids, and NT Kernel helpers. `#pascal`
- **[systemone-delphi](https://github.com/danieleteti/systemone-delphi)** — Delphi client for System One models (Jev, tev1 and nimble on Ollama): ask typed questions about a text (choice, score, noul) and get the answer, probabilities and confidence in milliseconds. Route, triage and classify with no text to parse. One unit, RTL only, tested on Delphi 12 and 13. Apache-2.0. `#pascal`
- **[LingoFuse-pasAgent](https://github.com/PassByYou888/LingoFuse-pasAgent)** — An industrial-grade Pascal agent framework enabling AI models to directly invoke and execute Pascal code. Provides pre-compiled binaries for immediate testing without requiring a development environment. `#agent` `#object-pascal` `#llm` `#mcp`
- **[VSoft.AnsiConsole](https://github.com/Memooaren7891/VSoft.AnsiConsole)** — Build rich, interactive console applications in Delphi using composable widgets, ANSI colors, and advanced formatting tools. `#pascal`
- **[onnx-pascal](https://github.com/e-delphi/onnx-pascal)** — A Pascal wrapper around the ONNX Runtime that lets Delphi/FreePascal applications load and execute ONNX machine learning models locally, enabling native inference (vision, NLP, embeddings) without external services. Useful as a foundation for embedding pre-trained models directly into VCL/FMX apps. `#onnx` `#delphi` `#freepascal` `#ml-inference`
- **[graphbuilder-npp](https://github.com/pisarev/graphbuilder-npp)** — Notepad++ plugin that plots the formula under your cursor `#pascal`
- **[RADAgent](https://github.com/kimmingul/RADAgent)** — RAD Agent is an agentic AI coding assistant docked inside RAD Studio for Delphi and C++Builder, bridging the IDE (editor, form designer, compiler, debugger) with the oh-my-pi agent runtime via RPC. It provides chat UI, IDE-aware tools, RAD Studio-specific agent skills, checkpoints, and multi-version BPL builds for RAD Studio 10.4–13. `#vcl` `#delphi-12` `#rad-studio` `#ai-agent`
- **[ShellDelphi](https://github.com/AnaLauraCorrea/ShellDelphi)** — Embeds a ConPTY-based PowerShell terminal directly into RAD Studio IDE to run interactive AI developer tooling like Claude Code. Enables agentic CLI workflows and terminal-based coding assistants inside native Delphi projects. `#claude-code` `#agent-tooling` `#ide-plugin` `#conpty`
- **[pascal-mcp](https://github.com/tina4stack/pascal-mcp)** — Model Context Protocol server enabling Claude and AI agents to interface with Free Pascal and Delphi RAD Studio environments. Provides tooling for codebase navigation, project building, and Pascal code manipulation. `#mcp` `#claude-code` `#free-pascal` `#rad-studio`
- **[delphi-loop](https://github.com/rm3g25/delphi-loop)** — A native Delphi framework providing agentic AI loops, multi-agent architecture, LLM integration, and RAG capabilities entirely in Object Pascal. It enables Delphi developers to build and orchestrate autonomous AI agents without relying on external Python or C++ dependencies. `#multi-agent` `#rag` `#delphi` `#native`
- **[code-intel](https://github.com/SecondLifes/code-intel)** — Provides a 17-tool MCP server plus hybrid semantic+keyword code search and RAG chat with explicit first-class support for Delphi/Pascal among ~45 languages, enabling AI agents to intelligently index and query Delphi codebases. Useful for wiring Delphi projects into Claude/LLM workflows for code retrieval and Q&A. `#mcp` `#rag` `#code-search` `#delphi`
- **[lib.SequentialVectors](https://github.com/TheLazyTomcat/lib.SequentialVectors)** — Provides base class (TSequentialVector) that can be used to implement both FIFO (queue) and LIFO (stack) vectors with items/entries of specific type. `#pascal`
- **[DelphiAST_MCP](https://github.com/Jazzic/DelphiAST_MCP)** — An HTTP-based MCP server that exposes Delphi Abstract Syntax Tree tools, enabling LLMs to dynamically parse, analyze, and understand Object Pascal code structures for advanced AI-assisted development. `#mcp` `#ast` `#delphi` `#code-analysis`
- **[mormot.ai](https://github.com/flydev-fr/mormot.ai)** — Provides a multi-provider LLM SDK supporting OpenAI, Anthropic, and Gemini, alongside a pgvector-based RAG stack specifically tailored for mORMot 2 in Object Pascal. It enables Delphi developers to build AI-driven applications with vector database integration and enterprise-grade ORM capabilities. `#mormot` `#rag` `#delphi` `#object-pascal`
- **[onnxpascal](https://github.com/ebalvis/onnxpascal)** — Provides native ONNX Runtime inference bindings for Object Pascal, enabling Delphi and Free Pascal developers to run machine learning models locally without relying on a C toolchain. It is highly useful for integrating AI inference directly into Pascal-based desktop or enterprise applications. `#onnx` `#inference` `#delphi` `#lazarus`
- **[PBFMapRenderer](https://github.com/amancini/PBFMapRenderer)** — Render Mapbox vector tiles (MVT/PBF) from MBTiles to a Delphi TCanvas — Mapbox GL style.json, expression engine, label placement, GDI+/Skia backends, zero runtime dependencies. `#pascal`
- **[sqlite-vec-for-Delphi](https://github.com/landrix/sqlite-vec-for-Delphi)** — Delphi/FreePascal bindings for sqlite-vec, bringing vector similarity search to SQLite for local RAG and embedding storage in Delphi AI applications. It enables lightweight, embeddable semantic search without external vector databases. `#delphi` `#freepascal` `#sqlite` `#vector-search`
- **[localpal](https://github.com/FMXExpress/localpal)** — Provides a Delphi/Object Pascal wrapper for llama.cpp, enabling local execution of LLMs entirely within Delphi applications without relying on cloud APIs. It bridges native Delphi code with C/C++ AI libraries for on-device inference. `#delphi` `#local-llm` `#llama-cpp` `#object-pascal`
- **[lazfpc-mcp](https://github.com/jedt3d/lazfpc-mcp)** — Provides an MCP server for the Lazarus IDE and Free Pascal Compiler, exposing Language Server Protocol (LSP) capabilities to AI agents for Object Pascal code intelligence and tooling. It enables AI assistants to interact with FPC/Lazarus project structures and leverage LSP-driven code analysis. `#mcp` `#lsp` `#lazarus` `#freepascal`
- **[TSWebDriver4Delphi](https://github.com/GabrielTrigo/TSWebDriver4Delphi)** — TSWebDriver4Delphi is a library for Web Testing and Automation `#pascal`
- **[localvector](https://github.com/FMXExpress/localvector)** — A local vector generation and search via sqlite as a CLI. `#pascal`
- **[Delphi-LSP-MCP-Server](https://github.com/SkybuckFlying/Delphi-LSP-MCP-Server)** — Routes Model Context Protocol requests directly to Embarcadero's official DelphiLSP.exe for compiler-backed code intelligence: symbol lookups, definitions, and references. `#mcp` `#delphilsp`
- **[MzAgent](https://github.com/liumazi/MzAgent)** — A lightweight Delphi/Object Pascal implementation of the ReAct (Reasoning and Acting) pattern for building AI agents. Provides foundational architecture for creating LLM-powered agents that can reason and execute tools natively in Pascal. `#delphi` `#object-pascal` `#react` `#llm`
- **[DelphiMCP](https://github.com/paud/DelphiMCP)** — A Model Context Protocol SDK for Delphi, enabling Object Pascal developers to build MCP servers or clients that expose Delphi applications and tools to LLM agents like Claude. Low visibility (3 stars) but directly fills the Delphi MCP tooling gap. `#mcp` `#delphi` `#pascal` `#llm`
- **[fp-h2pas](https://github.com/gcarreno/fp-h2pas)** — A tool that translates C header files into Object Pascal `#pascal`
- **[altium-mcp](https://github.com/flaco-source/altium-mcp)** — A Delphi-based MCP server that bridges AI code editors like Cursor to Altium Designer, enabling LLM-driven PCB design automation via DelphiScript. `#mcp` `#delphiscript` `#altium` `#cursor`
- **[DelphiAST](https://github.com/oskliar83/DelphiAST)** — Delphi language AST parser `#pascal`
- **[onnx2Delphi](https://github.com/wakswaks/onnx2Delphi)** — Delphi 调用 ONNXRuntime 加载 YOLOv5 ONNX 模型 `#pascal`
- **[delphi-ollama](https://github.com/dec/delphi-ollama)** — DecSoft's Delphi library provides a native Object Pascal client for the Ollama REST API, enabling Delphi/FMX applications to run local LLM inference (chat, completions, model management) without external dependencies. Its recent maintenance and clean API wrapper make it a practical bridge for integrating locally hosted models into Delphi AI workflows. `#delphi` `#ollama` `#llm` `#local-inference`
- **[awesome-pascal](https://github.com/Fr0sT-Brutal/awesome-pascal)** — A comprehensive curated list of Delphi and Free Pascal libraries, including AI, LLM, and NLP related clients, bindings, and tools. It acts as a primary discovery hub for finding Object Pascal resources applicable to AI development workflows. `#delphi` `#freepascal` `#llm` `#nlp`
- **[DWScript-MCP](https://github.com/EricGrange/DWScript-MCP)** — Model Context Protocol server for DelphiWebScript (DWScript), allowing AI agents to evaluate scripts, inspect AST symbols, and execute Pascal code dynamically. `#mcp` `#dwscript` `#pascal-script` `#delphi`
- **[Edge-OpenAI-Realtime](https://github.com/MaxiDonkey/Edge-OpenAI-Realtime)** — Provides a Delphi VCL component utilizing WebView2 to interface with the OpenAI Realtime API, enabling both WebRTC-based voice and text interactions. It features a decoupled, UI-free core for reusable integration of real-time multimodal AI capabilities into Delphi applications. `#vcl` `#delphi` `#openai` `#realtime-api`
- **[xcursor](https://github.com/igorskyflyer/xcursor)** — 🐭 A Delphi application that allows you to manage your PC's cursor files and apply multiple system cursors at once. 🥏 `#pascal`
- **[mcp-delphi](https://github.com/flydev-fr/mcp-delphi)** — Model Context Protocol server enabling LLM agents to compile, clean, and manage Delphi and Free Pascal/Lazarus projects directly. Bridges external AI tooling with command-line Pascal toolchains. `#mcp` `#delphi` `#lazarus` `#fpc`
- **[pascal-lsp-types](https://github.com/mmfbr/pascal-lsp-types)** — Language Server Protocol (LSP) implementation for Pascal/Delphi `#pascal`
- **[OllamaDelphi](https://github.com/santanajr/OllamaDelphi)** — A Pascal client library for the Ollama API, enabling Delphi/FreePascal applications to run local LLM inference (chat, completions, model management). Useful as a foundation for adding offline AI capabilities to Delphi apps, though the small star count and sparse activity suggest a minimal wrapper. `#ollama` `#llm` `#local-inference` `#rest-client`
- **[SQLAny_DelphiMCP](https://github.com/kusibehan/SQLAny_DelphiMCP)** — Tiny Delphi/Pascal Model-Context-Protocol implementation `#pascal`
- **[OnyxEngine](https://github.com/ErlonLy/OnyxEngine)** — Modular memory analysis, reverse engineering platform & Ring-0 kernel instrumentation suite with native Rust engine and Model Context Protocol (MCP) support. `#pascal`
- **[Minesweeper](https://github.com/KimMadsen/Minesweeper)** — AI generated minesweeper in Delphi `#pascal`
- **[grid-server](https://github.com/zedxxx/grid-server)** — Grid - a local HTTP server for generating vector tiles (in KML and GeoJSON formats) with various geographic/coordinate grids. `#pascal`
- **[osmap](https://github.com/serbod/osmap)** — Vector maps engine written on Pascal (Delphi/Lazarus), for OSM maps `#pascal`
- **[Ollama4Delphi](https://github.com/Code4Delphi/Ollama4Delphi)** — Tooling for Delphi / Object Pascal. `#pascal`
- **[Ollama-Delphi-Gui](https://github.com/nextosai/Ollama-Delphi-Gui)** — A Delphi GUI client for interacting with local Ollama models, providing a straightforward interface for LLM chat and inference. Useful for Delphi developers looking to integrate or test local AI models within native Windows applications. `#ollama` `#vcl` `#llm`
- **[Gemini4Delphi](https://github.com/dnspsv/Gemini4Delphi)** — Class developed for communication between Delphi applications with Gemini Google AI `#pascal`
- **[Delphi-Ollama](https://github.com/edwinyzh/Delphi-Ollama)** — A lightweight Delphi library providing direct API client integration for local LLM execution via Ollama. It enables Delphi developers to easily interact with and query models hosted on a local Ollama instance. `#ollama` `#delphi` `#local-llms` `#api-client`

---

## Agent Skills, Prompts & DevEx

*Curated instructions, prompt templates, token optimization utilities, and skill definitions enabling AI coding assistants (Claude Code, Cursor, Codex) to build idiomatic Delphi applications.*

🔍 **Live GitHub Searches:** [`claude code delphi`](https://github.com/search?q=claude+code+delphi&type=repositories&s=updated&o=desc) · [`delphi prompt engineering`](https://github.com/search?q=delphi+prompt+engineering&type=repositories&s=updated&o=desc) · [`delphi test automation`](https://github.com/search?q=delphi+test+automation&type=repositories&s=updated&o=desc)

- **[trysil-ai-skills](https://github.com/davidlastrucci/trysil-ai-skills)** — A collection of LLM skills (e.g., for Claude Code or similar agents) tailored to the Trysil Delphi ORM, covering ORM usage, JSON, and HTTP patterns. It enhances AI-assisted Delphi development by giving LLMs domain-specific knowledge of a real Object Pascal ORM library. `#delphi` `#llm-skills` `#claude-code` `#orm`
- **[delphi-ai-skills](https://github.com/danieleteti/delphi-ai-skills)** — Collection of domain-specific instructions and skills enabling LLMs like Claude, Gemini, and Cursor to generate idiomatic Delphi, DMVCFramework, and JSON-RPC code. It standardizes Delphi coding conventions and anti-pattern detection across AI programming assistants. `#claude-code` `#cursor` `#dmvcframework` `#prompt-engineering`
- **[ClaudeCode TokenVampire](https://github.com/GabrielOnDelphi/ClaudeCode_TokenVampire)** — Real-time token usage monitor for Claude Code sessions. Displays rolling window quotas, cache hit rates, and cost estimates via offline log analysis. `#claude-code` `#devex` `#token-optimization`
- **[Claude-Tools-for-Delphi](https://github.com/GabrielOnDelphi/Claude-Tools-for-Delphi)** — Provides configured skills, prompts, and agent workflows tailored for Claude Code in Delphi environments. Enables automated Delphi code analysis and project management directly through Anthropic's CLI tooling. `#claude-code` `#agent-tooling` `#prompt-optimization` `#delphi`
- **[pascal-skills-faa](https://github.com/fabianoallex/pascal-skills-faa)** — Provides reusable Claude Code skills tailored to Object Pascal, targeting dual-compiler Delphi/Lazarus workflows. Useful for AI-assisted coding agents working on Pascal codebases. `#claude-code` `#delphi` `#lazarus` `#freepascal`
- **[delphi-legacy-skills](https://github.com/kiviancristaldo/delphi-legacy-skills)** — A collection of agent skills (PowerShell-packaged, e.g. for Claude Code) aimed at working with legacy Delphi codebases, providing AI-assisted analysis and modernization workflows for Object Pascal. Its very low star count and lack of description limit confidence, but the name and recent activity suggest genuine Delphi-focused AI tooling. `#claude-code` `#agent-skills` `#delphi` `#legacy-code`
- **[delphi-ai-dev](https://github.com/ondrnovy/delphi-ai-dev)** — AI-assisted development workflow for Delphi XE7 VCL applications featuring agent skills, automated build/test feedback loops, and UI Automation testing. `#agent-skills` `#testing` `#ui-automation` `#delphi-xe7`
- **[Toon4D](https://github.com/GDKsoftware/Toon4D)** — Delphi library encoding JSON data into TOON format to cut token usage in LLM prompts by 30-60%. Optimizes context window consumption and API billing for data-heavy AI workflows. `#delphi` `#llm` `#prompt-optimization` `#json`
- **[delphi-accessibility-framework](https://github.com/MaxLogic/delphi-accessibility-framework)** — Provides AI-agent application control and screen-reader accessibility hooks for Delphi 12 VCL applications, enabling LLM agents to interact with and navigate desktop UIs. `#vcl` `#delphi-12` `#agent-ui-control` `#accessibility`
- **[agent-skills](https://github.com/esegece-com/agent-skills)** — Provides AI agent skills that teach coding assistants (Claude Code, GitHub Copilot, Cursor, Codex CLI, JetBrains Junie) how to correctly use the eSeGeCe Delphi/C++Builder component libraries, improving AI-assisted Delphi development with these components. `#agent-skills` `#claude-code` `#copilot` `#cursor`
- **[delphi-dev](https://github.com/adrianosantostreina/delphi-dev)** — Plugin for Claude Code that enforces Delphi Style Guide, Clean Code, and SOLID principles during LLM agent interactions. It provides structured architectural guidance directly inside Delphi development workflows. `#claude-code` `#agent-tooling` `#prompt-optimization` `#clean-code`
- **[DAPUG-2026](https://github.com/omonien/DAPUG-2026)** — Materials from a comprehensive DAPUG workshop focused on AI-assisted Delphi development and integrating AI features directly into Delphi applications. Provides valuable practical patterns and examples for Delphi developers looking to leverage LLMs in their workflows. `#delphi` `#ai-integration` `#workshop` `#llm`
- **[PiAgent](https://github.com/kimmingul/PiAgent)** — AI coding assistant plugin for RAD Studio (Delphi/C++Builder) powered by the oh-my-pi agent, providing IDE tools, inline and next-edit suggestions, and approval-gated VCL/FMX form edits with English/Korean support. Directly enhances AI-assisted Delphi development workflows. `#delphi` `#rad-studio` `#vcl` `#fmx`
- **[HTML-To-Delphi-FMX](https://github.com/dondonondon/HTML-To-Delphi-FMX)** — Provides agent skills and prompts enabling AI coding assistants to translate HTML/CSS design specs directly into native Delphi FMX code. Automates UI layout generation to accelerate cross-platform frontend development in Object Pascal. `#agent-skills` `#fmx` `#delphi` `#ui-conversion`
- **[DjChat-Expert](https://github.com/djdance/DjChat-Expert)** — A Pascal-written IDE expert/plugin that embeds an AI vibe-coding chat assistant directly into the Delphi IDE, enabling LLM-assisted code generation and editing for Object Pascal developers. Low traction (2 stars) but actively maintained and directly improves the Delphi AI developer experience. `#delphi` `#ide-plugin` `#llm` `#ai-assistant`
- **[skills](https://github.com/Code4Delphi/skills)** — An example 'Agent Skill' repository (Portuguese description) demonstrating how to author skills for use with AI coding agents like Claude Code in Delphi application workflows. Marginal utility given only 3 stars and sample-skill scope, but it is directly aimed at Delphi + AI agent tooling. `#agent-skills` `#claude-code` `#delphi`
- **[delphi-library-expert](https://github.com/SecondLifes/delphi-library-expert)** — A curated ecosystem of AI agent rules, skills, and steering prompts (PowerShell-installable) that configures LLM assistants like Claude Code to act as senior Delphi 13 library and VCL component architects, providing Delphi-specific coding conventions and component design guidance. `#claude-code` `#agent-skills` `#vcl` `#delphi-13`
- **[delphi-expert](https://github.com/SecondLifes/delphi-expert)** — An opinionated collection of AI agent rules, skills, and steering configurations (e.g., for Claude Code-style tools) tailored to Delphi/Object Pascal development, helping LLMs follow idiomatic Delphi conventions. Low star count, but directly useful as dev-experience tooling for AI-assisted Delphi workflows. `#claude-code` `#agent-skills` `#rules` `#delphi`
- **[EditInVsCodeDelphiPlugin](https://github.com/csm101/EditInVsCodeDelphiPlugin)** — Bridges the Delphi IDE with Visual Studio Code, enabling developers to leverage VS Code's AI extensions (like GitHub Copilot) for Delphi source code editing. It enhances the AI-assisted development experience by allowing seamless context switching from the native IDE to an AI-enabled editor. `#delphi` `#copilot` `#vs-code` `#devex`
- **[claude-plugins](https://github.com/delphi-blocks/claude-plugins)** — A Claude Code plugin marketplace from delphi-blocks that packages Delphi-oriented plugins/skills for AI-assisted development workflows, enabling Claude Code to work more effectively with Object Pascal projects. `#claude-code` `#delphi` `#agent-tooling` `#devex`
- **[AI-Assistant-for-Delphi](https://github.com/Cypheros-de/AI-Assistant-for-Delphi)** — An IDE plugin that integrates AI assistant capabilities directly into the Delphi IDE to enhance developer workflows. It provides inline AI assistance, reducing context switching for Delphi developers. `#delphi` `#ide-plugin` `#ai-assistant` `#devex`
- **[dmvcframework-skills](https://github.com/danieleteti/dmvcframework-skills)** — A collection of Claude Code skills (Markdown context files) for DMVCFramework, the leading Delphi MVC/REST framework, enabling AI-assisted code generation aligned with DMVCFramework conventions. Directly useful for Delphi developers integrating LLM-driven tooling into their workflow. `#claude-code` `#delphi` `#dmvcframework` `#llm`
- **[lazarus-spec-kit](https://github.com/delphicleancode/lazarus-spec-kit)** — An opinionated ecosystem of rules, skills, and steerings designed to bring state-of-the-art AI-assisted development to FreePascal and Lazarus. It provides structured context to guide AI agents in generating and analyzing Object Pascal code. `#lazarus` `#freepascal` `#agent-skills` `#steerings`

---

## Code Intelligence & LSP (Language Server Protocol)

*Language Server Protocol (LSP) engines and symbol indexers that feed deep semantic understanding, definitions, and call hierarchies of large Pascal workspaces to AI coding assistants.*

🔍 **Live GitHub Searches:** [`delphi lsp`](https://github.com/search?q=delphi+lsp&type=repositories&s=updated&o=desc) · [`pascal lsp`](https://github.com/search?q=pascal+lsp&type=repositories&s=updated&o=desc) · [`language server protocol pascal`](https://github.com/search?q=language+server+protocol+pascal&type=repositories&s=updated&o=desc)

- **[cli](https://github.com/nikrun/cli)** — Nikrun CLI is a zero-config toolchain for Free Pascal that bundles SDK management, a nik.yaml build system, package manager, and a built-in Language Server (nik lsp) in a single native binary. Its deterministic --json output, CI detection, and LSP protocol library make it well-suited for AI agents and modern editor integrations in Object Pascal workflows. `#lsp` `#free-pascal` `#toolchain` `#ai-agents`
- **[PaskalCPP](https://github.com/tinyBigGAMES/PaskalCPP)** — PaskalCPP includes a native Delphi-built compiler and Language Server Protocol implementation for code diagnostics and editor integration. It provides an architecture reference for implementing custom LSP servers and AST parsing in Object Pascal. `#lsp` `#delphi` `#static-analysis` `#compiler`
- **[fpls](https://github.com/iam-afk/fpls)** — fpls is a full-featured Language Server Protocol implementation for Turbo Pascal 7 and Free Pascal 3.2.2, providing formatting, diagnostics, navigation, hover, completion, inlay hints, and code actions. It directly reads TPU/TURBO.TPL binaries and ships a Neovim plugin, making it valuable tooling for Pascal development and AI-assisted coding workflows. `#lsp` `#freepascal` `#turbo-pascal` `#neovim`
- **[DelfNav](https://github.com/pmcgee69/DelfNav)** — Adds implementation, definition, type definition, and reference navigation for Delphi source files in LSP editors, including navigation from interfaces to implementing classes. `#delphi` `#lsp` `#code-navigation`
- **[pascal-language-server](https://github.com/genericptr/pascal-language-server)** — Production-grade Language Server Protocol implementation for Pascal and FreePascal. Provides cross-editor code completion, jump-to-definition, and symbol navigation essential for modern developer tooling and agent context extraction. `#lsp` `#code-intelligence` `#freepascal` `#lazarus`
- **[Delphi4VSCode](https://github.com/herlondf/Delphi4VSCode)** — A VS Code extension that brings a full Delphi development workflow outside the RAD Studio IDE, integrating DelphiLSP autocompletion, a visual .dfm designer, MSBuild compilation, debugging, and DUnitX testing. Its LSP-based Delphi tooling is useful for modern editor-driven and AI-assisted Delphi development setups. `#lsp` `#vs-code` `#delphi` `#msbuild`
- **[delphi-lsp](https://github.com/IvoRNF/delphi-lsp)** — A Language Server Protocol implementation for Delphi written in Go, providing code intelligence capabilities that can power IDE features and AI-assisted development workflows. `#lsp` `#delphi` `#go` `#code-intelligence`
- **[Pascal-Language-Server](https://github.com/elenderg/Pascal-Language-Server)** — An LSP server implementation providing Pascal-specific code intelligence (diagnostics, completion, hover, Go to Definition, Find References, Rename) for Delphi/FreePascal source in modern editors. Written in TypeScript, it enables editor-agnostic tooling and could serve as a foundation for AI-assisted coding workflows around Object Pascal. `#lsp` `#delphi` `#freepascal` `#typescript`
- **[delphi-lookup](https://github.com/JavierusTk/delphi-lookup)** — High-speed symbol indexer and Delphi LSP provider designed to feed exact code context and symbol references across complex unit hierarchies directly to AI coding agents. `#lsp` `#code-intelligence` `#symbol-search` `#delphi`
- **[pascal-lsp](https://github.com/andrei-markeev/pascal-lsp)** — Implements a high-performance Language Server Protocol backend for Pascal from scratch. Provides semantic analysis and code intelligence essential for AI coding assistants and modern IDE integrations. `#lsp` `#object-pascal` `#freepascal` `#static-analysis`
- **[LSP-Pascal-Library](https://github.com/rickard67/LSP-Pascal-Library)** — Object Pascal client library implementing the LSP protocol. Enables building custom CLI tools, CI verification bots, and agent integrations that query language servers. `#lsp` `#delphi` `#library`

---

## AST, DFM & Codebase Analysis

*AST parsers, form extractors, and static analyzers that translate Object Pascal source files and binary DFMs into structured tokens for LLMs and automated refactoring.*

🔍 **Live GitHub Searches:** [`delphi ast`](https://github.com/search?q=delphi+ast&type=repositories&s=updated&o=desc) · [`pascal ast`](https://github.com/search?q=pascal+ast&type=repositories&s=updated&o=desc) · [`delphi static analysis`](https://github.com/search?q=delphi+static+analysis&type=repositories&s=updated&o=desc)

- **[object-pascal-tree](https://github.com/SkliarOleksandr/object-pascal-tree)** — An Object Pascal AST parser that enables static code analysis and structural code comprehension. It provides foundational tooling for building AI-powered code intelligence features, such as context extraction for LLM-based Delphi code generation and refactoring. `#object-pascal` `#ast` `#code-analysis` `#static-analysis`
- **[Markdown4D](https://github.com/GDKsoftware/Markdown4D)** — High-speed CommonMark/GFM parser featuring a public AST and streaming parsing. Essential for parsing, formatting, and rendering LLM streaming responses in VCL and FMX interfaces. `#ast` `#markdown` `#vcl` `#fmx`
- **[ASTBuilder](https://github.com/exsystem/ASTBuilder)** — A pure Pascal AST generator that lets developers define custom language grammars to produce abstract syntax trees, useful for building code analysis, transpilation, or LSP-adjacent tooling in Delphi/FreePascal. Its pure-Pascal implementation makes it directly integrable into Delphi or Lazarus projects. `#delphi` `#freepascal` `#lazarus` `#ast`
- **[object-pascal-spec](https://github.com/oskliar83/object-pascal-spec)** — A formal Object Pascal language specification distilled from official docs and real Delphi projects, specifically structured for building AST parsers and code-analysis tooling. Useful groundwork for Delphi-focused LSPs, static analyzers, or AI code-intelligence pipelines, though its tiny community (4 stars) limits proven adoption. `#spec` `#ast` `#parsing` `#delphi`
- **[StaticCodeAnalyser](https://github.com/nrodear/StaticCodeAnalyser)** — Static analysis engine for Delphi and Free Pascal with 200+ AST and DFM checks. Emits SARIF reports for automated agent-driven review and CI/CD quality gates. `#ast` `#sarif` `#delphi-12` `#lazarus`
- **[undelphi](https://github.com/ATRAPSLLC/undelphi)** — A Rust-based static analysis library for Delphi, C++Builder, and Free Pascal binaries that extracts metadata such as RTTI, VMTs, and DFM forms. It provides foundational code intelligence capabilities that could power LSP servers, reverse engineering tools, or AI-driven code analysis workflows for legacy Delphi applications. `#freepascal` `#static-analysis` `#rtti` `#dfm`
- **[PyDelphiAST](https://github.com/vnmartinez/PyDelphiAST)** — PyDelphiAST is a Python-based parser that transforms Delphi .pas source files into organized syntactic (AST) structures, providing a foundation for Delphi code analysis, refactoring tooling, or supplying structured code context to LLM/AI workflows. `#ast` `#static-analysis` `#delphi` `#python`
- **[Tiger](https://github.com/tinyBigGAMES/Tiger)** — Tiger provides a Delphi-native compiler infrastructure that programmatically generates x86-64 binaries via a fluent API, offering foundational code generation and manipulation capabilities. It is highly relevant for building advanced Delphi-based AI coding tools, code analysis agents, or LLM-driven compilation pipelines. `#delphi` `#compiler` `#code-generation` `#windows`
- **[delphi-forms-parser](https://github.com/continuous-delphi/delphi-forms-parser)** — A standalone parser for VCL/FMX form files that produces a typed AST with full round-trip fidelity, directly enabling AI-driven code analysis, migration workflows, and LLM-based form transformation tasks. `#ast` `#vcl` `#fmx` `#code-analysis`
- **[Drtti](https://github.com/software-engineering-and-security/Drtti)** — Drtti is a Ghidra plugin that automates identification and extraction of Delphi RTTI structures from compiled binaries, making it a legitimate static-analysis utility for reverse engineering and auditing Delphi applications. Extracted type metadata can feed AI-assisted binary analysis or code-understanding workflows. `#static-analysis` `#ghidra` `#rtti` `#reverse-engineering`
- **[C2Pas-Jinja](https://github.com/tregubovav-dev/C2Pas-Jinja)** — Translates C header files into Pascal declarations using the CLang AST library and Jinja2 templates, providing useful tooling for bringing C/C++ libraries into Delphi or FreePascal via generated bindings. `#ast` `#clang` `#code-generation` `#delphi`
- **[DelphiAST](https://github.com/SkliarOleksandr/DelphiAST)** — A pure Delphi library for parsing Delphi/Object Pascal source code into an Abstract Syntax Tree (AST). It is a foundational tool for building code intelligence tools, refactoring utilities, static analysis, or LLM-based code comprehension workflows in Delphi. `#delphi` `#object-pascal` `#ast` `#static-analysis`
- **[ast-grep-pascal](https://github.com/fschetterer/ast-grep-pascal)** — Provides a Pascal language extension for ast-grep, enabling structural code search and pattern matching over Delphi/FreePascal ASTs. Useful as a retrieval or static-analysis layer feeding code context into LLM agents, MCP tooling, or automated refactoring pipelines. `#ast` `#static-analysis` `#delphi` `#freepascal`
- **[DelphiAST](https://github.com/RomanYankovsky/DelphiAST)** — Full-featured Abstract Syntax Tree (AST) generator for Delphi source code. The standard building block for building custom code refactorings, semantic analyzers, and LLM context extractors. `#ast` `#parsing` `#static-analysis` `#delphi`
- **[Neslib.Clang](https://github.com/neslib/Neslib.Clang)** — Delphi bindings for libclang. Enables AST parsing, semantic analysis, and tokenization of C/C++ headers to automate Delphi wrapper and binding generation. `#ast` `#libclang` `#delphi-12`
- **[postdfm](https://github.com/spiltcoffee/postdfm)** — Provides a TypeScript API for parsing, transforming, and generating Delphi Form (DFM) files, enabling programmatic manipulation of VCL/FMX UI structures. This can serve as an integration bridge for AI-driven code generation or refactoring pipelines that need to understand and modify Delphi form definitions. `#vcl` `#fmx` `#dfm` `#ast`

---

## Legacy Workflows & Encoding Bridges

*Tools solving character set encoding, line endings, and workspace friction when AI agents refactor legacy Delphi projects.*

🔍 **Live GitHub Searches:** [`delphi legacy utf8`](https://github.com/search?q=delphi+legacy+utf8&type=repositories&s=updated&o=desc) · [`delphi encoding bom`](https://github.com/search?q=delphi+encoding+bom&type=repositories&s=updated&o=desc)

- **[mcp-file-tools](https://github.com/dimitar-grigorov/mcp-file-tools)** — Transparently prevents character set corruption when AI assistants edit legacy Delphi 7 through 2007 projects by safely handling ANSI, Windows-1252, and UTF-8 with BOM while preserving CRLF line endings. `#legacy-migration` `#delphi-7` `#delphi-2007` `#utf-8-bom`
- **[chsdet](https://github.com/alexeydott/chsdet)** — Pure Delphi port of Mozilla's universal charset detector supporting Delphi 12 (Win32/Win64). Accurately identifies encodings, Windows code pages, and BOMs from raw streams or files without external DLLs. `#charset-detector` `#bom` `#mozilla` `#delphi-12`
- **[EncodingFixTool](https://github.com/MaxLogic/EncodingFixTool)** — Fast, parallel CLI utility tailored for Delphi projects to fix mixed legacy ANSI/UTF-8 encodings, enforce UTF-8 with BOM, and normalize CRLF line endings. Includes dedicated AI agent skills for Claude Code and Codex. `#utf-8-bom` `#encoding` `#crlf` `#cli`
- **[charset-enigma](https://github.com/rareMaxim/charset-enigma)** — Cross-platform Delphi charset and BOM detector (XE3 to 10.3+) supporting over 50 encodings (UTF-8, UTF-16, Cyrillic, Asian, European code pages) for legacy migration pipelines. `#charset` `#bom` `#cross-platform` `#delphi`
- **[claude-delphi](https://github.com/gsut/claude-delphi)** — Hooks, helper tools, and workspace guardrails for safely using Claude Code on large legacy Delphi codebases (700+ units, cp1254 encoding, CRLF line endings, DFM bindings, and compiler warning hygiene). `#claude-code` `#legacy-migration` `#cp1254` `#dfm`

---

## IDE Plugins & In-Editor Assistants

*AI-assisted chat, code generation, and inline refactoring embedded directly into RAD Studio via the ToolsAPI.*

🔍 **Live GitHub Searches:** [`delphi copilot`](https://github.com/search?q=delphi+copilot&type=repositories&s=updated&o=desc) · [`delphi ide plugin ai`](https://github.com/search?q=delphi+ide+plugin+ai&type=repositories&s=updated&o=desc) · [`rad studio ai`](https://github.com/search?q=rad+studio+ai&type=repositories&s=updated&o=desc)

- **[pasllm](https://github.com/BeRo1985/pasllm)** — A native Object Pascal LLM inference engine enabling on-device AI execution without external dependencies or API calls. It provides a purely pascal-based solution for running large language models directly within Delphi or Free Pascal applications. `#delphi` `#freepascal` `#object-pascal` `#llm-inference`
- **[ashley](https://github.com/roabraham/ashley)** — An all-in-one local AI assistant bundling llama.cpp, a PHP web interface, and a Free Pascal service manager, showcasing how FPC can orchestrate on-device LLMs in a no-cloud application. `#free-pascal` `#llama-cpp` `#local-llm` `#cef`
- **[Yutani.CHAOS](https://github.com/LaMitaOne/Yutani.CHAOS)** — A Delphi (FireMonkey + Skia4Delphi) GPU-accelerated holographic AI desktop companion integrating offline STT/TTS (Vosk, Piper, SAPI) and multi-provider LLM REST bridges (Ollama, LM Studio, Gemini, OpenRouter) with autonomous behavior and vision capabilities. Demonstrates practical Delphi-native AI application architecture including compute shaders, REST API clients, and system integration. `#fmx` `#delphi` `#llm` `#ollama`
- **[ChatGPT](https://github.com/HemulGM/ChatGPT)** — Cross-platform FireMonkey desktop and mobile client interfacing directly with the OpenAI API. Provides production-grade patterns for streaming chat completions, token handling, and multi-OS deployment in Delphi. `#fmx` `#delphi-12` `#openai-api` `#cross-platform`
- **[AstrobloQ](https://github.com/glscene/AstrobloQ)** — AstrobloQ is a Delphi-based application that simulates the Fermi Paradox using AI technologies. It serves as a practical example of building AI-driven simulations using Object Pascal. `#delphi` `#ai-simulation` `#fmx`
- **[FusionAI](https://github.com/AliDehbansiahkarbon/FusionAI)** — Comprehensive RAD Studio IDE plugin supporting OpenAI, Anthropic Claude, Google Gemini, and local Ollama instances for in-editor chat, inline code generation, and refactoring across Delphi XE5 to 12. `#rad-studio` `#toolsapi` `#multi-provider` `#delphi-12`
- **[delphi-react-bridge](https://github.com/josepcastellsportfolio/delphi-react-bridge)** — A complete demo showing an Object Pascal (Delphi/FPC, Horse) REST API over SQL Server with a local-LLM assistant that performs tool calling against read-only repository methods. Demonstrates practical Delphi/AI integration patterns: OpenAI-compatible endpoints, validated tool arguments, and dual Delphi/FPC compiler support. `#delphi-12` `#lazarus` `#freepascal` `#horse`
- **[rag-em-delphi-exemplos](https://github.com/regyssilveira/rag-em-delphi-exemplos)** — A complete RAG (retrieval-augmented generation) assistant implemented natively in Object Pascal for Delphi 13, featuring document ingestion (TXT, Markdown, DOCX, PDF via PDFium), lexical and vector search, local persistence, LLM integration, and a VCL application. Includes self-contained test suites and build scripts, making it a strong reference for building AI-powered Delphi applications. `#rag` `#vcl` `#delphi-13` `#llm`
- **[RadIA-Plugin](https://github.com/regyssilveira/RadIA-Plugin)** — RAD Studio plugin leveraging Open Tools API and WebView2 with Server-Sent Events (SSE) for conversational AI assistance and contextual code editing. `#ota` `#webview2` `#delphi-ide` `#sse`
- **[RAD Studio Smart CodeInsight — Claude Patch](https://blogs.embarcadero.com/rad-studio-13-smart-codeinsight-claude-patch-released/)** — Official Embarcadero patch adding Claude-powered code completion directly to Smart CodeInsight. `#official` `#rad-studio-13` `#getit`
- **[miniedit](https://github.com/andreaspeters/miniedit)** — MiniEdit is a Lazarus/FreePascal-based code editor with integrated Ollama AI support (F2 opens the AI panel), plus LSP code completion for Go, Pascal (pasls), and Python. It demonstrates practical AI-assisted development tooling written natively in Object Pascal. `#lazarus` `#freepascal` `#ollama` `#lsp`
- **[SmartInterview](https://github.com/PoisonIceStudios/SmartInterview)** — A local AI interview copilot built in Delphi VCL that combines Whisper speech transcription with a Qwen2.5 LLM engine, demonstrating practical integration of speech-to-text and local LLM inference in an Object Pascal desktop application. `#delphi` `#vcl` `#whisper` `#qwen2-5`
- **[Delphi AI Developer](https://github.com/Code4Delphi/Delphi-AI-Developer)** — Open-source RAD Studio plugin providing multi-provider AI chat, code completion, and refactoring directly inside the IDE. `#ide-plugin` `#toolsapi` `#multi-provider`
- **[delphi-lsp-claude](https://github.com/jareddavison/delphi-lsp-claude)** — Claude Code plugin that connects to Embarcadero DelphiLSP for diagnostics, symbols, definition lookup, and references. Requires RAD Studio 11 or newer. `#delphi` `#lsp` `#claude-code`
- **[theMIMER](https://github.com/KimMadsen/theMIMER)** — theMIMER is a full-featured agentic AI server with RAG, thinking-mode support, local LLM and OpenAI integration, built by a known Delphi community developer (Kim Madsen). It serves as a self-hosted AI backend that Delphi applications can integrate with, and the codebase itself is written in Delphi/Object Pascal. `#delphi` `#rag` `#llm-server` `#openai`

---

## AI Frameworks & Multi-Agent Orchestration

*Delphi-native architectures for building agentic workflows, RAG pipelines, and LLM applications.*

🔍 **Live GitHub Searches:** [`delphi agent`](https://github.com/search?q=delphi+agent&type=repositories&s=updated&o=desc) · [`pascal rag`](https://github.com/search?q=pascal+rag&type=repositories&s=updated&o=desc) · [`delphi vector`](https://github.com/search?q=delphi+vector&type=repositories&s=updated&o=desc)

- **[PasClaw](https://github.com/FMXExpress/PasClaw)** — Lightweight autonomous AI agent framework in Object Pascal featuring tool calling and task orchestration for Delphi and FreePascal. `#agents` `#tool-calling` `#fmx` `#vcl`
- **[Delphi-HelpChatAI](https://github.com/EtheaDev/Delphi-HelpChatAI)** — HelpChatAI is a VCL/FireMonkey component library that embeds an AI-powered contextual help assistant into Delphi applications, with RAG over app documentation, streaming LLM providers (Claude, OpenAI, Gemini, local models), and optional agentic actions that can inspect and fill forms. It demonstrates a mature Delphi-native AI integration pattern including WebView2 rendering, secure API key handling, and server-side engine deployment. `#vcl` `#fmx` `#llm` `#rag`
- **[SmartCore AI Components Pack](https://blogs.embarcadero.com/introducing-the-smartcore-ai-components-pack/)** — Official Embarcadero AI component suite with engine-agnostic connection components (OpenAI, Claude, Gemini, Ollama), structured JSON request handling, and direct UI data binding. `#official` `#rad-studio-13` `#getit`
- **[PRAXO-CORE for Delphi / Free Pascal](https://github.com/axisvela/praxo-core-delphi)** — Embeddable Object Pascal agent framework with an in-process execution loop, model adapters, an MCP client, policies, middleware, and checkpoints. `#delphi` `#freepascal` `#mcp` `#ai`
- **[MakerAI](https://github.com/gustavoeenriquez/MakerAi)** — Embedded framework for building AI-powered Delphi applications. Provides Vector RAG (HNSW + BM25), Graph RAG, autonomous multi-node agent thread pools, runtime-swappable LLM connectors, and MCP support. `#rag` `#agents` `#vector-db` `#fpc`

---

## Local / On-Device Inference (Delphi-Native)

*Run local LLMs, SLMs, and neural networks on-device without cloud dependencies, API keys, or external Python runtimes.*

🔍 **Live GitHub Searches:** [`delphi llama`](https://github.com/search?q=delphi+llama&type=repositories&s=updated&o=desc) · [`pascal onnx`](https://github.com/search?q=pascal+onnx&type=repositories&s=updated&o=desc) · [`delphi gguf`](https://github.com/search?q=delphi+gguf&type=repositories&s=updated&o=desc)

- **[PiperTTS4Delphi](https://github.com/LaMitaOne/PiperTTS4Delphi)** — Provides fully offline neural text-to-speech for Delphi 11/12/13 (Win64) by bridging Sherpa-ONNX/Piper TTS through a Lazarus/FPC DLL, with a threaded wrapper, streaming PCM callbacks, and SAPI fallback. A practical example of integrating ONNX-based AI inference into Delphi without C-header pain. `#delphi-12` `#lazarus` `#onnx` `#tts`
- **[CrossPascal](https://github.com/pisarev/crosspascal)** — Early-access Windows x64 SDK for Delphi and Free Pascal with native TVM inference, model conversion, and examples for vision, OCR, and language models. `#delphi` `#freepascal` `#tvm` `#local-ai`
- **[BoxedLLaMA](https://github.com/tinyBigGAMES/BoxedLLaMA)** — Delphi applications for Windows toolkit that automates llama.cpp server installation, updates, and GGUF model management from Hugging Face. `#llama-cpp` `#local-ai` `#delphi`
- **[VindexLLM](https://github.com/tinyBigGAMES/VindexLLM)** — Native Delphi GPU inference engine executing GGUF transformer models via Vulkan compute shaders. Zero external runtime dependencies (no Python, no CUDA)—requires only vulkan-1.dll. `#local-inference` `#gguf` `#vulkan-gpu` `#zero-dependency`
- **[LlamaKit](https://github.com/gustavoeenriquez/LlamaKit)** — Local LLM inference using llama.cpp GGUF models with compiled Windows DLLs and native Delphi wrapper components. `#llama-cpp` `#gguf` `#local`
- **[Ollama-Delphi-GUI](https://github.com/HuichanKIM/Ollama-Delphi-GUI)** — Delphi desktop client demonstrating real-time local model streaming and chat interface patterns over Ollama's REST API. `#ollama` `#vcl` `#desktop-ui`
- **[llama-cpp-delphi](https://github.com/Embarcadero/llama-cpp-delphi)** — Official Embarcadero wrapper around llama.cpp for local GGUF model execution. `#llama-cpp` `#embarcadero` `#official`
- **[TONNXRuntime](https://github.com/hshatti/TONNXRuntime)** — Microsoft ONNX Runtime bindings for FreePascal and Delphi for running pre-trained neural networks on desktop and edge devices. `#onnx` `#lazarus` `#delphi`

---

## Cloud LLM API Clients

*Robust, actively maintained Delphi SDKs for calling major AI provider APIs directly from Object Pascal.*

🔍 **Live GitHub Searches:** [`delphi openai`](https://github.com/search?q=delphi+openai&type=repositories&s=updated&o=desc) · [`delphi anthropic`](https://github.com/search?q=delphi+anthropic&type=repositories&s=updated&o=desc) · [`delphi gemini`](https://github.com/search?q=delphi+gemini&type=repositories&s=updated&o=desc) · [`delphi deepseek`](https://github.com/search?q=delphi+deepseek&type=repositories&s=updated&o=desc)

- **[openai-delphi](https://github.com/landgraf-dev/openai-delphi)** — Lightweight, clean OpenAI client with full FreePascal and Lazarus compatibility. `#openai` `#lazarus` `#fpc`
- **[DelphiAnthropic](https://github.com/MaxiDonkey/DelphiAnthropic)** — Full Anthropic SDK covering Claude 3.5 & 3.7, vision, prompt caching, tool use, batch processing, and streaming. `#anthropic` `#claude-3-7` `#prompt-caching`
- **[DelphiOpenAI](https://github.com/HemulGM/DelphiOpenAI)** — Feature-complete OpenAI client (ChatGPT, Whisper, DALL-E, embeddings, function calling). Also connects to Azure, DeepSeek, and Ollama. `#openai` `#gpt-4o` `#function-calling`
- **[DelphiGenAI](https://github.com/MaxiDonkey/DelphiGenAI)** — OpenAI client supporting GPT-4o, vision, audio, embeddings, and agentic workflows. `#openai` `#multimodal` `#embeddings`
- **[DelphiGemini](https://github.com/MaxiDonkey/DelphiGemini)** — Google Gemini SDK supporting multimodal prompts, code generation, caching, and fine-tuning. `#google-gemini` `#multimodal` `#caching`
- **[DelphiDeepseek](https://github.com/MaxiDonkey/DelphiDeepseek)** — DeepSeek reasoning model wrapper with local LM Studio compatibility. `#deepseek` `#reasoning` `#lm-studio`
- **[file2knowledge](https://github.com/MaxiDonkey/file2knowledge)** — Delphi reference implementation demonstrating OpenAI API integration, vector store search, and session-based RAG workflows. It serves as a practical blueprint for deep research and generative AI interactions in Object Pascal. `#delphi` `#openai` `#rag` `#vector-search`
- **[DelphiMistralAI](https://github.com/MaxiDonkey/DelphiMistralAI)** — Mistral SDK covering Codestral, vision, embeddings, and agentic conversations. `#mistral` `#codestral` `#embeddings`
- **[DelphiGroqCloud](https://github.com/MaxiDonkey/DelphiGroqCloud)** — Groq LPU cloud API wrapper for ultra-low latency model inference. `#groq` `#fast-inference` `#lpu`
- **[RDOpenAI](https://github.com/baumwollschaf/RDOpenAI)** — Event-driven Delphi component wrapper for interacting with the OpenAI ChatGPT API. Simplifies asynchronous streaming and response handling in VCL/FMX desktop applications. `#openai` `#chatgpt` `#cloud-llm` `#vcl`
- **[Gemini4Delphi](https://github.com/delmardelima/Gemini4Delphi)** — Lightweight Google Gemini bridge for Delphi. `#google-gemini` `#delphi`

---

## Testing & GUI Automation

*AI-driven and automated testing tools for validating Delphi application behavior.*

🔍 **Live GitHub Searches:** [`delphi test automation`](https://github.com/search?q=delphi+test+automation&type=repositories&s=updated&o=desc) · [`claude code delphi`](https://github.com/search?q=claude+code+delphi&type=repositories&s=updated&o=desc)

- **[Autopilot for Delphi](https://github.com/GabrielOnDelphi/Autopilot-for-Delphi)** — Drives running VCL/FMX forms via MCP or DUnitX: clicks controls, verifies labels, dismisses dialogs, and validates screens without moving the physical mouse. `#vcl` `#fmx` `#gui-automation` `#dunitx`

---

## Curated Lists & Community Directories

*Other curated directories and meta-catalogs in the Delphi ecosystem.*

🔍 **Live GitHub Searches:** [`awesome delphi`](https://github.com/search?q=awesome+delphi&type=repositories&s=updated&o=desc) · [`awesome pascal`](https://github.com/search?q=awesome+pascal&type=repositories&s=updated&o=desc)

- **[Awesome-AI-For-Delphi](https://github.com/GabrielOnDelphi/Awesome-AI-For-Delphi)** — Gabriel Moraru's curated repository collection that served as an early inspiration for structuring and expanding this modernized, MCP/LSP-focused, and automated discovery edition. `#curated-list` `#delphi-ai` `#inspiration`
- **[synopse/awesome-delphi](https://github.com/synopse/awesome-delphi)** — The classic comprehensive directory of open-source Delphi libraries, frameworks, components, and tools. `#awesome-list` `#delphi`

---

## Community & Resources (Extras)

> 📌 *General Delphi ecosystem resources — not AI-specific. Included as a bonus for developers navigating the broader Object Pascal community.*

### Türkiye (Turkish)
* [DelphiCan](https://www.delphican.com/)  
  Türkiye'nin en aktif ve kapsamlı Delphi & Object Pascal geliştirici topluluğu; VCL, FMX, modern mimariler, API ve yapay zekâ tartışmaları.
* [Delphi Türkiye Forum](https://www.delphiturkiye.com/forum/)  
  1998'den beri Türkiye Delphi ekosisteminin en köklü bilgi bankası ve teknik tartışma forumu (`delphiturkiye.com`).

### Forums & Q&A
* [Delphi-PRAXiS (English)](https://en.delphipraxis.net/) & [German Edition](https://www.delphipraxis.net/)  
  The largest independent global Delphi forum, featuring dedicated discussions on [AI-Assisted Coding](https://en.delphipraxis.net/forum/43-ai-assisted-coding/), LLM integration, and modern Pascal practices.
* [Reddit r/delphi](https://www.reddit.com/r/delphi/)  
  Active community subreddit for Delphi and Object Pascal news, tooling, and open-source project showcases.
* [Lazarus & Free Pascal Official Forum](https://forum.lazarus.freepascal.org/)  
  The official discussion hub and technical knowledge base for open-source Free Pascal (FPC) and Lazarus development.
* [Stack Overflow — Delphi Tag](https://stackoverflow.com/questions/tagged/delphi)  
  The official Q&A platform for Delphi and Object Pascal technical questions, with over 7,800 tagged questions and a deep archive of expert solutions.
* [Club Delphi](https://www.clubdelphi.com/) (Spain 🇪🇸)  
  Since 1996, the largest Spanish-language Delphi community, with active forums covering AI integration, MCP, KAI, and modern framework discussions.
* [Delphi-Treff](https://www.delphi-treff.de/) (Germany 🇩🇪)  
  A friendly German-language Delphi developer community with over 1.4 million archived articles, tutorials, and co-organizer of the Foren-Tage community events.
* [FireMonkey RU](https://fire-monkey.ru/) (Russia 🇷🇺)  
  The largest Russian-language FireMonkey and Delphi forum, officially listed by Embarcadero, covering rendering, styling, databases, and REST integration.
* [DevMedia / Clube Delphi](https://www.devmedia.com.br/delphi/) (Brazil 🇧🇷)  
  The largest Portuguese-language software development portal and knowledge base, featuring extensive enterprise Delphi architectures and API tutorials.
* [Australian Delphi Users Group (ADUG)](https://www.adug.org.au/) (Australia 🇦🇺)  
  Australia's official Delphi user group with an active forum, annual symposium, and branch meetings, featuring dedicated AI discussion categories.

### Telegram Groups
* [Delphi Developers (@delphidevelopers)](https://t.me/delphidevelopers)  
  Independent and very active Telegram group monitored by Embarcadero staff, with cross-links to Discord and Slack communities.
* [Delphi BR (@delphibr)](https://t.me/delphibr)  
  Active verified community channel connecting thousands of Brazilian Delphi engineers, discussing clean code, REST, and AI tooling.
* [Delphi & Lazarus (@Delphi_Lazarus)](https://t.me/Delphi_Lazarus)  
  Russian-language Telegram group for Delphi and Lazarus developers, with dedicated sub-channels for databases, graphics, and Android development.

### Discord Servers
* [Delphi Community](https://delphi-community.com/)  
  A vibrant Discord server with 1,300+ members supporting 20 languages, backed by an active GitHub organization and community team.
* [Delphi Programmers](https://discord.gg/nAtEqhMHJK)  
  Independent Discord server actively monitored by Embarcadero staff, featuring dedicated channels for VCL, FMX, RTL, IDE tooling, and web development.

### YouTube Channels
* [Embarcadero Technologies](https://www.youtube.com/@EmbarcaderoTech)  
  Official Embarcadero YouTube channel with thousands of hours of free training, CodeRage conference recordings, and product deep-dives from beginner to advanced.
* [Alister Christie — LearnDelphi.tv](https://www.youtube.com/@codegearguru)  
  Delphi MVP with hundreds of video tutorials covering VCL, FireMonkey, FireDAC, cross-platform, and IDE productivity, from beginner to expert level.
* [Shaun Roselt](https://www.youtube.com/@ShaunRoselt)  
  Comprehensive Delphi VCL and FireMonkey tutorial series designed for absolute beginners, with hands-on project-based learning.
* [blangkonfa](https://www.youtube.com/@blangkonfa5124)  
  Delphi and FireMonkey (FMX) video tutorials and practical development demonstrations.
* [The Silver Pascal Coder](https://www.youtube.com/@TheSilverPascalCoder)  
  Active channel covering Delphi, Free Pascal, and Lazarus on Linux, with content on design patterns, logging, and modern Object Pascal practices.

### Blogs, Podcasts & Magazines
* [Embarcadero Community & Developer Blogs](https://blogs.embarcadero.com/)  
  Official developer blogs, product updates, SmartCore AI news, and technical deep-dives from Embarcadero architects.
* [BeginEnd.net](https://www.beginend.net/)  
  The premier Object Pascal and Delphi news aggregator, syndicating blog posts from across the global Delphi and Free Pascal ecosystem.
* [The Podcast at Delphi.org](https://delphi.org/)  
  Jim McKeeth's long-running podcast and blog covering Object Pascal tools, news, community interviews, and emerging technologies.
* [Blaise Pascal Magazine](https://www.blaisepascalmagazine.eu/)  
  The only dedicated print and digital magazine for Object Pascal, covering Delphi, Free Pascal, Lazarus, and related technologies, published by the Dutch OPPascal Foundation.

### Learning & Training
* [LearnDelphi.org](https://learndelphi.org/)  
  Community-driven free learning platform created by Embarcadero, offering books, video courses, labs, and certification resources for all skill levels.
* [Claude Code Training for Delphi Developers](https://training.gdksoftware.com/)  
  Specialized hands-on training by GDK Software covering `CLAUDE.md` architecture, MCP setups, and Delphi agent workflows. `[Commercial]`

### Conferences & Events
* [CodeRage](https://blogs.embarcadero.com/coderage-2025/)  
  Embarcadero's flagship annual online developer conference — free and fully virtual, featuring 50+ expert sessions on Delphi, C++Builder, AI tools, and modern development over two weeks.
* [ITDevCon](https://itdevcon.it/)  
  Europe's most content-rich Delphi conference, organized by bit Time Professionals (Daniele Teti), with its 14th edition held in Milan covering DMVCFramework, HTMX, and AI integration.
* [Zlot Programistów Delphi](https://www.bsc.com.pl/zlot-programistow-delphi-2025/)  
  Poland's premier Delphi developer conference organized by BSC Polska, featuring technical talks from Polish experts and international guests including Embarcadero's Marco Cantù.

---

## Contributing

Found a tool we missed or haven't discovered yet? Please let us know by opening a [GitHub Issue](../../issues).

1. **Focus:** Must enhance Delphi or Object Pascal development with AI, MCP, LSP, AST analysis, or modern developer workflows.
2. **Quality & Distribution:** Open-source and actively maintained repositories are prioritized. Commercial tools must provide unique value and be clearly tagged `[Commercial]`.
3. **Review:** Suggestions are reviewed and qualifying entries are added in the next update cycle. Help us keep the catalog comprehensive!

---

## Stargazers Over Time

[![Star History Chart](https://api.star-history.com/svg?repos=cihadkocasahan/Awesome-Delphi-AI&type=Date)](https://star-history.com/#cihadkocasahan/Awesome-Delphi-AI&Date)

## Contributors

<a href="https://github.com/cihadkocasahan/Awesome-Delphi-AI/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=cihadkocasahan/Awesome-Delphi-AI" />
</a>

---

## Security & Disclaimer

> ⚠️ **Important Notice & Due Diligence**
>
> 1. **Index & Catalog Only:** This repository is an automated, community-curated index. Inclusion of any project does **not** constitute an endorsement, code audit, or verification of its security posture.
> 2. **Untested Third-Party Code:** The maintainers have **not** compiled, audited, executed, or tested every third-party repository, binary, script, or library referenced in this list.
> 3. **Developer Responsibility:** Before integrating third-party code, pre-compiled binaries (`.dll`, `.so`, `.bpl`), MCP servers, or dependencies into your local development environments, corporate workstations, or production systems, you are solely responsible for inspecting source code, validating build scripts, and conducting thorough security audits.
> 4. **No Warranty:** All resources and links are provided strictly *"as is"*, without warranty of any kind, express or implied. In no event shall the maintainers be held liable for any damages, vulnerabilities, data loss, or system compromises resulting from the use of linked software.
