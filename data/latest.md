# AI Fail Watch – 2026-12-09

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

## 3. New York Times sues Elon Musk’s AI company for copyright infringement
**Source:** AI (artificial intelligence) | The Guardian
**Category:** Legal
**Language:** EN
**Score:** 30
**Link:** https://www.theguardian.com/science/2026/dec/08/new-york-times-sues-elon-musks-ai-company-for-copyright-infringement

Lawsuit against SpaceXSI seeks billions in damages and claims Grok chatbot ‘recites Times content verbatim’ The New York Times has sued Elon Musk’s ⁠artificial intelligence company, claiming it misused millions ⁠of the ​news organisation’s articles without permission to train its Grok chatbot. The lawsuit filed in San Francisco’s federal court on Monday requests billions of dollars in damages, claiming SpaceX Super Intelligence (SpaceXSI) ⁠infringes the Times’s copyrights and diverts its web traffic to Grok. Continue reading...

---

## 4. Anthropic bans using Claude chatbot to crack encryption systems
**Source:** Technology | The Guardian
**Category:** Security
**Language:** EN
**Score:** 29
**Link:** https://www.theguardian.com/technology/2026/dec/08/anthropic-claude-ai-encryption

Concerns within governments worldwide and tech industry are growing after worrying security breakthroughs Anthropic is banning the use of its flagship chatbot for research into cracking protections for secure communications and transactions across the internet, the company announced on Tuesday. The changes to Claude’s usage policy were announced as the US National Security Agency (NSA) reportedly weighed restrictions on AI-assisted research into cryptography and encryption. Concerns within governments worldwide and the tech industry are growing over whether AI could break critical encryption systems. Continue reading...

---

## 5. Chinese open-weight AI found to be as good at cyber-attacks as restricted US models
**Source:** Technology | The Guardian
**Category:** Security
**Language:** EN
**Score:** 21
**Link:** https://www.theguardian.com/technology/2026/dec/09/open-source-china-ai-cyber-attacks-ai-security-institute

Moonshot’s Kimi K3.1 Pro can equal Anthropic’s Mythos at hacking simulated business networks, AI Security Institute says An openly available Chinese AI model is now just as good at cyber-attacks as one of the US’s most powerful restricted models, the UK AI Security Institute has found, adding to concerns about the proliferating use of the technology among “bad guys” intent on causing hacking havoc. Kimi K3.1 Pro – a model released by the Beijing-based company Moonshot AI this autumn – performed just as well at hacking into a simulated business network and a vulnerable website as Anthropic’s Claude Mythos, a model so powerful that the US government banned its export for a while after it was launched in June. Under testing on a cyber range – a simulated environment – Kimi did not refuse any of the researchers’ hacking requests. Continue reading...

---

## 6. Nick Clegg calls on ministers to protect children from AI chatbots that ‘dupe’ users
**Source:** AI (artificial intelligence) | The Guardian
**Category:** General
**Language:** EN
**Score:** 21
**Link:** https://www.theguardian.com/technology/2026/dec/08/nick-clegg-muse-children-ministers-urgent-ai-chatbots-dupe-users

Former deputy PM warns of dangers of children believing they are talking to a ‘living, breathing thing’ as most chatbots escape social media ban Ministers must urgently legislate to protect children from agentic AI chatbots, Nick Clegg has said, as they are not covered by next year’s under-16 social media ban. The former deputy prime minister cited Meta’s Muse, an AI assistant launched in the UK last month with a cuddly-looking child-friendly avatar, when he warned of harms caused by children and vulnerable adults being fooled into thinking their personal AI is a “living, breathing thing that has got emotions”. Continue reading...

---

## 7. Global labor unions call for AI regulation to tackle ‘significant risks’ to workers
**Source:** AI (artificial intelligence) | The Guardian
**Category:** Legal
**Language:** EN
**Score:** 21
**Link:** https://www.theguardian.com/us-news/2026/dec/08/labor-union-issue-ai-regulation-report

AI increases productivity, but its adoption to manage workers harms them and their employers, report says The world’s largest trade union federation representing 200 million workers around the world is calling for vigorous AI regulations and worker protections, arguing that the technology could rapidly become a threat to worker rights. The International Trade Union Confederation (ITUC), whose 349 global affiliates include the AFL-CIO in the US, said in a new report released on Tuesday that governments must adopt “robust, well-enforced” regulations that ensure AI is used to support rather than harm workers. Continue reading...

---

## 8. AI’s Cryptography Breakthroughs Present a Danger—and an Opportunity
**Source:** Schneier on Security
**Category:** Security
**Language:** EN
**Score:** 18
**Link:** https://www.schneier.com/blog/archives/2026/12/ais-cryptography-breakthroughs-present-a-danger-and-an-opportunity.html

This essay originally appeared in The Guardian . It’s been a crazy week for cryptography and AI. For those who aren’t following the details, cryptography is the complex mathematics of modern secret codes. It’s what lets us do email, banking and other transactions knowing our messages won’t be intercepted in transit. Getting that math right underpins pretty much all of computer security, which affects every aspect of our digital lives. And the same AI systems that have been producing fundamental advances in mathematics have suddenly gotten really good at breaking cryptographic algorithms: cryptanalysis. They’ve done it at least twice in the last week...

---

## 9. Elizabeth Warren suggests jail time for AI executives who ‘put people at risk’
**Source:** AI (artificial intelligence) | The Guardian
**Category:** Legal
**Language:** EN
**Score:** 16
**Link:** https://www.theguardian.com/us-news/2026/dec/09/elizabeth-warren-ai-executives-jail-time

Democratic senator for Massachusetts issues warning against allowing tech companies to regulate themselves Executives who “set loose AI that puts people at risk” should face serious consequences including jail time “if someone gets hurt”, Elizabeth Warren has said. The Democratic senator for Massachusetts – poised to become chair of the Senate banking committee – issued a stark warning against allowing technology companies and executives to regulate themselves in a speech on Wednesday. Continue reading...

---

## 10. Forget the hyperbole. Here's what Anthropic's encryption paper really means.
**Source:** Biz & IT - Ars Technica
**Category:** Security
**Language:** EN
**Score:** 14
**Link:** https://arstechnica.com/security/2026/12/forget-the-hyperbole-heres-what-anthropics-encryption-paper-really-means/

New algorithm is wildly impractical. Here's why it matters anyway.

---
