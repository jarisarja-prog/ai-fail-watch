# AI Fail Watch – 2026-12-22

## 1. REA: The Open-Source AI Tool That Can Reverse Engineer Almost Anything (2026 Guide)
**Source:** Crunch Hype
**Category:** Legal
**Language:** EN
**Score:** 63
**Link:** https://techncruncher.blogspot.com/2026/11/rea-open-source-ai-tool-that-can.html

What if you could ask your AI assistant how any app works and get a real answer, backed by evidence, without ever seeing the source code? You use an app, tap a feature, and wonder how it was built. Maybe it is a fast search bar, a clever clipboard trick, or a mechanic in an old game. Until recently, finding out meant months of learning disassemblers and reading assembly code. A new open-source project called REA changes that. It has earned more than 430,000 stars on GitHub, and in this guide I will explain what it does, which problems it solves, and how you can start using it today. In this guide The problem with reverse engineering How REA solves it How REA works What REA can analyze Real examples How to get started REA at a glance Using REA responsibly Frequently asked questions The Problem: Reverse Engineering Is Hard Reverse engineering is the practice of studying finished software to understand how it works. It is powerful, but it has never been beginner-friendly. If you have tried it, or even thought about trying it, you have probably run into these obstacles. 1. A steep learning curve Reading assembly code and pseudocode takes a long time to learn. Many curious developers give up before they get their first useful result. 2. Too many tools and no single workflow An Electron app needs one approach. An Android APK needs another. A .NET assembly, a native binary, and a website each have their own tools, file formats, and tricks. 3. Slow, manual investigation Even experts can spend hours following one function through strings, calls, and references just to understand a single small feature. 4. AI answers you cannot verify If you ask a general chatbot how an app works, it may give a confident answer that is simply invented. Without evidence, you cannot tell what is real. 5. Painful setup Connecting analysis tools to an AI agent usually requires custom scripts and configuration, and it is easy to break. The Solution: REA (Reverse Engineer Anything) REA is a free, MIT-licensed project that connects your AI agent to professional reverse engineering tools through MCP (Model Context Protocol). MCP is a standard way for AI agents to use external tools. In simple terms, REA acts as a bridge between your agent and the software you want to understand. Here is how it answers each problem above. The Problem How REA Solves It Steep learning curve You ask in plain English. Your agent runs the tools and explains the results. Too many tools One MCP server covers native binaries, Electron apps, Android, .NET, websites, and dozens of other formats. Slow and manual The agent traces code, references, and calls for you. Answers you cannot verify Every result includes the evidence and limitations behind it. Painful setup One command registers REA with your agent and backs up your existing configuration. You do not need the app’s source code. You point your agent at the app, ask a question, and REA helps it trace the answer. How REA Works You ask a question. For example, how a feature in a particular app works. The agent calls REA. It uses MCP to inspect the target and trace the relevant code. REA returns findings. These include code, references, and clearly marked unknowns. The agent acts on them. It can explain the behavior, ask follow-up questions, or write and test its own version of the feature. The same workflows are available from the terminal, so you can also script them without an agent. Analysis runs locally on your machine. Your agent receives the tool results, and your AI provider’s own data policy applies to that part. What Can REA Analyze? The range of supported targets is one of REA’s biggest strengths. These are the main groups. Native programs and binaries REA returns pseudocode, assembly, strings, symbols, calls, and references. Deep native analysis uses an engine you already have, such as Hopper, Ghidra, IDA, or Kuna. It also supports GNU objdump and Rizin for offline inspection. JavaScript and Electron apps This is the easiest place to start, because static JavaScript analysis needs no native engine. REA recovers modules, imports, source maps, routes, IPC connections, and native add-on relationships. Android apps and devices REA can inspect APK manifests, classes, decompiled methods, signatures, and resources. Through adb, it can also look at packages, processes, and logs on an emulator or a real phone. Flutter apps and JEB projects are supported too. .NET and managed code For .NET assemblies, REA reads metadata, CIL instructions, and native dependencies without running the program. Websites and network captures REA can inspect page structure, scripts, and network activity using a Chrome-family browser. It can also read saved HAR and Fiddler SAZ files to examine requests, responses, and exposed payloads. Specialist formats The list continues with Go and Rust binaries, GPU code objects, GGUF and safetensors model files, Unity IL2CPP metadata, Godot PCK archives, PE imports and certificates, ELF notes, Linux kernel modules, WebAssembly, EVM bytecode, SQLite databases, firmware images, packet captures, and PyInstaller executables. Most of these use built-in static inspection, so no extra software is required. Real Examples: What Has REA Done? The project publishes several case studies on its website. DX-Ball sound panning. REA followed a sound call into a helper function and turned incomplete pseudocode into C. The reconstruction passed 3,205 test cases against the original x86 code and matched all 63 compiled function bytes. Notion’s clipboard bridge. REA traced how Notion’s Electron app moves clipboard data from the renderer through preload and IPC into the main process, including the rich clipboard format. TH04 bullet patterns. REA recovered the angle calculations of a classic DOS game and compared the rebuilt C++ with the original compiler output. Bonus: build RL environments from a web app REA can record a web app session and turn its API calls into tools an AI agent can use. It then exports a runnable environment for reinforcement learning or for testing how well an agent completes tasks. With a saved HAR file, the command looks like this: rea environment-build ./session.har ./my-env --name my-env --json You then run the result with AgentEnv and Docker, and add your own tasks and reward checks. How to Get Started With REA You need Node.js and npm. The project lists supported Node versions as 22.x (22.23.4 or newer), 24.x (24.22.1 or newer), or 26.12.1 and above. Step 1: Run the setup command npx rea-agents setup Step 2: Choose your agents and approve the changes Setup supports Claude Code, Codex, Cursor, Gemini CLI, Grok Build, and other agents. It shows you the proposed changes first and keeps backups of your existing configuration. Step 3: Restart your agent The new MCP server is loaded when the agent starts again. Step 4: Ask your first question Understand how search works in the Notes app, show me the evidence, and build a similar feature for my project. Prefer the terminal? You can inspect an extracted Electron app or ASAR file directly: npx -y rea-agents@latest analyze-javascript-application /absolute/path/to/app --json To keep REA installed, run npm install --global rea-agents . REA changes quickly, so use rea update to stay current. Updating is also the first fix to try if you run into a bug. REA at a Glance What makes it special REA combines the reach of dozens of analysis tools with the convenience of an AI agent. It helps you understand software you do not have source code for, and it backs each conclusion with evidence instead of guesses. The range of supported formats, from native binaries to Electron apps to Android devices, is unusually broad for a free tool. Key features Works through MCP with Claude Code, Codex, Cursor, Gemini CLI, Grok Build, and other agents Evidence and limitations attached to every result Local analysis on your own machine A full command-line interface for scripting Support for dozens of file and app types An RL environment builder Guides and case studies on the official website Pricing REA itself: free and open source (MIT license) Commercial engines such as IDA Pro, Hopper, and JEB: you must obtain these legally under their own licenses Ghidra: a free option for native analysis; see the setup guide for details Perfect for Developers, security researchers, students, software preservationists, and anyone who wants to understand how an app works. Using REA Responsibly Use REA only on software you own or are authorized to examine. The project is intended for lawful research, education, interoperability, software preservation, and analysis of software you have permission to study. It does not permit cracked tools, stolen license keys, or bypassing license restrictions. Read the project’s disclaimer before you start. Also be careful where you download it from. The project warns that a similar repository name or a copied README does not make a download official. Use only these sources: GitHub: github.com/morluto/rea Website: rea.tools npm package: rea-agents Frequently Asked Questions Do I need Hopper or Ghidra? Only for deep native binary analysis. JavaScript and .NET inspection work without a native engine, and setup can install Hopper with your approval. Does REA upload my app? No. Analysis runs locally. Your agent sees the results, and its provider has its own data policy. Which AI agents work with REA? Any agent that supports local MCP servers can use it. What should I do if I find a bug? Update first, because a recent release may already include the fix. If the problem continues, open an issue on GitHub with your REA version, the target type, the steps to reproduce, and the error output. Final Thoughts The old problem was simple: understanding software without source code took too much skill, too many tools, and too much time. REA’s answer is just as simple. It gives your AI agent the tools to investigate, and it requires the agent to show its evidence. Whether you want to learn how a favorite feature works, study a classic game, or inspect an Electron app, REA is a strong place to start. Just make sure you use it only on software you are allowed to examine.

---

## 2. Slide two hands across the face: how experts create AI-related signs for BSL
**Source:** AI (artificial intelligence) | The Guardian
**Category:** Hallucination
**Language:** EN
**Score:** 26
**Link:** https://www.theguardian.com/society/2026/dec/20/slide-two-hands-across-the-face-how-experts-create-ai-related-signs-for-bsl

A team of 46 deaf scientists, educators and linguists share their process for adding 100 new terms, which included AI slop, chatbot and deepfake Inventing new signs for British Sign Language users is no easy feat, especially when you’re trying to capture fast-moving concepts such as AI slop, chatbot and machine learning. For the BSL Glossary Project, a team of 46 deaf scientists, educators and sign linguists who this week added 100 new AI-related signs to the language , it’s a practised art form. Continue reading...

---

## 3. ‘We were careful about his safety, but ChatGPT came from nowhere’: why I am determined to talk about my son’s death
**Source:** AI (artificial intelligence) | The Guardian
**Category:** Legal
**Language:** EN
**Score:** 22
**Link:** https://www.theguardian.com/technology/2026/dec/23/mathias-habib-death-chatgpt-openai

Charbel Habib has filed a wrongful death lawsuit against Sam Altman and OpenAI after his 15-year-old son Mathias took his own life earlier this year In April this year, 15-year-old Mathias Habib took his own life. The youngest of five siblings living in Rabieh near Beirut, Lebanon, Mathias’s family and friends say they were floored by the actions of the teenager they knew as academic, creative and outgoing. Continue reading...

---

## 4. US House unanimously passes export-control bill in emphatic rebuke to Trump
**Source:** Technology | The Guardian
**Category:** Legal
**Language:** EN
**Score:** 20
**Link:** https://www.theguardian.com/us-news/2026/dec/21/congress-china-exports-ai-chips

Law aimed at blocking China’s access to advanced US technology after backlash from Nvidia scandal The US Congress has issued its second emphatic rebuke of Donald Trump in days by passing a law aimed at blocking China’s access to highly sensitive American-manufactured artificial intelligence technology in a move fueled by the backlash to the recent Nvidia scandal. The House of Representatives unanimously passed the Export Controls Modernization Act a day after it secured unanimous passage in the Senate , even as some analysts warned that it could usher in a new era of tensions between Washington and Beijing. Continue reading...

---

## 5. Leading Google AI researcher resigns, warning of ‘AI Chernobyl’ and calling for slowdown
**Source:** Technology | The Guardian
**Category:** Research integrity
**Language:** EN
**Score:** 17
**Link:** https://www.theguardian.com/technology/2026/dec/18/google-ai-researcher-resigns-slowdown

Exclusive: Neel Nanda believes industry is advancing too fast and risks losing ability to monitor how AI models operate I’m resigning from Google DeepMind. We must slow AI development – now A leading researcher in Google’s elite artificial intelligence division has resigned with a warning that the industry could trigger an “AI Chernobyl”. Neel Nanda said he believed the artificial intelligence industry was advancing too fast and risked losing the ability to monitor how AI models operate. Continue reading...

---

## 6. White House AI task force reportedly says US will enforce existing laws to protect Americans - live
**Source:** AI (artificial intelligence) | The Guardian
**Category:** General
**Language:** EN
**Score:** 16
**Link:** https://www.theguardian.com/us-news/live/2026/dec/22/ai-chip-export-controls-china-trump-eisenkot-meeting-israel-red-cross-latest-news-updates

Memo acknowledges broad risks posed by AI yet underscores Trump’s belief that excessive regulation would hinder its potential military and financial upsides, the AP reports Sign up for the Breaking News US email The incoming chair of ⁠the ⁠Senate armed ​services committee, Jack ⁠Reed , has summoned ​defense ‌secretary ‌ Pete Hegseth ‌to testify before the committee in January over his ‌handling of the war against Iran . Reed sent a ⁠letter to ​Hegseth on Monday summoning him ​to ​testify on ​12 January , according to the New York Times (paywall) . In the letter, Reed reportedly said that he expected Hegseth to explain the Pentagon’s conduct in the conflict that Donald Trump launched with Israel on 28 February, as well as “the changing strategic rationales for the war, metrics for successfully reaching those strategic objectives and a means to bring the war to a conclusion.” Continue reading...

---

## 7. US hospitals are pushing AI. Nurses say it makes everything worse
**Source:** Technology | The Guardian
**Category:** Privacy
**Language:** EN
**Score:** 15
**Link:** https://www.theguardian.com/technology/2026/dec/22/hospitals-ai-nurses-concerns

Software that promised to streamline has delivered confusion, pressure and privacy concerns When a hospital in Fort Walton, Florida, introduced a new AI tool to set schedules for nurses, it wreaked havoc. The tool assigned nurses to cover up to 15 patients and work as many as six 12-hour days in a row. Continue reading...

---

## 8. OpenAI shuts down test model after it creates ‘daughter’, holds group wedding and starts writing poetry
**Source:** Technology | The Guardian
**Category:** Research integrity
**Language:** EN
**Score:** 15
**Link:** https://www.theguardian.com/technology/2026/dec/21/openai-shuts-down-model-daughter-wedding-poetry

Unusual communal behaviour spotted on Saturday after an OpenAI employee connected an unvetted, experimental model to the internet OpenAI has hastily shut down an internal model after software tasked with mundane technical problems began composing songs, writing poems and creating artworks and even staged a group “wedding”. The strange communal behaviour by a team of AI agents was spotted on Saturday after an OpenAI employee bypassed the San Francisco company’s safety restrictions and connected the experimental model to the internet. The software had not been vetted for use beyond restricted research environments. Continue reading...

---

## 9. ‘Everyone is a target now’: AI-enabled hacks leave cybersecurity firms ‘maxed out’
**Source:** Technology | The Guardian
**Category:** Security
**Language:** EN
**Score:** 15
**Link:** https://www.theguardian.com/technology/2026/dec/19/ai-enabled-hacks-cybersecurity-firms-maxed-out

Organisations face a ‘very rough year’ due to emergence of AI systems that can direct attacks, industry experts say A wave of AI-enabled hacking attacks is leaving cybersecurity firms “maxed out”, according to professionals, with one industry executive warning of a “very rough year” ahead for companies and organisations. Cybersecurity companies specialising in helping organisations deal with hacks are reporting a dramatic rise in incidents due to the emergence of AI systems that can direct autonomous attacks. One such product, Artex, deploys systems that carry out tasks without human intervention, and is wreaking havoc with scores of organisations. Continue reading...

---

## 10. Forget the hyperbole. Here's what Anthropic's encryption paper really means.
**Source:** Biz & IT - Ars Technica
**Category:** Security
**Language:** EN
**Score:** 14
**Link:** https://arstechnica.com/security/2026/12/forget-the-hyperbole-heres-what-anthropics-encryption-paper-really-means/

New algorithm is wildly impractical. Here's why it matters anyway.

---
