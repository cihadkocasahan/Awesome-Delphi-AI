# Awesome Delphi AI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![Doğrulanmış Proje](https://img.shields.io/badge/Projeler-184%2B%20Do%C4%9Frulanm%C4%B1%C5%9F-blue?style=flat-square)](https://github.com/cihadkocasahan/Awesome-Delphi-AI) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](https://github.com/cihadkocasahan/Awesome-Delphi-AI/pulls) [![Son Güncelleme](https://img.shields.io/github/last-commit/cihadkocasahan/Awesome-Delphi-AI?style=flat-square)](https://github.com/cihadkocasahan/Awesome-Delphi-AI/commits)

<a href="README.md"><img src="https://flagcdn.com/20x15/gb.png" width="20" height="15" alt=""> English</a> &nbsp;·&nbsp; <a href="README.tr.md"><img src="https://flagcdn.com/20x15/tr.png" width="20" height="15" alt=""> <strong>Türkçe</strong></a>

> Modern Delphi ve Object Pascal geliştiricileri için yapay zekâ araçları, kütüphaneler, Model Context Protocol (MCP) sunucuları, LSP motorları ve otonom kodlama iş akışlarının açık kaynak ekosistem dizini ve kataloğu.
>
> 🔍 **Topluluk Destekli:** Periyodik olarak taranarak en güncel açık kaynak Delphi AI projelerini içerecek şekilde güncellenmektedir.

Bu katalog, Delphi geliştiricilerinin **geliştirici deneyimini (DevEx) ve modern mühendislik iş akışlarını** güçlendirmeye odaklanır. Tüm araç ve kütüphaneleri aşağıdaki içindekiler tablosunda kategorilere ayrılmış olarak bulabilirsiniz.

---

## İçindekiler

- [Yapay Zekâ Ajan Araçları ve MCP (Model Context Protocol)](#yapay-zekâ-ajan-araçları-ve-mcp-model-context-protocol) (87)
- [Ajan Becerileri, İstemler ve DevEx (Geliştirici Deneyimi)](#ajan-becerileri-i̇stemler-ve-devex-geliştirici-deneyimi) (23)
- [Semantik Kod Analizi ve Dil Sunucuları (LSP)](#semantik-kod-analizi-ve-dil-sunucuları-lsp) (11)
- [Sözdizimi (AST), DFM ve Statik Kod Analizi](#sözdizimi-ast-dfm-ve-statik-kod-analizi) (16)
- [Eski Projeler ve Karakter Kodlama (Encoding) Araçları](#eski-projeler-ve-karakter-kodlama-encoding-araçları) (5)
- [IDE Eklentileri ve Kodlama Asistanları](#ide-eklentileri-ve-kodlama-asistanları) (15)
- [Yapay Zekâ Mimarileri ve Çoklu Ajan (Agent) Yönetimi](#yapay-zekâ-mimarileri-ve-çoklu-ajan-agent-yönetimi) (5)
- [Yerel Model Çalıştırma (On-Device Inference)](#yerel-model-çalıştırma-on-device-inference) (8)
- [Bulut LLM API İstemcileri](#bulut-llm-api-i̇stemcileri) (11)
- [Test ve GUI Otomasyonu](#test-ve-gui-otomasyonu) (1)
- [Derlenmiş Listeler ve Topluluk Dizinleri](#derlenmiş-listeler-ve-topluluk-dizinleri) (2)
- [Topluluk ve Kaynaklar (Ekstra)](#topluluk-ve-kaynaklar-ekstra)
- [Katkıda Bulunma (Contributing)](#katkıda-bulunma-contributing)
- [Güvenlik Uyarısı ve Sorumluluk Reddi (Disclaimer)](#güvenlik-uyarısı-ve-sorumluluk-reddi-disclaimer)

---

## Yapay Zekâ Ajan Araçları ve MCP (Model Context Protocol)

*MCP sunucuları, otonom yapay zekâ kodlama ajanlarının (Claude Code, Cursor, Codex) Delphi derleyicileri, hata ayıklayıcıları, çalışan süreçler ve proje ağacıyla doğrudan iletişim kurmasını sağlar.*

🔍 **Canlı GitHub Aramaları:** [`delphi mcp`](https://github.com/search?q=delphi+mcp&type=repositories&s=updated&o=desc) · [`pascal mcp`](https://github.com/search?q=pascal+mcp&type=repositories&s=updated&o=desc) · [`delphi model context protocol`](https://github.com/search?q=delphi+model+context+protocol&type=repositories&s=updated&o=desc)

- **[Atlas-IDE-Expert](https://github.com/xKnockOut/Atlas-IDE-Expert)** — Atlas IDE Expert – a RAD Studio IDE plugin with its own language server for smarter code completion, navigation and refactoring in Object Pascal projects `#pascal`
- **[pdfcraft_pascal](https://github.com/ntlinhkana/pdfcraft_pascal)** — Lazarus/Free Pascal ile geliştirilmiş, belge işlemlerini (açma, döndürme, birleştirme, OCR, redaksiyon, dışa aktarma) paylaşılan bir CLI ve bir MCP sunucusu üzerinden sunan yerel Windows x64 PDF görüntüleyici ve düzenleyici; AI ajanlarının PDF'leri programatik olarak manipüle etmesini sağlar. Ayrıca Tesseract ile yerel OCR ve JSON araç-çağrısı otomasyon arayüzü içerir. `#mcp` `#lazarus` `#freepascal` `#cli`
- **[PasAI](https://github.com/herux/PasAI)** — An AI engineering library written from scratch in Free Pascal that aims to provide foundational AI capabilities with planned Delphi support. It serves as a native Object Pascal toolset for developers building AI-integrated applications. `#freepascal` `#lazarus`
- **[delphi-ide-remote-mcp](https://github.com/soporte-defontsoft/delphi-ide-remote-mcp)** — RAD Studio araç zincirlerini doğrudan yapay zekâ kodlama ajanlarına sunan Model Context Protocol sunucusu. Çalışma alanı bazlı güvenlik sınırları altında uzaktan MSBuild çalıştırma, PAServer dağıtımı ve DelphiLSP kod gezintisi sağlar. `#mcp` `#lsp` `#msbuild` `#paserver`
- **[pascal-mcp-sdk](https://github.com/frostney/pascal-mcp-sdk)** — FreePascal-native MCP (Model Context Protocol) server library — expose tools, resources, and prompts from Pascal programs to AI agents. Zero third-party dependencies, stdio + Streamable HTTP. `#pascal`
- **[Short-Long-Memory-LLM](https://github.com/FMXExpress/Short-Long-Memory-LLM)** — Short term long term AI agent memory system using fine-tuning, priors, and RAG. `#pascal`
- **[Delphi-RAG-Lint](https://github.com/Alexl-git/Delphi-RAG-Lint)** — Harici bağımlılık gerektirmeksizin sembol analizi, benzerlik araması ve Tree-sitter sözdizim denetimini birleştiren saf Delphi tabanlı RAG ve statik kod linter'ı. `#rag` `#linter` `#tree-sitter` `#static-analysis`
- **[delphi-visual-studio-code-debugger](https://github.com/csm101/delphi-visual-studio-code-debugger)** — Gömülü MCP sunucusu içeren Delphi hata ayıklayıcısı; yapay zekâ asistanlarına modern editörlerde derlenmiş Delphi ikililerini çalıştırma, denetleme ve hata ayıklama yeteneği kazandırır. `#mcp` `#vscode` `#dap`
- **[mormot2-ai](https://github.com/landrix/mormot2-ai)** — mORMot 2 mimarisi üzerine kurulu; Delphi ve Free Pascal için yerel MCP sunucusu, çoklu LLM istemcileri, vektör gömme (embedding) ve RAG iş akışları sunan yapay zekâ çatısı. `#mormot2` `#mcp` `#rag` `#vector-store`
- **[MARS](https://github.com/andrea-magni/MARS)** — Model Context Protocol (MCP) sunucu desteğine sahip yüksek performanslı Delphi REST çatısı. Delphi iş kurallarını, veritabanı sorgularını ve fonksiyonlarını Server-Sent Events (SSE) ile doğrudan yapay zekâ ajanlarına araç olarak açar. `#mcp` `#sse` `#delphi-12` `#openapi`
- **[MCPConnect](https://github.com/delphi-blocks/MCPConnect)** — Model Context Protocol protokolünün yerel Object Pascal uygulaması. Delphi masaüstü ve sunucu uygulamaları içinde özel MCP araçları ve kaynak sağlayıcıları oluşturmayı kolaylaştırır. `#mcp` `#agent-tooling` `#delphi`
- **[xp-gate](https://github.com/boyingliu01/xp-gate)** — Claude Code ve yapay zekâ ajanları tarafından üretilen Delphi kodlarını mimari kurallara, gereksinim uyumuna ve test kriterlerine göre denetleyen 12 aşamalı kalite kapısı. `#quality-gate` `#claude-code` `#devex` `#code-review`
- **[lazagent_mcp](https://github.com/denis-1337/lazagent_mcp)** — Lazarus IDE için tasarım zamanında çalışan bir paket; Streamable HTTP üzerinden 86 MCP aracı sunarak AI ajanlarının çalışan bir IDE'nin derleme süreçlerini, hata ayıklayıcısını, CodeTools'u, editörlerini ve form tasarımcısını kontrol etmesini sağlar. Lazarus fork'u gerektirmez ve kararlı paket arayüzlerini kullanır; bu da onu FreePascal/Lazarus geliştirme için pratik bir ajan entegrasyon katmanı haline getirir. `#mcp` `#lazarus` `#freepascal` `#ai-agent-tooling`
- **[pastree-mcp](https://github.com/SkliarOleksandr/pastree-mcp)** — PasTree aracılığıyla yapay zekâ kodlama ajanlarına Delphi proje gruplarının anlamsal AST indeksini ve kod gezinti grafiğini sunan Model Context Protocol sunucusu. `#mcp` `#ast` `#claude-code` `#delphi`
- **[pastree-mcp](https://github.com/oskliar83/pastree-mcp)** — An MCP server that gives an AI coding agent (Claude Code, or any MCP client) a semantic index of a Delphi / Object Pascal project group, built by PasTree. `#pascal`
- **[object-pascal-tree](https://github.com/oskliar83/object-pascal-tree)** — object pascal AST parser `#pascal`
- **[VecMath](https://github.com/transportmodelling/VecMath)** — A Delphi library for high-performance vector math `#pascal`
- **[pastree-lsp](https://github.com/SkliarOleksandr/pastree-lsp)** — PasTree LSP Server and Delphi IDE/VS Code LSP clients `#pascal`
- **[pastree-lsp](https://github.com/oskliar83/pastree-lsp)** — PasTree LSP Server and Delphi IDE/VS Code LSP clients `#pascal`
- **[hybrid-code-rag-mcp](https://github.com/jakubstuglik/hybrid-code-rag-mcp)** — A local hybrid code-search MCP server (BM25 + dense embeddings in Qdrant, tree-sitter chunking) that explicitly supports Delphi/Pascal sources, letting AI agents like Claude retrieve and reason over Delphi codebases via incremental indexing and git branch/tag overlays. `#mcp` `#delphi` `#freepascal` `#tree-sitter`
- **[lazarus-mcp-assistant](https://github.com/tnt4brain/lazarus-mcp-assistant)** — Provides a Model Context Protocol (MCP) server specifically for the Lazarus IDE, enabling AI assistants to natively manipulate Object Pascal code, refactor, debug, and design forms. It bridges the gap between LLM tooling and Free Pascal/Lazarus development workflows. `#mcp` `#lazarus` `#freepascal` `#claude-code`
- **[mxLore](https://github.com/MicrotronX/mxLore)** — Delphi ve FreePascal/Lazarus genelinde yapay zekâ kodlama ajanları için kalıcı hafıza, oturum takibi ve araç yürütme sunan yerel Pascal MCP sunucusu. `#mcp` `#claude-code` `#freepascal` `#lazarus`
- **[MCPAuth4D](https://github.com/GDKsoftware/MCPAuth4D)** — Birden fazla Delphi MCP sunucusunun ortak oturum açma kullanmasını ve kimlik sağlayıcılarındaki hesapları bağlamasını sağlayan OAuth 2.1 yetkilendirme sunucusu ve istemci birimleri. `#delphi` `#mcp` `#oauth`
- **[MustDevLLM](https://github.com/mustafaserghni/MustDevLLM)** — A Pascal module for RAD Studio/Delphi that unifies access to local (Ollama, LM Studio) and cloud LLM providers (OpenAI, Gemini, Claude, Qwen, DeepSeek), including an IDE-embedded active coding assistant with editor shortcuts. Useful for adding multi-provider LLM integration and AI-assisted editing directly into Delphi workflows. `#delphi` `#ollama` `#lm-studio` `#openai`
- **[DAI](https://github.com/geheimniswelten/DAI)** — DelphiAI - MCP for the Delphi IDE `#pascal`
- **[Delphi-RAG-Lint-Graph](https://github.com/Alexl-git/Delphi-RAG-Lint-Graph)** — Experimental pure-VCL interactive graph viewer for the Delphi-RAG-Lint symbol index: drill-in graph, structure panel (uses/init-final), search, click-to-jump into RAD Studio. Alpha. `#pascal`
- **[LingoFuse-Tools](https://github.com/PassByYou888/LingoFuse-Tools)** — LingoFuse 的接口生成层。一份 Pascal/C 声明，生成 20 种语言的 Service/Call、测试、构建脚本与知识库。零 IDL，零漂移。 `#pascal`
- **[delphi-mcp-forms](https://github.com/drcrck/delphi-mcp-forms)** — Delphi VCL ve FireMonkey işlevlerini veya formlarını MCP aracı olarak sunar. Form tabanlı araçlar alanları doldurur ve işlemi tamamlamadan önce kullanıcı onayını bekler. `#delphi` `#mcp` `#vcl` `#fmx`
- **[ppm-mcp-tools](https://github.com/gustavoeenriquez/ppm-mcp-tools)** — Implements Model Context Protocol (MCP) servers in Object Pascal specifically designed for integration with Anthropic's Claude Code. Enables Delphi/Pascal developers to build and deploy native MCP tooling, bridging AI agents with local Pascal development workflows. `#mcp` `#claude-code` `#pascal` `#delphi`
- **[Delphi-MCP-Server](https://github.com/GDKsoftware/Delphi-MCP-Server)** — Yerel `localhost:3000/mcp` üzerinde dinleyen saf Delphi MCP sunucusu. Claude Desktop, Cursor ve Claude Code ile entegre olarak Delphi proje bağlamı sağlar. `#mcp` `#claude-code` `#claude-desktop`
- **[LingoFuse-pasAgent-v3](https://github.com/PassByYou888/LingoFuse-pasAgent-v3)** — Pascal ortamına çok modlu (multimodal: metin + görüntü) ajan yetenekleri ve diller arası MCP-API üretimi kazandıran endüstriyel düzeyde v3 mimarisi. LLM'lerin Pascal fonksiyonlarını çağırmasını ve istemci tarafında değişiklik yapmadan görsel girdileri işlemesini sağlar. `#mcp` `#multimodal` `#agents` `#delphi`
- **[VIE](https://github.com/gladir/VIE)** — Commande écrit en Pascal d'aide à l'Intelligence artificielle `#pascal`
- **[mcp-firebird](https://github.com/danieleteti/mcp-firebird)** — fbclient üzerinden Firebird veritabanlarıyla iletişim kuran yerel Delphi Model Context Protocol sunucusu. Salt okunur varsayılanlarla LLM'lerin şemaları incelemesini, sorguları optimize etmesini ve yürütme planlarını güvenle analiz etmesini sağlar. `#mcp` `#firebird` `#database-ai` `#agent-tooling`
- **[delphi-compiler](https://github.com/JavierusTk/delphi-compiler)** — Delphi derleyicisinin çalıştırılmasını Claude Code gibi otonom yapay zeka kodlama ajanları için optimize edilmiş yapılandırılmış araç arayüzlerine sarar. LLM'lerin Object Pascal derleme hatalarını yinelemeli olarak düzeltmesini sağlamak için hata geri bildirim döngülerini otomatikleştirir. `#agent-tooling` `#claude-code` `#compiler` `#cli`
- **[daofy](https://github.com/chinawsb/daofy)** — Yapay zekâ asistanlarının Delphi projelerini derlemesini ve alana özgü bilgi tabanlarını sorgulamasını sağlayan Model Context Protocol sunucusu. Object Pascal iş akışlarında otomatik derleme doğrulama ve bağlamsal kod desteği sunar. `#mcp` `#delphi` `#tooling` `#rag`
- **[MCP2Delphi](https://github.com/ThomasBornhaupt/MCP2Delphi)** — MCP2Delphi, mevcut Delphi uygulamalarındaki formları, kontrolleri, tanılamaları ve araçları, Indy tabanlı yerel bir HTTP uç noktası üzerinden Model Context Protocol aracılığıyla yapay zeka ajanlarına açan bir Delphi/VCL köprüsüdür. Hazır TMcpFormBridge bileşeni, RTTI tabanlı araç keşfi, token korumalı JSON-RPC ve deneysel bir ToolsAPI IDE otomasyon paketi içerir. `#mcp` `#vcl` `#delphi-12` `#indy`
- **[EncodingMCP](https://github.com/thvedel/EncodingMCP)** — Yapay zeka kodlama asistanlarına kodlama-duyarlı dosya okuma/yazma erişimi sağlayan, Delphi ile geliştirilmiş bir MCP sunucusu; LLM araçlarının aksi halde bozacağı Windows-1252, ISO-8859-x, UTF-16 ve BOM/satır sonu ayracı ayrıntılarını korur. Saf RTL Pascal ile yazılmış ve DUnitX test paketi içeren bu proje, Delphi projeleri dahil eski kod tabanları için Delphi-native MCP araçlarına pratik bir örnektir. `#mcp` `#delphi-12` `#windows` `#encoding`
- **[Gemini-LLM-Client-for-Delphi](https://github.com/GabrielOnDelphi/Gemini-LLM-Client-for-Delphi)** — Provides a native Delphi client for interacting with the Google Gemini LLM API. Enables Delphi applications to integrate generative AI capabilities via REST calls. `#gemini` `#rest` `#llm` `#delphi`
- **[astronom](https://github.com/frncsgd/astronom)** — Free Pascal Lazarus project for astronomical calculations `#pascal`
- **[Delphi11LlamaCppBindings](https://github.com/Cypheros-de/Delphi11LlamaCppBindings)** — llama.cpp için tam NVIDIA GPU/CUDA hızlandırması, Flash Attention, kuantize KV önbelleği ve mtmd API üzerinden çok modlu (görsel+metin) çıkarım desteği sunan modern Delphi 11+ bağlayıcısı. `#llama-cpp` `#cuda` `#gpu-acceleration` `#vision-ai`
- **[DPT — Delphi Processing Tools](https://github.com/WladiD/WDDelphiTools/tree/master/Projects/DPT)** — Özel bir MCP debugger sunucusuna sahip Delphi CLI aracı. Claude Code ve benzeri ajanların IDE açmadan hata ayıklama başlatmasına, kesme noktası koymasına, çağrı yığınını (call stack) ve bellek kayıtlarını okumasına olanak tanır. `#mcp` `#cli` `#debugger`
- **[mcp-server-delphi](https://github.com/danieleteti/mcp-server-delphi)** — DMVCFramework üzerinde geliştirilmiş Model Context Protocol Delphi uygulaması. Araçları, kaynakları ve istemleri stdio veya HTTP akış aktarımları üzerinden sunmak için RTTI ve öznitelikleri (attributes) kullanır. `#mcp` `#dmvcframework` `#tools` `#delphi-12`
- **[velox-ui](https://github.com/amafjarkasi/velox-ui)** — VeloxUI — High-velocity, zero-dependency Object Pascal (Delphi VCL & Lazarus/Free Pascal LCL) desktop MVVM & Windows 11 Fluent UI micro-framework: DWM Mica, undocumented uxtheme dark scrollbars, GDI+ vector cards, High-DPI control fixers, flicker-free generic OwnerData virtual grids, and NT Kernel helpers. `#pascal`
- **[systemone-delphi](https://github.com/danieleteti/systemone-delphi)** — Delphi client for System One models (Jev, tev1 and nimble on Ollama): ask typed questions about a text (choice, score, noul) and get the answer, probabilities and confidence in milliseconds. Route, triage and classify with no text to parse. One unit, RTL only, tested on Delphi 12 and 13. Apache-2.0. `#pascal`
- **[LingoFuse-pasAgent](https://github.com/PassByYou888/LingoFuse-pasAgent)** — An industrial-grade Pascal agent framework enabling AI models to directly invoke and execute Pascal code. Provides pre-compiled binaries for immediate testing without requiring a development environment. `#agent` `#object-pascal` `#llm` `#mcp`
- **[VSoft.AnsiConsole](https://github.com/Memooaren7891/VSoft.AnsiConsole)** — Build rich, interactive console applications in Delphi using composable widgets, ANSI colors, and advanced formatting tools. `#pascal`
- **[onnx-pascal](https://github.com/e-delphi/onnx-pascal)** — A Pascal wrapper around the ONNX Runtime that lets Delphi/FreePascal applications load and execute ONNX machine learning models locally, enabling native inference (vision, NLP, embeddings) without external services. Useful as a foundation for embedding pre-trained models directly into VCL/FMX apps. `#onnx` `#delphi` `#freepascal` `#ml-inference`
- **[graphbuilder-npp](https://github.com/pisarev/graphbuilder-npp)** — Notepad++ plugin that plots the formula under your cursor `#pascal`
- **[RADAgent](https://github.com/kimmingul/RADAgent)** — RAD Agent, RAD Studio içine gömülü agentic AI kodlama asistanıdır; Delphi ve C++Builder için IDE (editör, form tasarımcısı, derleyici, hata ayıklayıcı) ile oh-my-pi agent runtime'ını RPC üzerinden köprüler. Sohbet arayüzü, IDE-farkındalı araçlar, RAD Studio'ya özgü agent becerileri, checkpoint'ler ve RAD Studio 10.4–13 için çoklu sürüm BPL derlemeleri sağlar. `#vcl` `#delphi-12` `#rad-studio` `#ai-agent`
- **[ShellDelphi](https://github.com/AnaLauraCorrea/ShellDelphi)** — Claude Code gibi etkileşimli yapay zekâ geliştirici araçlarını çalıştırmak için RAD Studio IDE içerisine ConPTY tabanlı bir PowerShell terminali entegre eder. Yerel Delphi projelerinde ajan tabanlı CLI iş akışlarını ve terminal tabanlı kodlama asistanlarını kullanmayı sağlar. `#claude-code` `#agent-tooling` `#ide-plugin` `#conpty`
- **[pascal-mcp](https://github.com/tina4stack/pascal-mcp)** — Claude ve yapay zekâ ajanlarının Free Pascal ile Delphi RAD Studio ortamlarıyla etkileşim kurmasını sağlayan Model Context Protocol sunucusu. Kod tabanında gezinme, proje derleme ve Pascal kodlarını işleme araçları sunar. `#mcp` `#claude-code` `#free-pascal` `#rad-studio`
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
- **[Delphi-LSP-MCP-Server](https://github.com/SkybuckFlying/Delphi-LSP-MCP-Server)** — MCP taleplerini doğrudan Embarcadero nun resmi `DelphiLSP.exe` servisine yönlendirerek sembol arama, tanım ve referansları yapay zekâya bağlar. `#mcp` `#delphilsp`
- **[MzAgent](https://github.com/liumazi/MzAgent)** — A lightweight Delphi/Object Pascal implementation of the ReAct (Reasoning and Acting) pattern for building AI agents. Provides foundational architecture for creating LLM-powered agents that can reason and execute tools natively in Pascal. `#delphi` `#object-pascal` `#react` `#llm`
- **[DelphiMCP](https://github.com/paud/DelphiMCP)** — A Model Context Protocol SDK for Delphi, enabling Object Pascal developers to build MCP servers or clients that expose Delphi applications and tools to LLM agents like Claude. Low visibility (3 stars) but directly fills the Delphi MCP tooling gap. `#mcp` `#delphi` `#pascal` `#llm`
- **[fp-h2pas](https://github.com/gcarreno/fp-h2pas)** — A tool that translates C header files into Object Pascal `#pascal`
- **[altium-mcp](https://github.com/flaco-source/altium-mcp)** — A Delphi-based MCP server that bridges AI code editors like Cursor to Altium Designer, enabling LLM-driven PCB design automation via DelphiScript. `#mcp` `#delphiscript` `#altium` `#cursor`
- **[DelphiAST](https://github.com/oskliar83/DelphiAST)** — Delphi language AST parser `#pascal`
- **[onnx2Delphi](https://github.com/wakswaks/onnx2Delphi)** — Delphi 调用 ONNXRuntime 加载 YOLOv5 ONNX 模型 `#pascal`
- **[delphi-ollama](https://github.com/dec/delphi-ollama)** — DecSoft's Delphi library provides a native Object Pascal client for the Ollama REST API, enabling Delphi/FMX applications to run local LLM inference (chat, completions, model management) without external dependencies. Its recent maintenance and clean API wrapper make it a practical bridge for integrating locally hosted models into Delphi AI workflows. `#delphi` `#ollama` `#llm` `#local-inference`
- **[awesome-pascal](https://github.com/Fr0sT-Brutal/awesome-pascal)** — A comprehensive curated list of Delphi and Free Pascal libraries, including AI, LLM, and NLP related clients, bindings, and tools. It acts as a primary discovery hub for finding Object Pascal resources applicable to AI development workflows. `#delphi` `#freepascal` `#llm` `#nlp`
- **[DWScript-MCP](https://github.com/EricGrange/DWScript-MCP)** — DelphiWebScript (DWScript) için yapay zekâ ajanlarının betikleri çalıştırmasını, AST sembollerini incelemesini ve dinamik Pascal kodu yürütmesini sağlayan MCP sunucusu. `#mcp` `#dwscript` `#pascal-script` `#delphi`
- **[Edge-OpenAI-Realtime](https://github.com/MaxiDonkey/Edge-OpenAI-Realtime)** — Provides a Delphi VCL component utilizing WebView2 to interface with the OpenAI Realtime API, enabling both WebRTC-based voice and text interactions. It features a decoupled, UI-free core for reusable integration of real-time multimodal AI capabilities into Delphi applications. `#vcl` `#delphi` `#openai` `#realtime-api`
- **[xcursor](https://github.com/igorskyflyer/xcursor)** — 🐭 A Delphi application that allows you to manage your PC's cursor files and apply multiple system cursors at once. 🥏 `#pascal`
- **[mcp-delphi](https://github.com/flydev-fr/mcp-delphi)** — LLM ajanlarının Delphi ve Free Pascal/Lazarus projelerini doğrudan derlemesini, temizlemesini ve yönetmesini sağlayan Model Context Protocol sunucusu. Harici yapay zekâ araçları ile komut satırı Pascal araç zincirleri arasında köprü kurar. `#mcp` `#delphi` `#lazarus` `#fpc`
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

## Ajan Becerileri, İstemler ve DevEx (Geliştirici Deneyimi)

*Yapay zekâ kodlama asistanlarının (Claude Code, Cursor, Codex) deyimsel Delphi uygulamaları geliştirmesini sağlayan özel talimatlar, istem şablonları, token optimizasyon araçları ve beceri tanımları.*

🔍 **Canlı GitHub Aramaları:** [`claude code delphi`](https://github.com/search?q=claude+code+delphi&type=repositories&s=updated&o=desc) · [`delphi prompt engineering`](https://github.com/search?q=delphi+prompt+engineering&type=repositories&s=updated&o=desc) · [`delphi test automation`](https://github.com/search?q=delphi+test+automation&type=repositories&s=updated&o=desc)

- **[trysil-ai-skills](https://github.com/davidlastrucci/trysil-ai-skills)** — A collection of LLM skills (e.g., for Claude Code or similar agents) tailored to the Trysil Delphi ORM, covering ORM usage, JSON, and HTTP patterns. It enhances AI-assisted Delphi development by giving LLMs domain-specific knowledge of a real Object Pascal ORM library. `#delphi` `#llm-skills` `#claude-code` `#orm`
- **[delphi-ai-skills](https://github.com/danieleteti/delphi-ai-skills)** — Claude, Gemini ve Cursor gibi LLM'lerin deyimsel Delphi, DMVCFramework ve JSON-RPC kodları üretmesini sağlayan alana özgü yönergeler ve yetenekler derlemesi. Yapay zekâ kodlama asistanları genelinde Delphi kodlama kurallarını ve anti-örüntü tespitini standartlaştırır. `#claude-code` `#cursor` `#dmvcframework` `#prompt-engineering`
- **[ClaudeCode TokenVampire](https://github.com/GabrielOnDelphi/ClaudeCode_TokenVampire)** — Claude Code oturumları için gerçek zamanlı token kullanım monitörü. Çevrimdışı log analiziyle kotaları, önbellek isabet oranlarını ve maliyet tahminlerini gösterir. `#claude-code` `#devex` `#token-optimization`
- **[Claude-Tools-for-Delphi](https://github.com/GabrielOnDelphi/Claude-Tools-for-Delphi)** — Delphi ortamlarında Claude Code için yapılandırılmış yetenekler, istemler ve ajan iş akışları sağlar. Anthropic CLI araçları üzerinden doğrudan otomatik Delphi kod analizi ve proje yönetimi sunar. `#claude-code` `#agent-tooling` `#prompt-optimization` `#delphi`
- **[pascal-skills-faa](https://github.com/fabianoallex/pascal-skills-faa)** — Provides reusable Claude Code skills tailored to Object Pascal, targeting dual-compiler Delphi/Lazarus workflows. Useful for AI-assisted coding agents working on Pascal codebases. `#claude-code` `#delphi` `#lazarus` `#freepascal`
- **[delphi-legacy-skills](https://github.com/kiviancristaldo/delphi-legacy-skills)** — A collection of agent skills (PowerShell-packaged, e.g. for Claude Code) aimed at working with legacy Delphi codebases, providing AI-assisted analysis and modernization workflows for Object Pascal. Its very low star count and lack of description limit confidence, but the name and recent activity suggest genuine Delphi-focused AI tooling. `#claude-code` `#agent-skills` `#delphi` `#legacy-code`
- **[delphi-ai-dev](https://github.com/ondrnovy/delphi-ai-dev)** — Delphi XE7 VCL uygulamaları için ajan becerileri, otomatik derleme/test geri bildirim döngüleri ve UI Otomasyon testleri sunan yapay zekâ destekli geliştirme iş akışı. `#agent-skills` `#testing` `#ui-automation` `#delphi-xe7`
- **[Toon4D](https://github.com/GDKsoftware/Toon4D)** — LLM prompt'larındaki token kullanımını %30-60 azaltmak için JSON verilerini TOON formatına dönüştüren Delphi kütüphanesi. Veri yoğun yapay zeka iş akışlarında bağlam penceresi tüketimini ve API maliyetlerini optimize eder. `#delphi` `#llm` `#prompt-optimization` `#json`
- **[delphi-accessibility-framework](https://github.com/MaxLogic/delphi-accessibility-framework)** — Provides AI-agent application control and screen-reader accessibility hooks for Delphi 12 VCL applications, enabling LLM agents to interact with and navigate desktop UIs. `#vcl` `#delphi-12` `#agent-ui-control` `#accessibility`
- **[agent-skills](https://github.com/esegece-com/agent-skills)** — Provides AI agent skills that teach coding assistants (Claude Code, GitHub Copilot, Cursor, Codex CLI, JetBrains Junie) how to correctly use the eSeGeCe Delphi/C++Builder component libraries, improving AI-assisted Delphi development with these components. `#agent-skills` `#claude-code` `#copilot` `#cursor`
- **[delphi-dev](https://github.com/adrianosantostreina/delphi-dev)** — LLM ajan etkileşimleri sırasında Delphi Style Guide, Clean Code ve SOLID ilkelerini uygulayan Claude Code eklentisi. Delphi geliştirme iş akışlarında doğrudan yapılandırılmış mimari rehberlik sağlar. `#claude-code` `#agent-tooling` `#prompt-optimization` `#clean-code`
- **[DAPUG-2026](https://github.com/omonien/DAPUG-2026)** — Materials from a comprehensive DAPUG workshop focused on AI-assisted Delphi development and integrating AI features directly into Delphi applications. Provides valuable practical patterns and examples for Delphi developers looking to leverage LLMs in their workflows. `#delphi` `#ai-integration` `#workshop` `#llm`
- **[PiAgent](https://github.com/kimmingul/PiAgent)** — AI coding assistant plugin for RAD Studio (Delphi/C++Builder) powered by the oh-my-pi agent, providing IDE tools, inline and next-edit suggestions, and approval-gated VCL/FMX form edits with English/Korean support. Directly enhances AI-assisted Delphi development workflows. `#delphi` `#rad-studio` `#vcl` `#fmx`
- **[HTML-To-Delphi-FMX](https://github.com/dondonondon/HTML-To-Delphi-FMX)** — Yapay zekâ kodlama asistanlarının HTML/CSS tasarım belirtimlerini doğrudan yerel Delphi FMX koduna dönüştürmesini sağlayan ajan yetenekleri ve komut istemleri sunar. Object Pascal ile platformlar arası arayüz geliştirmeyi hızlandırmak için UI yerleşim üretimini otomatikleştirir. `#agent-skills` `#fmx` `#delphi` `#ui-conversion`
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

## Semantik Kod Analizi ve Dil Sunucuları (LSP)

*Geniş Pascal projelerinin semantik yapısını, tip tanımlarını ve çağrı hiyerarşilerini yapay zekâ kodlama asistanlarına aktaran Language Server Protocol (LSP) motorları ve sembol dizinleyicileri.*

🔍 **Canlı GitHub Aramaları:** [`delphi lsp`](https://github.com/search?q=delphi+lsp&type=repositories&s=updated&o=desc) · [`pascal lsp`](https://github.com/search?q=pascal+lsp&type=repositories&s=updated&o=desc) · [`language server protocol pascal`](https://github.com/search?q=language+server+protocol+pascal&type=repositories&s=updated&o=desc)

- **[cli](https://github.com/nikrun/cli)** — Nikrun CLI, Free Pascal için sıfır yapılandırmalı bir araç zinciridir; SDK yönetimi, nik.yaml tabanlı derleme sistemi, paket yöneticisi ve yerleşik bir Dil Sunucusu (nik lsp) tek bir yerel ikilide bir araya getirir. Deterministik --json çıktısı, CI algılama ve LSP protokol kütüphanesi sayesinde, Object Pascal iş akışlarında yapay zekâ ajanları ve modern editör entegrasyonları için idealdir. `#lsp` `#free-pascal` `#toolchain` `#ai-agents`
- **[PaskalCPP](https://github.com/tinyBigGAMES/PaskalCPP)** — PaskalCPP, kod tanılama ve editör entegrasyonu için Delphi ile yerel olarak geliştirilmiş bir derleyici ve Language Server Protocol (LSP) uygulaması içerir. Object Pascal'da özel LSP sunucuları ve AST ayrıştırma geliştirmek için bir mimari referansı sağlar. `#lsp` `#delphi` `#static-analysis` `#compiler`
- **[fpls](https://github.com/iam-afk/fpls)** — fpls, Turbo Pascal 7 ve Free Pascal 3.2.2 için tam özellikli bir Language Server Protocol (LSP) uygulamasıdır; biçimlendirme, tanılama, gezinme, hover, tamamlama, inlay hints ve kod eylemleri sağlar. TPU/TURBO.TPL ikililerini doğrudan okur ve bir Neovim eklentisiyle birlikte gelir; bu da onu Pascal geliştirme ve yapay zeka destekli kodlama iş akışları için değerli bir araç haline getirir. `#lsp` `#freepascal` `#turbo-pascal` `#neovim`
- **[DelfNav](https://github.com/pmcgee69/DelfNav)** — LSP destekli editörlerde Delphi kaynakları için uygulamaya, tanıma ve tür tanımına gitme ile referans bulma sağlar. Arayüzlerden bunları uygulayan sınıflara geçebilir. `#delphi` `#lsp` `#code-navigation`
- **[pascal-language-server](https://github.com/genericptr/pascal-language-server)** — Pascal ve FreePascal için üretim kalitesinde LSP uygulaması. Editör bağımsız kod tamamlama, tanıma gitme (definition) ve sembol gezinimi sağlar. `#lsp` `#code-intelligence` `#freepascal` `#lazarus`
- **[Delphi4VSCode](https://github.com/herlondf/Delphi4VSCode)** — A VS Code extension that brings a full Delphi development workflow outside the RAD Studio IDE, integrating DelphiLSP autocompletion, a visual .dfm designer, MSBuild compilation, debugging, and DUnitX testing. Its LSP-based Delphi tooling is useful for modern editor-driven and AI-assisted Delphi development setups. `#lsp` `#vs-code` `#delphi` `#msbuild`
- **[delphi-lsp](https://github.com/IvoRNF/delphi-lsp)** — A Language Server Protocol implementation for Delphi written in Go, providing code intelligence capabilities that can power IDE features and AI-assisted development workflows. `#lsp` `#delphi` `#go` `#code-intelligence`
- **[Pascal-Language-Server](https://github.com/elenderg/Pascal-Language-Server)** — An LSP server implementation providing Pascal-specific code intelligence (diagnostics, completion, hover, Go to Definition, Find References, Rename) for Delphi/FreePascal source in modern editors. Written in TypeScript, it enables editor-agnostic tooling and could serve as a foundation for AI-assisted coding workflows around Object Pascal. `#lsp` `#delphi` `#freepascal` `#typescript`
- **[delphi-lookup](https://github.com/JavierusTk/delphi-lookup)** — Karmaşık unit hiyerarşilerindeki kod bağlamını ve sembol referanslarını doğrudan yapay zekâ ajanlarına beslemek için tasarlanmış yüksek hızlı sembol dizinleyici ve Delphi LSP sağlayıcısı. `#lsp` `#code-intelligence` `#symbol-search` `#delphi`
- **[pascal-lsp](https://github.com/andrei-markeev/pascal-lsp)** — Pascal için sıfırdan yüksek performanslı bir Language Server Protocol arka ucu uygular. Yapay zekâ kodlama asistanları ve modern IDE entegrasyonları için gerekli anlamsal analizi ve kod zekâsını sağlar. `#lsp` `#object-pascal` `#freepascal` `#static-analysis`
- **[LSP-Pascal-Library](https://github.com/rickard67/LSP-Pascal-Library)** — LSP protokolünü uygulayan Object Pascal istemci kütüphanesi. Dil sunucularını sorgulayan CLI araçları ve CI doğrulama botları geliştirmeyi mümkün kılar. `#lsp` `#delphi` `#library`

---

## Sözdizimi (AST), DFM ve Statik Kod Analizi

*Object Pascal kaynak kodlarını ve ikili DFM form dosyalarını LLM ler ve otomatik refactoring araçları için yapılandırılmış token lara dönüştüren AST ayrıştırıcılar ve statik analiz motorları.*

🔍 **Canlı GitHub Aramaları:** [`delphi ast`](https://github.com/search?q=delphi+ast&type=repositories&s=updated&o=desc) · [`pascal ast`](https://github.com/search?q=pascal+ast&type=repositories&s=updated&o=desc) · [`delphi static analysis`](https://github.com/search?q=delphi+static+analysis&type=repositories&s=updated&o=desc)

- **[object-pascal-tree](https://github.com/SkliarOleksandr/object-pascal-tree)** — An Object Pascal AST parser that enables static code analysis and structural code comprehension. It provides foundational tooling for building AI-powered code intelligence features, such as context extraction for LLM-based Delphi code generation and refactoring. `#object-pascal` `#ast` `#code-analysis` `#static-analysis`
- **[Markdown4D](https://github.com/GDKsoftware/Markdown4D)** — Açık AST ve akışlı ayrıştırma mimarisine sahip yüksek hızlı CommonMark/GFM ayrıştırıcı. VCL ve FMX arayüzlerinde LLM akış yanıtlarını görselleştirmek için elzemdir. `#ast` `#markdown` `#vcl` `#fmx`
- **[ASTBuilder](https://github.com/exsystem/ASTBuilder)** — A pure Pascal AST generator that lets developers define custom language grammars to produce abstract syntax trees, useful for building code analysis, transpilation, or LSP-adjacent tooling in Delphi/FreePascal. Its pure-Pascal implementation makes it directly integrable into Delphi or Lazarus projects. `#delphi` `#freepascal` `#lazarus` `#ast`
- **[object-pascal-spec](https://github.com/oskliar83/object-pascal-spec)** — A formal Object Pascal language specification distilled from official docs and real Delphi projects, specifically structured for building AST parsers and code-analysis tooling. Useful groundwork for Delphi-focused LSPs, static analyzers, or AI code-intelligence pipelines, though its tiny community (4 stars) limits proven adoption. `#spec` `#ast` `#parsing` `#delphi`
- **[StaticCodeAnalyser](https://github.com/nrodear/StaticCodeAnalyser)** — 200 den fazla AST ve DFM kuralına sahip Delphi ve Free Pascal statik analiz motoru. Otomatik yapay zekâ incelemesi ve CI/CD kalite kapıları için SARIF raporları üretir. `#ast` `#sarif` `#delphi-12` `#lazarus`
- **[undelphi](https://github.com/ATRAPSLLC/undelphi)** — A Rust-based static analysis library for Delphi, C++Builder, and Free Pascal binaries that extracts metadata such as RTTI, VMTs, and DFM forms. It provides foundational code intelligence capabilities that could power LSP servers, reverse engineering tools, or AI-driven code analysis workflows for legacy Delphi applications. `#freepascal` `#static-analysis` `#rtti` `#dfm`
- **[PyDelphiAST](https://github.com/vnmartinez/PyDelphiAST)** — PyDelphiAST is a Python-based parser that transforms Delphi .pas source files into organized syntactic (AST) structures, providing a foundation for Delphi code analysis, refactoring tooling, or supplying structured code context to LLM/AI workflows. `#ast` `#static-analysis` `#delphi` `#python`
- **[Tiger](https://github.com/tinyBigGAMES/Tiger)** — Tiger provides a Delphi-native compiler infrastructure that programmatically generates x86-64 binaries via a fluent API, offering foundational code generation and manipulation capabilities. It is highly relevant for building advanced Delphi-based AI coding tools, code analysis agents, or LLM-driven compilation pipelines. `#delphi` `#compiler` `#code-generation` `#windows`
- **[delphi-forms-parser](https://github.com/continuous-delphi/delphi-forms-parser)** — A standalone parser for VCL/FMX form files that produces a typed AST with full round-trip fidelity, directly enabling AI-driven code analysis, migration workflows, and LLM-based form transformation tasks. `#ast` `#vcl` `#fmx` `#code-analysis`
- **[Drtti](https://github.com/software-engineering-and-security/Drtti)** — Drtti is a Ghidra plugin that automates identification and extraction of Delphi RTTI structures from compiled binaries, making it a legitimate static-analysis utility for reverse engineering and auditing Delphi applications. Extracted type metadata can feed AI-assisted binary analysis or code-understanding workflows. `#static-analysis` `#ghidra` `#rtti` `#reverse-engineering`
- **[C2Pas-Jinja](https://github.com/tregubovav-dev/C2Pas-Jinja)** — Translates C header files into Pascal declarations using the CLang AST library and Jinja2 templates, providing useful tooling for bringing C/C++ libraries into Delphi or FreePascal via generated bindings. `#ast` `#clang` `#code-generation` `#delphi`
- **[DelphiAST](https://github.com/SkliarOleksandr/DelphiAST)** — A pure Delphi library for parsing Delphi/Object Pascal source code into an Abstract Syntax Tree (AST). It is a foundational tool for building code intelligence tools, refactoring utilities, static analysis, or LLM-based code comprehension workflows in Delphi. `#delphi` `#object-pascal` `#ast` `#static-analysis`
- **[ast-grep-pascal](https://github.com/fschetterer/ast-grep-pascal)** — Provides a Pascal language extension for ast-grep, enabling structural code search and pattern matching over Delphi/FreePascal ASTs. Useful as a retrieval or static-analysis layer feeding code context into LLM agents, MCP tooling, or automated refactoring pipelines. `#ast` `#static-analysis` `#delphi` `#freepascal`
- **[DelphiAST](https://github.com/RomanYankovsky/DelphiAST)** — Delphi kaynak kodu için tam donanımlı Soyut Sözdizimi Ağacı (AST) üreticisi. Özel kod refactoring, semantik analiz ve LLM bağlam çıkarımı için temel yapı taşıdır. `#ast` `#parsing` `#static-analysis` `#delphi`
- **[Neslib.Clang](https://github.com/neslib/Neslib.Clang)** — libclang için Delphi kütüphanesi. C/C++ başlıklarının AST analizini yaparak otomatik Delphi sarmalayıcı (wrapper) ve bağlayıcı kod üretimini sağlar. `#ast` `#libclang` `#delphi-12`
- **[postdfm](https://github.com/spiltcoffee/postdfm)** — Provides a TypeScript API for parsing, transforming, and generating Delphi Form (DFM) files, enabling programmatic manipulation of VCL/FMX UI structures. This can serve as an integration bridge for AI-driven code generation or refactoring pipelines that need to understand and modify Delphi form definitions. `#vcl` `#fmx` `#dfm` `#ast`

---

## Eski Projeler ve Karakter Kodlama (Encoding) Araçları

*Yapay zekâ ajanları eski (legacy) Delphi projelerini düzenlerken karakter seti bozulmalarını, satır sonu (CRLF) uyumsuzluklarını ve çalışma alanı sürtünmelerini önleyen araçlar.*

🔍 **Canlı GitHub Aramaları:** [`delphi legacy utf8`](https://github.com/search?q=delphi+legacy+utf8&type=repositories&s=updated&o=desc) · [`delphi encoding bom`](https://github.com/search?q=delphi+encoding+bom&type=repositories&s=updated&o=desc)

- **[mcp-file-tools](https://github.com/dimitar-grigorov/mcp-file-tools)** — Delphi 7 den Delphi 2007 ye kadar olan eski projeler düzenlenirken ANSI, Windows-1252 ve UTF-8 BOM kodlamalarını güvenle yönetip CRLF satır sonlarını koruyarak karakter seti bozulmalarını şeffaf biçimde engeller. `#legacy-migration` `#delphi-7` `#delphi-2007` `#utf-8-bom`
- **[chsdet](https://github.com/alexeydott/chsdet)** — Mozilla'nın evrensel karakter seti algılayıcısının modern Delphi 12 (Win32/Win64) uyarlaması. Harici DLL gerektirmeden ham baytlardan ve dosyalardan kodlamaları, Windows kod sayfalarını ve BOM bilgisini tespit eder. `#charset-detector` `#bom` `#mozilla` `#delphi-12`
- **[EncodingFixTool](https://github.com/MaxLogic/EncodingFixTool)** — Delphi projeleri için geliştirilmiş hızlı ve paralel komut satırı aracı. Karışık ANSI/UTF-8 kodlamalarını düzeltir, UTF-8 BOM kuralını uygular ve CRLF satır sonlarını standartlaştırır. Claude Code ve Codex için hazır ajan yetenekleri (agent-skill) içerir. `#utf-8-bom` `#encoding` `#crlf` `#cli`
- **[charset-enigma](https://github.com/rareMaxim/charset-enigma)** — 50'den fazla karakter kodlamasını (UTF-8, UTF-16, Kiril, Asya ve Avrupa kod sayfaları) ve BOM imzasını destekleyen, çoklu platform uyumlu Delphi (XE3 - 10.3+) karakter seti algılayıcısı. `#charset` `#bom` `#cross-platform` `#delphi`
- **[claude-delphi](https://github.com/gsut/claude-delphi)** — Büyük ve eski Delphi kod tabanlarında (700+ unit, cp1254 kodlaması, CRLF satır sonları, DFM bağlantıları ve derleyici uyarı takibi) Claude Code'u güvenle kullanmak için kancalar (hooks), yardımcı araçlar ve çalışma düzeni. `#claude-code` `#legacy-migration` `#cp1254` `#dfm`

---

## IDE Eklentileri ve Kodlama Asistanları

*RAD Studio içine ToolsAPI aracılığıyla doğrudan entegre edilen yapay zekâ sohbeti, kod tamamlama ve satır içi refactoring eklentileri.*

🔍 **Canlı GitHub Aramaları:** [`delphi copilot`](https://github.com/search?q=delphi+copilot&type=repositories&s=updated&o=desc) · [`delphi ide plugin ai`](https://github.com/search?q=delphi+ide+plugin+ai&type=repositories&s=updated&o=desc) · [`rad studio ai`](https://github.com/search?q=rad+studio+ai&type=repositories&s=updated&o=desc)

- **[pasllm](https://github.com/BeRo1985/pasllm)** — A native Object Pascal LLM inference engine enabling on-device AI execution without external dependencies or API calls. It provides a purely pascal-based solution for running large language models directly within Delphi or Free Pascal applications. `#delphi` `#freepascal` `#object-pascal` `#llm-inference`
- **[ashley](https://github.com/roabraham/ashley)** — An all-in-one local AI assistant bundling llama.cpp, a PHP web interface, and a Free Pascal service manager, showcasing how FPC can orchestrate on-device LLMs in a no-cloud application. `#free-pascal` `#llama-cpp` `#local-llm` `#cef`
- **[Yutani.CHAOS](https://github.com/LaMitaOne/Yutani.CHAOS)** — Delphi (FireMonkey + Skia4Delphi) ile geliştirilmiş, GPU hızlandırmalı holografik AI masaüstü asistanı. Çevrimdışı STT/TTS (Vosk, Piper, SAPI) ve çok sağlayıcılı LLM REST köprüleri (Ollama, LM Studio, Gemini, OpenRouter) ile otonom davranış ve görüntü işleme yetenekleri sunar. Compute shader'lar, REST API istemcileri ve sistem entegrasyonu dahil olmak üzere pratik Delphi-native AI uygulama mimarisini örnekler. `#fmx` `#delphi` `#llm` `#ollama`
- **[ChatGPT](https://github.com/HemulGM/ChatGPT)** — OpenAI API ile doğrudan iletişim kuran çapraz platform FireMonkey masaüstü ve mobil istemcisi. Delphi ortamında akışkan sohbet tamamlama (streaming chat completions), token yönetimi ve çoklu işletim sistemi dağıtımı için üretime hazır desenler sunar. `#fmx` `#delphi-12` `#openai-api` `#cross-platform`
- **[AstrobloQ](https://github.com/glscene/AstrobloQ)** — AstrobloQ is a Delphi-based application that simulates the Fermi Paradox using AI technologies. It serves as a practical example of building AI-driven simulations using Object Pascal. `#delphi` `#ai-simulation` `#fmx`
- **[FusionAI](https://github.com/AliDehbansiahkarbon/FusionAI)** — OpenAI, Anthropic Claude, Google Gemini ve yerel Ollama modellerini destekleyen kapsamlı RAD Studio eklentisi. Delphi XE5 ile 12 arasında editör içi sohbet ve kod üretimi sunar. `#rad-studio` `#toolsapi` `#multi-provider` `#delphi-12`
- **[delphi-react-bridge](https://github.com/josepcastellsportfolio/delphi-react-bridge)** — SQL Server üzerinde çalışan, salt-okunur depo metotlarına karşı araç çağrısı yapan yerel-LLM asistanlı, Object Pascal (Delphi/FPC, Horse) REST API'sinin eksiksiz bir demosu. Pratik Delphi/AI entegrasyon kalıplarını gösterir: OpenAI uyumlu uç noktalar, doğrulanmış araç argümanları ve çift Delphi/FPC derleyici desteği. `#delphi-12` `#lazarus` `#freepascal` `#horse`
- **[rag-em-delphi-exemplos](https://github.com/regyssilveira/rag-em-delphi-exemplos)** — Delphi 13 için Object Pascal ile yerel olarak geliştirilmiş eksiksiz bir RAG (retrieval-augmented generation) asistanı; belge alımı (TXT, Markdown, DOCX, PDFium ile PDF), leksikal ve vektör arama, yerel kalıcılık, LLM entegrasyonu ve bir VCL uygulaması içerir. Kendi kendine yeten test paketleri ve derleme betikleriyle birlikte, yapay zeka destekli Delphi uygulamaları geliştirmek için güçlü bir referans niteliğindedir. `#rag` `#vcl` `#delphi-13` `#llm`
- **[RadIA-Plugin](https://github.com/regyssilveira/RadIA-Plugin)** — Open Tools API ve WebView2 kullanarak Server-Sent Events (SSE) ile bağlamsal kod düzenleme ve yapay zekâ asistanlığı sunan RAD Studio eklentisi. `#ota` `#webview2` `#delphi-ide` `#sse`
- **[RAD Studio Smart CodeInsight — Claude Patch](https://blogs.embarcadero.com/rad-studio-13-smart-codeinsight-claude-patch-released/)** — Smart CodeInsight içerisine doğrudan Claude tabanlı kod tamamlama yeteneği kazandıran resmi Embarcadero yaması. `#resmi` `#rad-studio-13` `#getit`
- **[miniedit](https://github.com/andreaspeters/miniedit)** — MiniEdit, entegre Ollama AI desteğine sahip (F2 AI panelini açar) Lazarus/FreePascal tabanlı bir kod editörüdür; ayrıca Go, Pascal (pasls) ve Python için LSP kod tamamlama içerir. Object Pascal ile yerel olarak yazılmış pratik AI destekli geliştirme araçlarını gösterir. `#lazarus` `#freepascal` `#ollama` `#lsp`
- **[SmartInterview](https://github.com/PoisonIceStudios/SmartInterview)** — A local AI interview copilot built in Delphi VCL that combines Whisper speech transcription with a Qwen2.5 LLM engine, demonstrating practical integration of speech-to-text and local LLM inference in an Object Pascal desktop application. `#delphi` `#vcl` `#whisper` `#qwen2-5`
- **[Delphi AI Developer](https://github.com/Code4Delphi/Delphi-AI-Developer)** — IDE içinde çoklu sağlayıcı destekli yapay zekâ sohbeti, kod tamamlama ve refactoring imkanı veren açık kaynaklı RAD Studio eklentisi. `#ide-plugin` `#toolsapi` `#multi-provider`
- **[delphi-lsp-claude](https://github.com/jareddavison/delphi-lsp-claude)** — Tanılama, sembol arama, tanıma gitme ve referans bulma için Embarcadero DelphiLSP’ye bağlanan Claude Code eklentisi. RAD Studio 11 veya üzerini gerektirir. `#delphi` `#lsp` `#claude-code`
- **[theMIMER](https://github.com/KimMadsen/theMIMER)** — theMIMER is a full-featured agentic AI server with RAG, thinking-mode support, local LLM and OpenAI integration, built by a known Delphi community developer (Kim Madsen). It serves as a self-hosted AI backend that Delphi applications can integrate with, and the codebase itself is written in Delphi/Object Pascal. `#delphi` `#rag` `#llm-server` `#openai`

---

## Yapay Zekâ Mimarileri ve Çoklu Ajan (Agent) Yönetimi

*Otonom ajan iş akışları, RAG boru hatları ve kurumsal LLM uygulamaları geliştirmek için yerel Delphi mimarileri.*

🔍 **Canlı GitHub Aramaları:** [`delphi agent`](https://github.com/search?q=delphi+agent&type=repositories&s=updated&o=desc) · [`pascal rag`](https://github.com/search?q=pascal+rag&type=repositories&s=updated&o=desc) · [`delphi vector`](https://github.com/search?q=delphi+vector&type=repositories&s=updated&o=desc)

- **[PasClaw](https://github.com/FMXExpress/PasClaw)** — Araç çağırma (tool calling) ve görev orkestrasyonu özelliklerine sahip, Delphi ve FreePascal uyumlu hafif otonom yapay zekâ ajanı kütüphanesi. `#agents` `#tool-calling` `#fmx` `#vcl`
- **[Delphi-HelpChatAI](https://github.com/EtheaDev/Delphi-HelpChatAI)** — HelpChatAI, Delphi uygulamalarına yapay zekâ destekli bağlamsal yardım asistanı gömen bir VCL/FireMonkey bileşen kütüphanesidir; uygulama dokümantasyonu üzerinde RAG, akışlı LLM sağlayıcıları (Claude, OpenAI, Gemini, yerel modeller) ve formları inceleyip doldurabilen isteğe bağlı ajan eylemleri sunar. WebView2 render'ı, güvenli API anahtarı yönetimi ve sunucu tarafı motor dağıtımı dahil olgun bir Delphi-native AI entegrasyon kalıbını gösterir. `#vcl` `#fmx` `#llm` `#rag`
- **[SmartCore AI Components Pack](https://blogs.embarcadero.com/introducing-the-smartcore-ai-components-pack/)** — Sağlayıcı bağımsız bağlantı bileşenleri (OpenAI, Claude, Gemini, Ollama), yapılandırılmış JSON işleme ve doğrudan UI veri bağlama sunan resmi Embarcadero bileşen paketi. `#resmi` `#rad-studio-13` `#getit`
- **[PRAXO-CORE for Delphi / Free Pascal](https://github.com/axisvela/praxo-core-delphi)** — Süreç içi yürütme döngüsü, model adaptörleri, MCP istemcisi, politikalar, ara katman ve kontrol noktaları sunan gömülebilir Object Pascal ajan çatısı. `#delphi` `#freepascal` `#mcp` `#ai`
- **[MakerAI](https://github.com/gustavoeenriquez/MakerAi)** — Yapay zekâ destekli Delphi uygulamaları geliştirmek için gömülü çatı. Vektör RAG (HNSW + BM25), Graph RAG, çok düğümlü otonom ajan iş parçacığı havuzu ve MCP desteği sunar. `#rag` `#agents` `#vector-db` `#fpc`

---

## Yerel Model Çalıştırma (On-Device Inference)

*Bulut bağımlılığı, harici API anahtarı veya Python ortamı gerektirmeden doğrudan cihaz üzerinde yerel LLM, SLM ve sinir ağı çalıştıran motorlar.*

🔍 **Canlı GitHub Aramaları:** [`delphi llama`](https://github.com/search?q=delphi+llama&type=repositories&s=updated&o=desc) · [`pascal onnx`](https://github.com/search?q=pascal+onnx&type=repositories&s=updated&o=desc) · [`delphi gguf`](https://github.com/search?q=delphi+gguf&type=repositories&s=updated&o=desc)

- **[PiperTTS4Delphi](https://github.com/LaMitaOne/PiperTTS4Delphi)** — Delphi 11/12/13 (Win64) için tamamen çevrimdışı nöral metinden-sese (TTS) sağlar; Sherpa-ONNX/Piper TTS'yi bir Lazarus/FPC DLL'i üzerinden köprüleyerek, iş parçacıklı bir sarmalayıcı, akışlı PCM geri çağrıları ve SAPI yedeği sunar. C başlık dosyası dertleri olmadan ONNX tabanlı AI çıkarımını Delphi'ye entegre etmenin pratik bir örneğidir. `#delphi-12` `#lazarus` `#onnx` `#tts`
- **[CrossPascal](https://github.com/pisarev/crosspascal)** — Delphi ve Free Pascal için yerel TVM çıkarımı, model dönüştürme ve görüntü işleme, OCR ve dil modeli örnekleri sunan Windows x64 erken erişim SDK’sı. `#delphi` `#freepascal` `#tvm` `#local-ai`
- **[BoxedLLaMA](https://github.com/tinyBigGAMES/BoxedLLaMA)** — Delphi Windows uygulamalarında llama.cpp sunucu kurulumunu, güncellemeleri ve Hugging Face GGUF model yönetimini otomatikleştiren yerel yapay zeka araç seti. `#llama-cpp` `#local-ai` `#delphi`
- **[VindexLLM](https://github.com/tinyBigGAMES/VindexLLM)** — GGUF transformer modellerini Vulkan hesaplama gölgelendiricileriyle çalıştıran yerel Delphi GPU çıkarım motoru. Sıfır harici bağımlılık (Python veya CUDA yok), yalnızca `vulkan-1.dll` gerektirir. `#local-inference` `#gguf` `#vulkan-gpu` `#zero-dependency`
- **[LlamaKit](https://github.com/gustavoeenriquez/LlamaKit)** — Derlenmiş Windows DLL leri ve yerel Delphi sarmalayıcı bileşenleriyle llama.cpp GGUF modellerini yerel olarak çalıştıran kütüphane. `#llama-cpp` `#gguf` `#local`
- **[Ollama-Delphi-GUI](https://github.com/HuichanKIM/Ollama-Delphi-GUI)** — Ollama REST API si üzerinden gerçek zamanlı yerel model akışı ve sohbet arayüzü kalıplarını gösteren Delphi masaüstü istemcisi. `#ollama` `#vcl` `#desktop-ui`
- **[llama-cpp-delphi](https://github.com/Embarcadero/llama-cpp-delphi)** — Yerel GGUF modellerini çalıştırmak için resmi Embarcadero llama.cpp sarmalayıcısı. `#llama-cpp` `#embarcadero` `#resmi`
- **[TONNXRuntime](https://github.com/hshatti/TONNXRuntime)** — Masaüstü ve uç cihazlarda önceden eğitilmiş yapay sinir ağlarını çalıştırmak için FreePascal ve Delphi Microsoft ONNX Runtime bağlayıcısı. `#onnx` `#lazarus` `#delphi`

---

## Bulut LLM API İstemcileri

*Büyük yapay zekâ sağlayıcılarının API lerini doğrudan Object Pascal içinden çağırmak için aktif olarak korunan Delphi SDK ları.*

🔍 **Canlı GitHub Aramaları:** [`delphi openai`](https://github.com/search?q=delphi+openai&type=repositories&s=updated&o=desc) · [`delphi anthropic`](https://github.com/search?q=delphi+anthropic&type=repositories&s=updated&o=desc) · [`delphi gemini`](https://github.com/search?q=delphi+gemini&type=repositories&s=updated&o=desc) · [`delphi deepseek`](https://github.com/search?q=delphi+deepseek&type=repositories&s=updated&o=desc)

- **[openai-delphi](https://github.com/landgraf-dev/openai-delphi)** — Tam FreePascal ve Lazarus uyumluluğuna sahip temiz ve hafif OpenAI istemcisi. `#openai` `#lazarus` `#fpc`
- **[DelphiAnthropic](https://github.com/MaxiDonkey/DelphiAnthropic)** — Claude 3.5 & 3.7, görüntü işleme, prompt önbellekleme (prompt caching), araç kullanımı ve akış desteği sunan eksiksiz Anthropic SDK sı. `#anthropic` `#claude-3-7` `#prompt-caching`
- **[DelphiOpenAI](https://github.com/HemulGM/DelphiOpenAI)** — Tam donanımlı OpenAI istemcisi (ChatGPT, Whisper, DALL-E, embeddings, function calling). Azure, DeepSeek ve Ollama ya da bağlanabilir. `#openai` `#gpt-4o` `#function-calling`
- **[DelphiGenAI](https://github.com/MaxiDonkey/DelphiGenAI)** — GPT-4o, görüntü, ses, embedding ve ajan iş akışlarını destekleyen OpenAI kütüphanesi. `#openai` `#multimodal` `#embeddings`
- **[DelphiGemini](https://github.com/MaxiDonkey/DelphiGemini)** — Çok modlu promptlar, kod üretimi, önbellekleme ve ince ayar (fine-tuning) destekleyen Google Gemini SDK sı. `#google-gemini` `#multimodal` `#caching`
- **[DelphiDeepseek](https://github.com/MaxiDonkey/DelphiDeepseek)** — Yerel LM Studio uyumluluğuna sahip DeepSeek akıl yürütme (reasoning) modeli kütüphanesi. `#deepseek` `#reasoning` `#lm-studio`
- **[file2knowledge](https://github.com/MaxiDonkey/file2knowledge)** — OpenAI API entegrasyonunu, vektör deposu aramasını ve oturum tabanlı RAG iş akışlarını gösteren Delphi referans uygulamasıdır. Object Pascal ortamında derinlemesine araştırma ve üretken yapay zekâ etkileşimleri için pratik bir temel plan sunar. `#delphi` `#openai` `#rag` `#vector-search`
- **[DelphiMistralAI](https://github.com/MaxiDonkey/DelphiMistralAI)** — Codestral, görüntü işleme, embedding ve ajan sohbetlerini kapsayan Mistral SDK sı. `#mistral` `#codestral` `#embeddings`
- **[DelphiGroqCloud](https://github.com/MaxiDonkey/DelphiGroqCloud)** — Ultra düşük gecikmeli model çıkarımı için Groq LPU bulut API bağlayıcısı. `#groq` `#fast-inference` `#lpu`
- **[RDOpenAI](https://github.com/baumwollschaf/RDOpenAI)** — OpenAI ChatGPT API entegrasyonu sağlayan olaya dayalı Delphi bileşeni. VCL ve FMX masaüstü uygulamalarında eşzamansız akış ve yanıt yönetimini basitleştirir. `#openai` `#chatgpt` `#cloud-llm` `#vcl`
- **[Gemini4Delphi](https://github.com/delmardelima/Gemini4Delphi)** — Delphi için hafif Google Gemini köprüsü. `#google-gemini` `#delphi`

---

## Test ve GUI Otomasyonu

*Delphi uygulamalarının davranışlarını doğrulamak için yapay zekâ odaklı ve otomatik test araçları.*

🔍 **Canlı GitHub Aramaları:** [`delphi test automation`](https://github.com/search?q=delphi+test+automation&type=repositories&s=updated&o=desc) · [`claude code delphi`](https://github.com/search?q=claude+code+delphi&type=repositories&s=updated&o=desc)

- **[Autopilot for Delphi](https://github.com/GabrielOnDelphi/Autopilot-for-Delphi)** — MCP veya DUnitX aracılığıyla çalışan VCL/FMX formlarını yönetir: fiziksel fareyi oynatmadan bileşenlere tıklar, etiketleri doğrular, pencereleri kapatır ve ekranları test eder. `#vcl` `#fmx` `#gui-automation` `#dunitx`

---

## Derlenmiş Listeler ve Topluluk Dizinleri

*Delphi ekosistemindeki diğer meta-kataloglar ve rehberler.*

🔍 **Canlı GitHub Aramaları:** [`awesome delphi`](https://github.com/search?q=awesome+delphi&type=repositories&s=updated&o=desc) · [`awesome pascal`](https://github.com/search?q=awesome+pascal&type=repositories&s=updated&o=desc)

- **[Awesome-AI-For-Delphi](https://github.com/GabrielOnDelphi/Awesome-AI-For-Delphi)** — Gabriel Moraru'nun hazırladığı ve bu projenin MCP/LSP odaklı, çift dilli ve otomatik keşif mimarisiyle yeniden yapılandırılmasında ilk ilhamı veren Delphi AI repo derlemesi. `#curated-list` `#delphi-ai` `#inspiration`
- **[synopse/awesome-delphi](https://github.com/synopse/awesome-delphi)** — Açık kaynaklı Delphi kütüphaneleri, çatıları, bileşenleri ve araçlarının klasik ve kapsamlı dizini. `#awesome-list` `#delphi`

---

## Topluluk ve Kaynaklar (Ekstra)

> 📌 *Genel Delphi ekosistem kaynakları — AI odaklı değildir. Geliştiricilerin daha geniş Object Pascal topluluğunda yol bulması için ekstra olarak dahil edilmiştir.*

### Türkiye (Türkçe)
* [DelphiCan](https://www.delphican.com/)  
  Türkiye'nin en aktif ve kapsamlı Delphi & Object Pascal geliştirici topluluğu; VCL, FMX, modern mimariler, API ve yapay zekâ tartışmaları.
* [Delphi Türkiye Forum](https://www.delphiturkiye.com/forum/)  
  1998'den beri Türkiye Delphi ekosisteminin en köklü bilgi bankası ve teknik tartışma forumu (`delphiturkiye.com`).

### Forumlar ve Soru-Cevap
* [Delphi-PRAXiS (İngilizce)](https://en.delphipraxis.net/) & [Almanca Sürüm](https://www.delphipraxis.net/)  
  Dünyanın en büyük bağımsız Delphi forumu; [AI-Assisted Coding](https://en.delphipraxis.net/forum/43-ai-assisted-coding/) özel bölümü, LLM entegrasyonu ve modern Pascal tartışmaları.
* [Reddit r/delphi](https://www.reddit.com/r/delphi/)  
  Delphi ve Object Pascal haberleri, araçları ve açık kaynak proje tanıtımları için aktif topluluk alt dizini.
* [Lazarus & Free Pascal Resmi Forumu](https://forum.lazarus.freepascal.org/)  
  Açık kaynak Free Pascal (FPC) ve Lazarus geliştiricileri için resmi tartışma ve teknik bilgi merkezi.
* [Stack Overflow — Delphi Etiketi](https://stackoverflow.com/questions/tagged/delphi)  
  Delphi ve Object Pascal teknik soruları için resmi Soru-Cevap platformu; 7.800'den fazla etiketli soru ve uzman çözüm arşivi.
* [Club Delphi](https://www.clubdelphi.com/) (İspanya 🇪🇸)  
  1996'dan beri İspanyolca konuşan en büyük Delphi topluluğu; AI entegrasyonu, MCP, KAI ve modern framework tartışmalarını kapsayan aktif forumlar.
* [Delphi-Treff](https://www.delphi-treff.de/) (Almanya 🇩🇪)  
  1,4 milyondan fazla arşivlenmiş makaleye sahip dostane Almanca Delphi geliştirici topluluğu; eğitimler ve Foren-Tage topluluk etkinliklerinin ortak organizatörü.
* [FireMonkey RU](https://fire-monkey.ru/) (Rusya 🇷🇺)  
  Rusça konuşan en büyük FireMonkey ve Delphi forumu; Embarcadero tarafından resmi olarak listelenmektedir; rendering, stil, veritabanı ve REST entegrasyonu konularını kapsar.
* [DevMedia / Clube Delphi](https://www.devmedia.com.br/delphi/) (Brezilya 🇧🇷)  
  Portekizce konuşan en büyük yazılım geliştirme portalı; kurumsal Delphi mimarileri, REST servisleri ve zengin teknik rehberler.
* [Australian Delphi Users Group (ADUG)](https://www.adug.org.au/) (Avustralya 🇦🇺)  
  Avustralya'nın resmi Delphi kullanıcı grubu; aktif forum, yıllık sempozyum ve şube toplantıları; özel AI tartışma kategorileri mevcuttur.

### Telegram Grupları
* [Delphi Developers (@delphidevelopers)](https://t.me/delphidevelopers)  
  Embarcadero personeli tarafından takip edilen, çok aktif ve bağımsız Telegram grubu; Discord ve Slack topluluklarıyla çapraz bağlantılar.
* [Delphi BR (@delphibr)](https://t.me/delphibr)  
  Binlerce Brezilyalı Delphi mühendisini birbirine bağlayan, temiz kod, mimari ve modern araçların tartışıldığı doğrulanmış geliştirici kanalı.
* [Delphi & Lazarus (@Delphi_Lazarus)](https://t.me/Delphi_Lazarus)  
  Rusça Delphi ve Lazarus geliştiricileri için Telegram grubu; veritabanları, grafikler ve Android geliştirme için özel alt kanallarla.

### Discord Sunucuları
* [Delphi Community](https://delphi-community.com/)  
  20 dil destekli, 1.300'den fazla üyeye sahip aktif Discord sunucusu; GitHub organizasyonu ve topluluk ekibi tarafından desteklenmektedir.
* [Delphi Programmers](https://discord.gg/nAtEqhMHJK)  
  Embarcadero personeli tarafından aktif olarak takip edilen bağımsız Discord sunucusu; VCL, FMX, RTL, IDE araçları ve web geliştirme için özel kanallar.

### YouTube Kanalları
* [Embarcadero Technologies](https://www.youtube.com/@EmbarcaderoTech)  
  Embarcadero'nun resmi YouTube kanalı; binlerce saat ücretsiz eğitim, CodeRage konferans kayıtları ve başlangıçtan ileri seviyeye ürün demo'ları.
* [Alister Christie — LearnDelphi.tv](https://www.youtube.com/@codegearguru)  
  Delphi MVP; VCL, FireMonkey, FireDAC, çapraz platform ve IDE verimliliği üzerine yüzlerce video eğitim; başlangıçtan uzman seviyesine.
* [Shaun Roselt](https://www.youtube.com/@ShaunRoselt)  
  Yeni başlayanlar için tasarlanmış, projeler üzerinden öğrenmeyi sağlayan kapsamlı Delphi VCL ve FireMonkey eğitim serisi.
* [blangkonfa](https://www.youtube.com/@blangkonfa5124)  
  Delphi ve FireMonkey (FMX) video eğitimleri ve pratik geliştirme gösterimleri.
* [The Silver Pascal Coder](https://www.youtube.com/@TheSilverPascalCoder)  
  Delphi, Free Pascal ve Lazarus üzerine aktif içerik üreten kanal; tasarım örüntüleri (design patterns), loglama ve modern Object Pascal pratikleri.

### Bloglar, Podcast'ler ve Dergiler
* [Embarcadero Topluluk ve Geliştirici Blogları](https://blogs.embarcadero.com/)  
  Resmi geliştirici blogları, sürüm güncellemeleri, SmartCore AI haberleri ve Embarcadero mimarlarından teknik makaleler.
* [BeginEnd.net](https://www.beginend.net/)  
  Object Pascal ve Delphi dünyasının en önemli blog/haber agregatörü; global Delphi ve Free Pascal ekosisteminden blog yazılarını toplar.
* [The Podcast at Delphi.org](https://delphi.org/)  
  Jim McKeeth'in uzun soluklu podcast'i ve blogu; Object Pascal araçları, haberler, topluluk röportajları ve yeni teknolojiler.
* [Blaise Pascal Magazine](https://www.blaisepascalmagazine.eu/)  
  Object Pascal dünyasının tek basılı ve dijital dergisi; Delphi, Free Pascal, Lazarus ve ilgili teknolojileri kapsar, Hollanda OPPascal Vakfı tarafından yayımlanır.

### Öğrenme ve Eğitim
* [LearnDelphi.org](https://learndelphi.org/)  
  Embarcadero tarafından oluşturulan, topluluk destekli ücretsiz öğrenme platformu; her seviye için kitaplar, video kursları, laboratuvarlar ve sertifika kaynakları.
* [Claude Code Training for Delphi Developers](https://training.gdksoftware.com/)  
  GDK Software tarafından sunulan; `CLAUDE.md` mimarisi, MCP kurulumları ve Delphi ajan iş akışlarını kapsayan özel eğitim. `[Ticari]`

### Konferanslar ve Etkinlikler
* [CodeRage](https://blogs.embarcadero.com/coderage-2025/)  
  Embarcadero'nun amiral gemisi yıllık online geliştirici konferansı — ücretsiz ve tamamen sanal; iki hafta boyunca Delphi, C++Builder, AI araçları ve modern geliştirme üzerine 50'den fazla uzman oturumu.
* [ITDevCon](https://itdevcon.it/)  
  Avrupa'nın en içerik zengini Delphi konferansı; bit Time Professionals (Daniele Teti) tarafından organize edilen 14. edisyon Milan'da gerçekleştirildi; DMVCFramework, HTMX ve AI entegrasyonu konularını kapsadı.
* [Zlot Programistów Delphi](https://www.bsc.com.pl/zlot-programistow-delphi-2025/)  
  Polonya'nın önde gelen Delphi geliştirici konferansı; BSC Polska tarafından organize edilmekte, Polonyalı uzmanlar ve Embarcadero'dan Marco Cantù dahil uluslararası konuklarla teknik sunumlar yapılmaktadır.

---

## Katkıda Bulunma (Contributing)

Gözden kaçırdığımız veya henüz fark etmediğimiz bir araç mı var? Lütfen bir [GitHub Issue](../../issues) açarak bizi haberdar edin.

1. **Odak:** Eklenen proje; yapay zekâ, MCP, LSP, AST analizi veya modern geliştirici araçlarıyla Delphi/Object Pascal ekosistemini güçlendirmelidir.
2. **Kalite ve Dağıtım:** Açık kaynaklı ve aktif bakımı yapılan depolar önceliklidir. Ticari araçlar özel bir değer katmalı ve açıkça `[Ticari]` olarak belirtilmelidir.
3. **Değerlendirme:** Önerilen araçlar incelenir ve kriterlere uyanlar sonraki güncelleme döngüsünde kataloğa eklenir. Ekosistemi birlikte büyütmek için katkılarınızdan haberdar olmak isteriz!

---

## Yıldız Geçmişi (Stargazers Over Time)

[![Star History Chart](https://api.star-history.com/svg?repos=cihadkocasahan/Awesome-Delphi-AI&type=Date)](https://star-history.com/#cihadkocasahan/Awesome-Delphi-AI&Date)

## Katkıda Bulunanlar (Contributors)

<a href="https://github.com/cihadkocasahan/Awesome-Delphi-AI/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=cihadkocasahan/Awesome-Delphi-AI" />
</a>

---

## Güvenlik Uyarısı ve Sorumluluk Reddi (Disclaimer)

> ⚠️ **Önemli Güvenlik Bildirimi ve Geliştirici Sorumluluğu**
>
> 1. **Yalnızca Dizin ve Katalogdur:** Bu depo, otomatik ve topluluk tarafından derlenmiş bir açık kaynak kataloğudur. Bir projenin bu listede yer alması; güvenlik doğrulaması, kod denetimi veya resmi bir onay anlamına **gelmez**.
> 2. **Derlenmemiş ve Denetlenmemiş Üçüncü Taraf Kodlar:** Bu listenin yöneticileri, burada bağlantısı verilen tüm üçüncü taraf depoları, ikili dosyaları (`.dll`, `.bpl`), betikleri veya kütüphaneleri bizzat derlememiş, denetlememiş ve çalıştırmamıştır.
> 3. **Geliştiricinin Kendi İnceleme Yükümlülüğü:** Herhangi bir üçüncü taraf kodu, derlenmiş kütüphaneyi veya MCP sunucusunu yerel geliştirme ortamınıza, şirket ağınıza veya canlı üretim sistemlerinize entegre etmeden önce kaynak kod incelemesi, bağımlılık taraması ve güvenlik denetimi yapmak **tamamen sizin sorumluluğunuzdadır**.
> 4. **Garanti Verilmez:** Tüm bağlantılar ve kaynaklar hiçbir garanti (açık veya zımni) olmaksızın, tamamen *"olduğu gibi"* sağlanmaktadır. Bağlantılı yazılımların kullanımından kaynaklanabilecek herhangi bir veri kaybı, güvenlik açığı, sistem arızası veya zarardan depo yöneticileri hiçbir koşulda sorumlu tutulamaz.
