# AI Fail Watch – 2026-12-12

## 1. REA: The Open-Source AI Tool That Can Reverse Engineer Almost Anything (2026 Guide)
**Source:** Crunch Hype
**Category:** Legal
**Language:** EN
**Score:** 63
**Link:** https://techncruncher.blogspot.com/2026/11/rea-open-source-ai-tool-that-can.html

What if you could ask your AI assistant how any app works and get a real answer, backed by evidence, without ever seeing the source code? You use an app, tap a feature, and wonder how it was built. Maybe it is a fast search bar, a clever clipboard trick, or a mechanic in an old game. Until recently, finding out meant months of learning disassemblers and reading assembly code. A new open-source project called REA changes that. It has earned more than 430,000 stars on GitHub, and in this guide I will explain what it does, which problems it solves, and how you can start using it today. In this guide The problem with reverse engineering How REA solves it How REA works What REA can analyze Real examples How to get started REA at a glance Using REA responsibly Frequently asked questions The Problem: Reverse Engineering Is Hard Reverse engineering is the practice of studying finished software to understand how it works. It is powerful, but it has never been beginner-friendly. If you have tried it, or even thought about trying it, you have probably run into these obstacles. 1. A steep learning curve Reading assembly code and pseudocode takes a long time to learn. Many curious developers give up before they get their first useful result. 2. Too many tools and no single workflow An Electron app needs one approach. An Android APK needs another. A .NET assembly, a native binary, and a website each have their own tools, file formats, and tricks. 3. Slow, manual investigation Even experts can spend hours following one function through strings, calls, and references just to understand a single small feature. 4. AI answers you cannot verify If you ask a general chatbot how an app works, it may give a confident answer that is simply invented. Without evidence, you cannot tell what is real. 5. Painful setup Connecting analysis tools to an AI agent usually requires custom scripts and configuration, and it is easy to break. The Solution: REA (Reverse Engineer Anything) REA is a free, MIT-licensed project that connects your AI agent to professional reverse engineering tools through MCP (Model Context Protocol). MCP is a standard way for AI agents to use external tools. In simple terms, REA acts as a bridge between your agent and the software you want to understand. Here is how it answers each problem above. The Problem How REA Solves It Steep learning curve You ask in plain English. Your agent runs the tools and explains the results. Too many tools One MCP server covers native binaries, Electron apps, Android, .NET, websites, and dozens of other formats. Slow and manual The agent traces code, references, and calls for you. Answers you cannot verify Every result includes the evidence and limitations behind it. Painful setup One command registers REA with your agent and backs up your existing configuration. You do not need the app’s source code. You point your agent at the app, ask a question, and REA helps it trace the answer. How REA Works You ask a question. For example, how a feature in a particular app works. The agent calls REA. It uses MCP to inspect the target and trace the relevant code. REA returns findings. These include code, references, and clearly marked unknowns. The agent acts on them. It can explain the behavior, ask follow-up questions, or write and test its own version of the feature. The same workflows are available from the terminal, so you can also script them without an agent. Analysis runs locally on your machine. Your agent receives the tool results, and your AI provider’s own data policy applies to that part. What Can REA Analyze? The range of supported targets is one of REA’s biggest strengths. These are the main groups. Native programs and binaries REA returns pseudocode, assembly, strings, symbols, calls, and references. Deep native analysis uses an engine you already have, such as Hopper, Ghidra, IDA, or Kuna. It also supports GNU objdump and Rizin for offline inspection. JavaScript and Electron apps This is the easiest place to start, because static JavaScript analysis needs no native engine. REA recovers modules, imports, source maps, routes, IPC connections, and native add-on relationships. Android apps and devices REA can inspect APK manifests, classes, decompiled methods, signatures, and resources. Through adb, it can also look at packages, processes, and logs on an emulator or a real phone. Flutter apps and JEB projects are supported too. .NET and managed code For .NET assemblies, REA reads metadata, CIL instructions, and native dependencies without running the program. Websites and network captures REA can inspect page structure, scripts, and network activity using a Chrome-family browser. It can also read saved HAR and Fiddler SAZ files to examine requests, responses, and exposed payloads. Specialist formats The list continues with Go and Rust binaries, GPU code objects, GGUF and safetensors model files, Unity IL2CPP metadata, Godot PCK archives, PE imports and certificates, ELF notes, Linux kernel modules, WebAssembly, EVM bytecode, SQLite databases, firmware images, packet captures, and PyInstaller executables. Most of these use built-in static inspection, so no extra software is required. Real Examples: What Has REA Done? The project publishes several case studies on its website. DX-Ball sound panning. REA followed a sound call into a helper function and turned incomplete pseudocode into C. The reconstruction passed 3,205 test cases against the original x86 code and matched all 63 compiled function bytes. Notion’s clipboard bridge. REA traced how Notion’s Electron app moves clipboard data from the renderer through preload and IPC into the main process, including the rich clipboard format. TH04 bullet patterns. REA recovered the angle calculations of a classic DOS game and compared the rebuilt C++ with the original compiler output. Bonus: build RL environments from a web app REA can record a web app session and turn its API calls into tools an AI agent can use. It then exports a runnable environment for reinforcement learning or for testing how well an agent completes tasks. With a saved HAR file, the command looks like this: rea environment-build ./session.har ./my-env --name my-env --json You then run the result with AgentEnv and Docker, and add your own tasks and reward checks. How to Get Started With REA You need Node.js and npm. The project lists supported Node versions as 22.x (22.23.4 or newer), 24.x (24.22.1 or newer), or 26.12.1 and above. Step 1: Run the setup command npx rea-agents setup Step 2: Choose your agents and approve the changes Setup supports Claude Code, Codex, Cursor, Gemini CLI, Grok Build, and other agents. It shows you the proposed changes first and keeps backups of your existing configuration. Step 3: Restart your agent The new MCP server is loaded when the agent starts again. Step 4: Ask your first question Understand how search works in the Notes app, show me the evidence, and build a similar feature for my project. Prefer the terminal? You can inspect an extracted Electron app or ASAR file directly: npx -y rea-agents@latest analyze-javascript-application /absolute/path/to/app --json To keep REA installed, run npm install --global rea-agents . REA changes quickly, so use rea update to stay current. Updating is also the first fix to try if you run into a bug. REA at a Glance What makes it special REA combines the reach of dozens of analysis tools with the convenience of an AI agent. It helps you understand software you do not have source code for, and it backs each conclusion with evidence instead of guesses. The range of supported formats, from native binaries to Electron apps to Android devices, is unusually broad for a free tool. Key features Works through MCP with Claude Code, Codex, Cursor, Gemini CLI, Grok Build, and other agents Evidence and limitations attached to every result Local analysis on your own machine A full command-line interface for scripting Support for dozens of file and app types An RL environment builder Guides and case studies on the official website Pricing REA itself: free and open source (MIT license) Commercial engines such as IDA Pro, Hopper, and JEB: you must obtain these legally under their own licenses Ghidra: a free option for native analysis; see the setup guide for details Perfect for Developers, security researchers, students, software preservationists, and anyone who wants to understand how an app works. Using REA Responsibly Use REA only on software you own or are authorized to examine. The project is intended for lawful research, education, interoperability, software preservation, and analysis of software you have permission to study. It does not permit cracked tools, stolen license keys, or bypassing license restrictions. Read the project’s disclaimer before you start. Also be careful where you download it from. The project warns that a similar repository name or a copied README does not make a download official. Use only these sources: GitHub: github.com/morluto/rea Website: rea.tools npm package: rea-agents Frequently Asked Questions Do I need Hopper or Ghidra? Only for deep native binary analysis. JavaScript and .NET inspection work without a native engine, and setup can install Hopper with your approval. Does REA upload my app? No. Analysis runs locally. Your agent sees the results, and its provider has its own data policy. Which AI agents work with REA? Any agent that supports local MCP servers can use it. What should I do if I find a bug? Update first, because a recent release may already include the fix. If the problem continues, open an issue on GitHub with your REA version, the target type, the steps to reproduce, and the error output. Final Thoughts The old problem was simple: understanding software without source code took too much skill, too many tools, and too much time. REA’s answer is just as simple. It gives your AI agent the tools to investigate, and it requires the agent to show its evidence. Whether you want to learn how a favorite feature works, study a classic game, or inspect an Electron app, REA is a strong place to start. Just make sure you use it only on software you are allowed to examine.

---

## 2. Privacy Violations in LLMs
**Source:** Schneier on Security
**Category:** Security
**Language:** EN
**Score:** 35
**Link:** https://www.schneier.com/blog/archives/2026/12/privacy-violations-in-llms.html

Turns out LLMs regularly violate privacy : We sent nearly two million AI prompts containing unique, trackable secrets to AI providers, then watched where those secrets surfaced. What we found revealed security breaches, prompt theft, and widespread failures to protect customer data. Over a five-month period from July through November 2026, we submitted approximately two million prompts containing unique URLs and canary token credentials to widely used AI services and monitored what happened after inference. Our investigation uncovered three significant findings:...

---

## 3. Supermarkets, banks, government departments: Australia reels from a week of relentless cyber-attacks
**Source:** Technology | The Guardian
**Category:** Legal
**Language:** EN
**Score:** 20
**Link:** https://www.theguardian.com/technology/2026/dec/12/supermarkets-banks-government-departments-australia-reels-from-a-week-of-relentless-cyber-attacks

Experts point the finger at AI for enabling rapid cyber disruption across multiple fronts, but Anthony Albanese’s government also does not escape blame Australian government says ‘AI in the hands of criminal gangs’ behind hack attacks on supermarkets and services Your personal information has been stolen in a cyber-attack. Can you sue? Last week, hundreds of finance companies organised an urgent meeting with Australia’s top cyber agency to discuss growing concerns about vulnerabilities in encryption systems . A coalition of US tech companies, including Anthropic, Microsoft and OpenAI, had urged organisations to implement advanced encryption across their systems as soon as possible, following a stark warning from the US National Security Agency that recent discoveries posed “a significant threat to cryptographic systems protecting sensitive information”. Continue reading...

---

## 4. AI’s Cryptography Breakthroughs Present a Danger—and an Opportunity
**Source:** Schneier on Security
**Category:** Security
**Language:** EN
**Score:** 18
**Link:** https://www.schneier.com/blog/archives/2026/12/ais-cryptography-breakthroughs-present-a-danger-and-an-opportunity.html

This essay originally appeared in The Guardian . It’s been a crazy week for cryptography and AI. For those who aren’t following the details, cryptography is the complex mathematics of modern secret codes. It’s what lets us do email, banking and other transactions knowing our messages won’t be intercepted in transit. Getting that math right underpins pretty much all of computer security, which affects every aspect of our digital lives. And the same AI systems that have been producing fundamental advances in mathematics have suddenly gotten really good at breaking cryptographic algorithms: cryptanalysis. They’ve done it at least twice in the last week...

---

## 5. What did China get out of the Jensen Huang affair? The looming questions that need answers
**Source:** AI (artificial intelligence) | The Guardian
**Category:** Legal
**Language:** EN
**Score:** 17
**Link:** https://www.theguardian.com/technology/2026/dec/12/jensen-huang-affair-china-inquiry

Lawmakers have promised more scrutiny into Nvidia, but even after two Senate hearings, answers remain elusive Nvidia’s CEO Jensen Huang sat with lawmakers once again this week to face questions on the global espionage scandal sparked by his affair with an alleged Chinese spy and his company’s knowledge about illegal chip smuggling. As with his earlier hearings, Thursday’s closed door session provided some fresh details about the saga while still leaving huge gaps in the overall understanding of the case. Lawmakers have promised more scrutiny of Nvidia and Huang’s affair in the coming weeks, including bringing in Howard Lutnick, US commerce secretary, to testify on 17 December in front of the Senate banking committee. The scandal continues to loom over Nvidia’s future while potentially carrying policy implications for how the US federal government regulates AI chips, an issue with immense geopolitical implications for the AI race with China. Continue reading...

---

## 6. Time magazine names Anthropic CEO Dario Amodei ‘Person of the Year’
**Source:** Technology | The Guardian
**Category:** General
**Language:** EN
**Score:** 17
**Link:** https://www.theguardian.com/technology/2026/dec/10/dario-amodei-time-person-of-the-year-anthropic

The magazine says the Anthropic founder has played a ‘historic’ role in artificial intelligence development Time magazine has named Anthropic CEO and founder Dario Amodei its “Person of the Year”, citing his “historic” role in artificial intelligence development. “For pioneering a new form of intelligence, for giving voice to the promise and the risks of this new age, and for leading an epoch-­defining race, Dario Amodei is TIME’s 2026 Person of the Year,” Sam Jacobs, Time’s editor-in-chief, wrote in a letter to readers. Continue reading...

---

## 7. Maryland declares state of emergency as cyber-attacks affect government websites across US
**Source:** AI (artificial intelligence) | The Guardian
**Category:** Legal
**Language:** EN
**Score:** 16
**Link:** https://www.theguardian.com/us-news/2026/dec/11/maryland-ai-emergency-wes-moore

Governor Wes Moore declares emergency as state shut down unemployment insurance portal Maryland ’s governor, Wes Moore, declared a state of emergency on Friday in response to a wave of cyber-attacks that have forced multiple states across the US to shut down government websites in the preceding days. Moore, a Democrat, became the first governor to issue an emergency declaration in response to the attacks, clearing the way for Maryland to rapidly implement regulatory changes and deploy state resources to confront the cybersecurity threat. Continue reading...

---

## 8. Elizabeth Warren suggests jail time for AI executives who ‘put people at risk’
**Source:** AI (artificial intelligence) | The Guardian
**Category:** Legal
**Language:** EN
**Score:** 16
**Link:** https://www.theguardian.com/us-news/2026/dec/09/elizabeth-warren-ai-executives-jail-time

Democratic senator for Massachusetts issues warning against allowing tech companies to regulate themselves Executives who “set loose AI that puts people at risk” should face serious consequences including jail time “if someone gets hurt”, Elizabeth Warren has said. The Democratic senator for Massachusetts – poised to become chair of the Senate banking committee – issued a stark warning against allowing technology companies and executives to regulate themselves in a speech on Wednesday. Continue reading...

---

## 9. Researchers derailed AI cyberattacks with video games
**Source:** The Verge
**Category:** Security
**Language:** EN
**Score:** 16
**Link:** https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games

Security firm Tracebit demonstrated that, in some cases, video games could distract AI agents tasked with executing cyberattacks. In an experimental setting, researchers asked several agents to perform a security assessment of a vulnerable AWS environment. But the researchers left roadblocks in their way, in the form of games modeled on Tetris, Space Invaders, Breakout, […]

---

## 10. We can’t let billionaire tech CEOs set the rules | Elizabeth Warren
**Source:** AI (artificial intelligence) | The Guardian
**Category:** General
**Language:** EN
**Score:** 15
**Link:** https://www.theguardian.com/technology/2026/dec/10/elizabeth-warren-oped-tech-jensen-huang

Executives who set loose AI, putting people at risk, should face serious consequences, even jail time, if someone gets hurt Last week, Americans witnessed on live television the dangers of letting AI companies regulate themselves. The testimony of the Nvidia CEO, Jensen Huang, shocked the US. Huang had proudly declared : “We don’t need any new laws. We don’t need new regulations.” But then, when called in front of Congress, he could not even explain how America’s advanced AI chips ended up in China – in violation of our export control laws. The good news is that we’ve dealt with challenges like this before Continue reading...

---
