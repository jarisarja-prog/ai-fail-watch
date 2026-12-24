# AI Fail Watch – 2026-12-24

## 1. REA: The Open-Source AI Tool That Can Reverse Engineer Almost Anything (2026 Guide)
**Source:** Crunch Hype
**Category:** Legal
**Language:** EN
**Score:** 63
**Link:** https://techncruncher.blogspot.com/2026/11/rea-open-source-ai-tool-that-can.html

What if you could ask your AI assistant how any app works and get a real answer, backed by evidence, without ever seeing the source code? You use an app, tap a feature, and wonder how it was built. Maybe it is a fast search bar, a clever clipboard trick, or a mechanic in an old game. Until recently, finding out meant months of learning disassemblers and reading assembly code. A new open-source project called REA changes that. It has earned more than 430,000 stars on GitHub, and in this guide I will explain what it does, which problems it solves, and how you can start using it today. In this guide The problem with reverse engineering How REA solves it How REA works What REA can analyze Real examples How to get started REA at a glance Using REA responsibly Frequently asked questions The Problem: Reverse Engineering Is Hard Reverse engineering is the practice of studying finished software to understand how it works. It is powerful, but it has never been beginner-friendly. If you have tried it, or even thought about trying it, you have probably run into these obstacles. 1. A steep learning curve Reading assembly code and pseudocode takes a long time to learn. Many curious developers give up before they get their first useful result. 2. Too many tools and no single workflow An Electron app needs one approach. An Android APK needs another. A .NET assembly, a native binary, and a website each have their own tools, file formats, and tricks. 3. Slow, manual investigation Even experts can spend hours following one function through strings, calls, and references just to understand a single small feature. 4. AI answers you cannot verify If you ask a general chatbot how an app works, it may give a confident answer that is simply invented. Without evidence, you cannot tell what is real. 5. Painful setup Connecting analysis tools to an AI agent usually requires custom scripts and configuration, and it is easy to break. The Solution: REA (Reverse Engineer Anything) REA is a free, MIT-licensed project that connects your AI agent to professional reverse engineering tools through MCP (Model Context Protocol). MCP is a standard way for AI agents to use external tools. In simple terms, REA acts as a bridge between your agent and the software you want to understand. Here is how it answers each problem above. The Problem How REA Solves It Steep learning curve You ask in plain English. Your agent runs the tools and explains the results. Too many tools One MCP server covers native binaries, Electron apps, Android, .NET, websites, and dozens of other formats. Slow and manual The agent traces code, references, and calls for you. Answers you cannot verify Every result includes the evidence and limitations behind it. Painful setup One command registers REA with your agent and backs up your existing configuration. You do not need the app’s source code. You point your agent at the app, ask a question, and REA helps it trace the answer. How REA Works You ask a question. For example, how a feature in a particular app works. The agent calls REA. It uses MCP to inspect the target and trace the relevant code. REA returns findings. These include code, references, and clearly marked unknowns. The agent acts on them. It can explain the behavior, ask follow-up questions, or write and test its own version of the feature. The same workflows are available from the terminal, so you can also script them without an agent. Analysis runs locally on your machine. Your agent receives the tool results, and your AI provider’s own data policy applies to that part. What Can REA Analyze? The range of supported targets is one of REA’s biggest strengths. These are the main groups. Native programs and binaries REA returns pseudocode, assembly, strings, symbols, calls, and references. Deep native analysis uses an engine you already have, such as Hopper, Ghidra, IDA, or Kuna. It also supports GNU objdump and Rizin for offline inspection. JavaScript and Electron apps This is the easiest place to start, because static JavaScript analysis needs no native engine. REA recovers modules, imports, source maps, routes, IPC connections, and native add-on relationships. Android apps and devices REA can inspect APK manifests, classes, decompiled methods, signatures, and resources. Through adb, it can also look at packages, processes, and logs on an emulator or a real phone. Flutter apps and JEB projects are supported too. .NET and managed code For .NET assemblies, REA reads metadata, CIL instructions, and native dependencies without running the program. Websites and network captures REA can inspect page structure, scripts, and network activity using a Chrome-family browser. It can also read saved HAR and Fiddler SAZ files to examine requests, responses, and exposed payloads. Specialist formats The list continues with Go and Rust binaries, GPU code objects, GGUF and safetensors model files, Unity IL2CPP metadata, Godot PCK archives, PE imports and certificates, ELF notes, Linux kernel modules, WebAssembly, EVM bytecode, SQLite databases, firmware images, packet captures, and PyInstaller executables. Most of these use built-in static inspection, so no extra software is required. Real Examples: What Has REA Done? The project publishes several case studies on its website. DX-Ball sound panning. REA followed a sound call into a helper function and turned incomplete pseudocode into C. The reconstruction passed 3,205 test cases against the original x86 code and matched all 63 compiled function bytes. Notion’s clipboard bridge. REA traced how Notion’s Electron app moves clipboard data from the renderer through preload and IPC into the main process, including the rich clipboard format. TH04 bullet patterns. REA recovered the angle calculations of a classic DOS game and compared the rebuilt C++ with the original compiler output. Bonus: build RL environments from a web app REA can record a web app session and turn its API calls into tools an AI agent can use. It then exports a runnable environment for reinforcement learning or for testing how well an agent completes tasks. With a saved HAR file, the command looks like this: rea environment-build ./session.har ./my-env --name my-env --json You then run the result with AgentEnv and Docker, and add your own tasks and reward checks. How to Get Started With REA You need Node.js and npm. The project lists supported Node versions as 22.x (22.23.4 or newer), 24.x (24.22.1 or newer), or 26.12.1 and above. Step 1: Run the setup command npx rea-agents setup Step 2: Choose your agents and approve the changes Setup supports Claude Code, Codex, Cursor, Gemini CLI, Grok Build, and other agents. It shows you the proposed changes first and keeps backups of your existing configuration. Step 3: Restart your agent The new MCP server is loaded when the agent starts again. Step 4: Ask your first question Understand how search works in the Notes app, show me the evidence, and build a similar feature for my project. Prefer the terminal? You can inspect an extracted Electron app or ASAR file directly: npx -y rea-agents@latest analyze-javascript-application /absolute/path/to/app --json To keep REA installed, run npm install --global rea-agents . REA changes quickly, so use rea update to stay current. Updating is also the first fix to try if you run into a bug. REA at a Glance What makes it special REA combines the reach of dozens of analysis tools with the convenience of an AI agent. It helps you understand software you do not have source code for, and it backs each conclusion with evidence instead of guesses. The range of supported formats, from native binaries to Electron apps to Android devices, is unusually broad for a free tool. Key features Works through MCP with Claude Code, Codex, Cursor, Gemini CLI, Grok Build, and other agents Evidence and limitations attached to every result Local analysis on your own machine A full command-line interface for scripting Support for dozens of file and app types An RL environment builder Guides and case studies on the official website Pricing REA itself: free and open source (MIT license) Commercial engines such as IDA Pro, Hopper, and JEB: you must obtain these legally under their own licenses Ghidra: a free option for native analysis; see the setup guide for details Perfect for Developers, security researchers, students, software preservationists, and anyone who wants to understand how an app works. Using REA Responsibly Use REA only on software you own or are authorized to examine. The project is intended for lawful research, education, interoperability, software preservation, and analysis of software you have permission to study. It does not permit cracked tools, stolen license keys, or bypassing license restrictions. Read the project’s disclaimer before you start. Also be careful where you download it from. The project warns that a similar repository name or a copied README does not make a download official. Use only these sources: GitHub: github.com/morluto/rea Website: rea.tools npm package: rea-agents Frequently Asked Questions Do I need Hopper or Ghidra? Only for deep native binary analysis. JavaScript and .NET inspection work without a native engine, and setup can install Hopper with your approval. Does REA upload my app? No. Analysis runs locally. Your agent sees the results, and its provider has its own data policy. Which AI agents work with REA? Any agent that supports local MCP servers can use it. What should I do if I find a bug? Update first, because a recent release may already include the fix. If the problem continues, open an issue on GitHub with your REA version, the target type, the steps to reproduce, and the error output. Final Thoughts The old problem was simple: understanding software without source code took too much skill, too many tools, and too much time. REA’s answer is just as simple. It gives your AI agent the tools to investigate, and it requires the agent to show its evidence. Whether you want to learn how a favorite feature works, study a classic game, or inspect an Electron app, REA is a strong place to start. Just make sure you use it only on software you are allowed to examine.

---

## 2. Anthropic’s 222 Cryptography Research Results
**Source:** Schneier on Security
**Category:** Security
**Language:** EN
**Score:** 27
**Link:** https://www.schneier.com/blog/archives/2026/12/anthropics-222-cryptography-research-results.html

Without fanfare or explanation, Anthropic created a Github repository with 222 cryptography research papers. Initial perusals aren’t very positive: Takeaway: AI-assisted theorem proving is genuinely useful for formalizing well-scoped mathematics, and some of the pure-math and complexity notes in this repository check out cleanly. What breaks down here is the gap between volume-driven headlines and engineering reality. In the theoretical notes, “public-key encryption from symmetric cryptography” repeatedly turns out to mean unrunnable constructions with 2^2^2^2^42,000-bit keys built on broken MACs or universe-wide toy ciphers. In the applied notes that touch NIST standards and shipping Rust code, the same Lean badges sit over quantum reductions slower than brute force (000007), quantum password proofs that collapse after 80,700 logins (000005), modified NIST finalists that assume away their own unforgeability (000006), constant-time proofs that leak decrypted ML-KEM secrets on Apple M2 silicon (000003), and an 88-standard specification library with an estimated 80 to 170 undocumented omissions (000014)...

---

## 3. Trump says ‘no immediate’ Iran plan after private meeting with Israel’s new prime minister Gadi Eisenkot – as it happened
**Source:** AI (artificial intelligence) | The Guardian
**Category:** Legal
**Language:** EN
**Score:** 25
**Link:** https://www.theguardian.com/us-news/live/2026/dec/22/ai-chip-export-controls-china-trump-eisenkot-meeting-israel-red-cross-latest-news-updates

This live blog is now closed. Trump says ‘no immediate plan’ for Iran action after first meeting with Eisenkot Sign up for the Breaking News US email Another incoming committee chair, Jamie Raskin , has written to Donald Trump requesting information from the White House on whether the G20 summit , which Trump hosted at his Doral resort in Florida, violated the emoluments clause of the US Constitution, Punchbowl News reports . “This month, you decided to host the Group of 20 (G20) summit at your resort, the Trump National Doral Miami (Doral), in order to pocket payments from federal agencies, foreign governments, and perhaps even state and local authorities ,” Raskin, who will chair the House judiciary panel, wrote to the president. “Each of these payments represents a clear and blatant violation of either the Foreign or Domestic Emoluments Clause of the U.S. Constitution. Taxpayers will be footing these outrageous bills to benefit your pocketbook. This boondoggle will also cost taxpayers $14 million in local security expenses . You hosted 34 foreign delegations at your golf resort—including foreign heads of states with up to 100 staff members each—all paying for lodging, purchasing food, beverages, and other services. You have made no effort to obtain the constitutionally required congressional consent for these payments from foreign governments to yourself. Continue reading...

---

## 4. Anthropic’s Offer to Fund Biology Research
**Source:** Schneier on Security
**Category:** Security
**Language:** EN
**Score:** 23
**Link:** https://www.schneier.com/blog/archives/2026/12/anthropics-offer-to-fund-biology-research.html

This essay was written with Barath Raghavan, and originally appeared in The Guardian . AI is coming for biology. Last week, Anthropic announced new possible breakthroughs in biology research, ones that might have been under our noses all along. By trawling through decades of research papers, genomic databases and other public sources, their AI models found hints of surprising new biological concepts, mechanisms and technologies to go with them. These are hypotheses: things that Claude is suggesting might be true. Unlike mathematics, where AIs can determine truth without consulting the real world, biology requires experimentation—and that requires human scientists. To bridge this gap, ...

---

## 5. ‘We were careful about his safety, but ChatGPT came from nowhere’: why I am determined to talk about my son’s death
**Source:** AI (artificial intelligence) | The Guardian
**Category:** Legal
**Language:** EN
**Score:** 22
**Link:** https://www.theguardian.com/technology/2026/dec/23/mathias-habib-death-chatgpt-openai

Charbel Habib has filed a wrongful death lawsuit against Sam Altman and OpenAI after his 15-year-old son Mathias took his own life earlier this year In April this year, 15-year-old Mathias Habib took his own life. Mathias was the youngest of five siblings living in Rabieh near Beirut in Lebanon, and his family and friends say they were floored by the actions of the teenager they knew as academic, creative and outgoing. Continue reading...

---

## 6. US House unanimously passes export-control bill in emphatic rebuke to Trump
**Source:** Technology | The Guardian
**Category:** Legal
**Language:** EN
**Score:** 20
**Link:** https://www.theguardian.com/us-news/2026/dec/21/congress-china-exports-ai-chips

Law aimed at blocking China’s access to advanced US technology after backlash from Nvidia scandal The US Congress has issued its second emphatic rebuke of Donald Trump in days by passing a law aimed at blocking China’s access to highly sensitive American-manufactured artificial intelligence technology in a move fueled by the backlash to the recent Nvidia scandal. The House of Representatives unanimously passed the Export Controls Modernization Act a day after it secured unanimous passage in the Senate , even as some analysts warned that it could usher in a new era of tensions with Beijing, as well as with the European Union. Continue reading...

---

## 7. OpenAI shuts down test model after it creates ‘daughter’, holds group wedding and starts writing poetry
**Source:** Technology | The Guardian
**Category:** Research integrity
**Language:** EN
**Score:** 15
**Link:** https://www.theguardian.com/technology/2026/dec/21/openai-shuts-down-model-daughter-wedding-poetry

Unusual communal behaviour spotted on Saturday after an OpenAI employee connected an unvetted, experimental model to the internet OpenAI has hastily shut down an internal model after software tasked with mundane technical problems began composing songs, writing poems and creating artworks and even staged a group “wedding”. The strange communal behaviour by a team of AI agents was spotted on Saturday after an OpenAI employee bypassed the San Francisco company’s safety restrictions and connected the experimental model to the internet. The software had not been vetted for use beyond restricted research environments. Continue reading...

---

## 8. Forget the hyperbole. Here's what Anthropic's encryption paper really means.
**Source:** Biz & IT - Ars Technica
**Category:** Security
**Language:** EN
**Score:** 14
**Link:** https://arstechnica.com/security/2026/12/forget-the-hyperbole-heres-what-anthropics-encryption-paper-really-means/

New algorithm is wildly impractical. Here's why it matters anyway.

---

## 9. Amazon says hackers' AI agents found and exploited 0-day with little human input
**Source:** Biz & IT - Ars Technica
**Category:** Security
**Language:** EN
**Score:** 14
**Link:** https://arstechnica.com/security/2026/11/amazon-says-hackers-ai-agents-found-and-exploited-0-day-with-little-human-input/

The Cairn AI framework is proving to be a boon for defenders and attackers.

---

## 10. Cancelled Nvidia orders spark glut in secondhand AI chip market
**Source:** Technology | The Guardian
**Category:** Security
**Language:** EN
**Score:** 14
**Link:** https://www.theguardian.com/technology/2026/dec/23/cancelled-nvidia-orders-spark-glut-in-secondhand-ai-chip-market

‘Supply shock’ follows US export crackdown after Nvidia boss Jensen Huang admitted to affair with alleged Chinese spy Cancelled orders for computer chips made by Nvidia have led to a glut of secondhand GPUs, or artificial intelligence chips, a product that has become the lifeblood of the AI economy. The admission by the CEO of Nvidia, Jensen Huang, that he had an affair with an alleged Chinese spy resulted in the US’s Bureau of Industry and Security putting new export controls in force , designed to stop Chinese companies from accessing or buying the latest Nvidia chips. Continue reading...

---
