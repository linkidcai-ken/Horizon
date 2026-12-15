---
layout: default
title: "Horizon Summary: 2026-12-15 (EN)"
date: 2026-12-15
lang: en
---

> From 12 items, 12 important content pieces were selected

---

1. [OpenAI Launches Skydive, a Hands-Free Voice Interface for Computers](#item-1) ⭐️ 9.0/10
2. [GPT-6.3 Astra Excels at Video Creation and 3D Modeling](#item-2) ⭐️ 8.0/10
3. [Oxide's RFD 0801 Argues Against LLM-Written Code Comments](#item-3) ⭐️ 8.0/10
4. [Principles of Loop Engineering: Feedback Loops for Software and AI Agents](#item-4) ⭐️ 7.0/10
5. [MacBook motion sensor can read keystrokes, raising privacy concerns](#item-5) ⭐️ 7.0/10
6. [Kill Your Darlings: Abandon Traditional Network Edge for Zero Trust](#item-6) ⭐️ 7.0/10
7. [Ethan Marcotte Criticizes Figma's Unwanted AI Features](#item-7) ⭐️ 7.0/10
8. [Google Launches Proactive Gemini Agent for Consumers](#item-8) ⭐️ 7.0/10
9. [France's Treasury Directorate Hit by Unauthorized Intrusion](#item-9) ⭐️ 7.0/10
10. [Sarah Drasner: AI Lowers WASM Friction, Raises Sandbox Demand](#item-10) ⭐️ 6.0/10
11. [Datasette adds UI for extracting columns into foreign-key tables](#item-11) ⭐️ 5.0/10
12. [sqlite-utils 4.4 adds before_swap callback for table transforms](#item-12) ⭐️ 4.0/10

---

<a id="item-1"></a>
## [OpenAI Launches Skydive, a Hands-Free Voice Interface for Computers](https://openai.com/index/meet-skydive/) ⭐️ 9.0/10

OpenAI introduced Skydive, a new interface built into the Mac version of ChatGPT that lets users control their computer by speaking or typing while the model continuously sees the screen and acts in real time. OpenAI claims the system responds over 10× faster than its existing computer-use capabilities, with Axios reporting a figure of at least 17 times faster. Skydive combines two previously separate capabilities—AI computer use and voice interaction—at low latency, potentially shifting how people interact with their machines away from keyboard and mouse. The announcement drew enormous community engagement (over 1,500 points and 1,300 comments), signaling broad interest in whether voice-first computing can become a mainstream paradigm. Skydive streams a live video feed of the entire desktop to the model so it can see the screen continuously, including while actions are running, and the user's voice is sent directly into the model as a stream of audio tokens. OpenAI states that images, videos, and audio from the Skydive app are never stored or retained, though some commenters remain skeptical about sending sensitive data through a live stream.

hackernews · amima · Dec 14, 19:02 · [Discussion](https://news.ycombinator.com/item?id=50895017)

**Background**: AI 'computer use' refers to models that can see a screen and take actions such as clicking and typing on a user's behalf, a capability OpenAI already offers in ChatGPT. Voice assistants have traditionally relied on wake words and short commands, so Skydive's novelty lies in merging continuous screen perception with continuous spoken input. The comparison to the film Her, where characters interact with an AI entirely by voice, became a recurring reference point in the discussion.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive | OpenAI</a></li>
<li><a href="https://www.axios.com/2026/12/14/openai-skydive-speech-computing">OpenAI 's Skydive could transform how we use computers</a></li>
<li><a href="https://techcrunch.com/2026/12/14/openais-skydive-offers-high-speed-voice-controlled-computer-use/">OpenAI 's Skydive offers high-speed voice -controlled computer use</a></li>

</ul>
</details>

**Discussion**: Commenters were divided: some compared the demo to the film Her and questioned whether voice is precise enough compared to a keyboard, while others raised deeper concerns about the cognitive and emotional experience of thinking aloud to an AI. Several noted that real creative work involves hesitation and exploration that the polished demo omits, and at least one commenter refused to stream passwords or credit card numbers to OpenAI.

**Tags**: `#OpenAI`, `#voice-interface`, `#human-computer-interaction`, `#AI-assistants`, `#product-launch`

---

<a id="item-2"></a>
## [GPT-6.3 Astra Excels at Video Creation and 3D Modeling](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) ⭐️ 8.0/10

A Hacker News discussion (786 points, 367 comments) highlights GPT-6.3 Astra's strong performance in video creation and 3D modeling, with users sharing benchmarks and cost comparisons against models like Claude Opus 5.5 and Fable 5.2. OpenAI's GPT-6.3 Astra, which ranks #1 on the Vals Index with a 1M-token context window, is being praised for generating complex 3D designs and animated videos at a fraction of previous token costs. This signals that frontier LLMs are becoming viable tools for professional 3D engineering and video production, potentially displacing specialized pipelines and reducing costs for creators. The discussion also highlights a shift toward treating code as cheap and disposable, where LLMs generate custom engines on demand rather than relying on pre-built software. Users report that Astra 6.3 outperforms Claude Opus 5.5 on 3D modeling for WW2 industrial designs while using only 20-30% of a $200/month token allowance, and that it generated a detailed 3D environment in about 3 hours. However, commenters note some errors a human would spot immediately and performance slowdowns in certain areas.

hackernews · bigwheels · Dec 15, 00:41 · [Discussion](https://news.ycombinator.com/item?id=50899404)

**Background**: GPT-6.3 Astra is OpenAI's latest model, positioned for professional engineering capabilities across mechanical engineering, electrical engineering, and simulation, and it can analyze speech, music, and background sounds directly from recordings. LLM-based video generation and text-to-3D modeling are emerging categories where models produce animations or 3D assets from prompts, traditionally handled by specialized tools like Meshy or Tripo. Benchmarks such as the Vals Index and Video-Bench are used to compare model quality across these tasks.

<details><summary>References</summary>
<ul>
<li><a href="https://llm-stats.com/benchmarks/category/video">Best LLM for Video Understanding - LLM Ranking</a></li>
<li><a href="https://www.meshy.ai/">AI 3 D Model Generator: Create 3 D from Text & Images | Meshy</a></li>
<li><a href="https://video-bench.github.io/">Video-Bench: Human-Aligned Video Generation Benchmark</a></li>

</ul>
</details>

**Discussion**: Commenters are largely enthusiastic, sharing concrete benchmarks: one user's car-crash simulation benchmark that Fable 5.2 had seemingly saturated was surpassed by Astra 6.3, and another reported Astra 6.3 as the clear winner for 3D WW2 designs at a fraction of Claude's token cost. A notable observation is that because code is now cheap and disposable, generating custom C++ animation engines has become a practical solution, while others noted impressive but imperfect 3D environments generated in hours.

**Tags**: `#AI`, `#3D modeling`, `#video generation`, `#LLM benchmarks`, `#Hacker News`

---

<a id="item-3"></a>
## [Oxide's RFD 0801 Argues Against LLM-Written Code Comments](https://rfd.shared.oxide.computer/rfd/0801) ⭐️ 8.0/10

Oxide Computer published RFD 0801, a policy document outlining its philosophy and process for technical review, which includes a notable argument against using LLMs to write code comments because writing prose forces self-review. This document contributes a substantive, well-argued engineering policy to the active debate on how AI/LLM-generated code should be reviewed, influencing teams that are rethinking code review practices in the AI era. Section 4.2 specifically argues that writing prose forces us to test our own thinking, and using an LLM to write code comments deprives developers of that self-review while also making code harder for others to review due to obvious LLM prose tells.

hackernews · steveklabnik · Dec 14, 19:25 · [Discussion](https://news.ycombinator.com/item?id=50895419)

**Background**: Oxide Computer uses Requests for Discussion (RFDs) as a core mechanism for documenting and debating architectural and design decisions, modeled after processes like the Golang proposal process and Rust RFCs. RFD 0801 is a public document that formalizes the company's approach to technical review, including how to handle AI-generated contributions.

<details><summary>References</summary>
<ul>
<li><a href="https://rfd.shared.oxide.computer/rfd/0801">RFD 801 Technical Review at Oxide | Oxide - rfd.shared.oxide ...</a></li>
<li><a href="https://rfd.shared.oxide.computer/">RFD | Oxide</a></li>
<li><a href="https://github.com/oxidecomputer/rfd-site">GitHub - oxidecomputer/rfd-site: Web frontend for browsing ...</a></li>

</ul>
</details>

**Discussion**: The Hacker News discussion (462 points, 152 comments) showed strong engagement, with commenters sharing similar company policies such as using Greptile or Claude to assess PR risk and requiring human review only for critical modules. Oxide co-founder Bryan Cantrill provided context, noting the RFD arose from internal tension and broader online discourse about reviewing code one hasn't seen.

**Tags**: `#code-review`, `#software-engineering`, `#LLM`, `#engineering-process`, `#Oxide`

---

<a id="item-4"></a>
## [Principles of Loop Engineering: Feedback Loops for Software and AI Agents](https://jonathannen.com/principles-of-loop-engineering/) ⭐️ 7.0/10

Jonathan Nen published an essay titled "Principles of Loop Engineering" that applies feedback-loop principles to software engineering and AI agent workflows. The piece sparked a 285-point, 169-comment Hacker News discussion debating test-driven development, formal verification, and whether elaborate agent harnesses remain necessary with frontier models. The essay connects classic control-theory feedback loops to modern AI-assisted development, offering a framework for how engineers can keep AI-generated code reliable. It matters because the debate reflects a broader industry shift: as frontier models improve at long-horizon tasks, the value of heavy agent scaffolding is being questioned. Commenters noted that feedback-driven development echoes manufacturing's Kaizen practices from the 1950s, and that TDD is only a first step that many developers still resist. One practitioner reported that with Opus 4.5, complex agent harnesses built over the past year can now be replaced by detailed instructions, while others suggested formal verification methods like Hoare logic as a backstop for AI-generated code.

hackernews · goatley · Dec 15, 11:35 · [Discussion](https://news.ycombinator.com/item?id=50903585)

**Background**: Feedback loops are a core concept in control theory and adaptive software engineering, where outputs are fed back to adjust behavior and maintain system properties. An agent harness (or scaffolding) is the software infrastructure around a large language model—tools, memory, execution environments, and guardrails—that turns model reasoning into reliable action. Formal verification uses mathematical methods to prove or disprove a system's correctness against a specification, and TDD is a development practice where tests are written before code to anchor behavior.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Agent_harness">Agent harness - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Formal_verification">Formal verification - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Feedback">Feedback - Wikipedia</a></li>

</ul>
</details>

**Discussion**: The discussion was substantive and divided: some argued that software engineering is rediscovering feedback loops long used in manufacturing, and that TDD remains essential for preventing regressions. Others questioned trusting AI agents at all and proposed formal verification as a backstop, while a prominent view held that frontier models are now inherently good at long-horizon tasks, making convoluted harnesses unnecessary. A recurring theme was that a software engineer's job is not just to write correct code but to prove it correct, regardless of who writes it.

**Tags**: `#software-engineering`, `#feedback-loops`, `#AI-agents`, `#TDD`, `#formal-verification`

---

<a id="item-5"></a>
## [MacBook motion sensor can read keystrokes, raising privacy concerns](https://github.com/ds-kimi/keytremor) ⭐️ 7.0/10

A GitHub project called keytremor demonstrates that the built-in accelerometer and gyroscope in Apple Silicon MacBooks can be used to infer keystrokes from the tiny vibrations each keypress produces. The project shows that any app with access to motion data could potentially act as a keylogger without special permissions. This side-channel attack highlights a gap in macOS privacy controls, as motion sensor access is not gated by a user-facing permission prompt, potentially allowing malicious apps to silently capture sensitive input. It affects all Apple Silicon MacBook users and raises broader questions about sensor permissions across modern devices. The attack relies on the fact that every keystroke shakes the laptop slightly, and Apple Silicon MacBooks include an IMU (accelerometer and gyroscope) that any app can access without explicit permission. macOS does not provide a GUI toggle for motion-sensor permissions, though access can be restricted via Terminal using the tccutil command.

hackernews · daRealDodo · Dec 14, 20:43 · [Discussion](https://news.ycombinator.com/item?id=50896804)

**Background**: Motion sensors like accelerometers and gyroscopes are common in smartphones and tablets, where they enable features like screen rotation and step counting. Similar side-channel attacks have been demonstrated on phones and smartwatches, using accelerometer data to infer keystrokes or PINs. Apple Silicon MacBooks are among the few laptops that include such sensors, which are typically used for features like display orientation and hinge angle detection.

<details><summary>References</summary>
<ul>
<li><a href="https://www.hawkdive.com/macbook-motion-sensor-keystroke-privacy-fixes/">MacBook Motion Sensor Keystroke Privacy Risk: Fixes ...</a></li>
<li><a href="https://developer.apple.com/documentation/bundleresources/information-property-list/nsmotionusagedescription">NSMotionUsageDescription | Apple Developer Documentation</a></li>

</ul>
</details>

**Discussion**: Commenters noted that MacBook sensors enable many unexpected capabilities and questioned why sensor access lacks permission prompts, though some argued other keylogging methods already exist. Others pointed out that microphones can achieve similar keystroke inference, and discussed whether other laptops include IMUs like MacBooks.

**Tags**: `#security`, `#side-channel`, `#macOS`, `#hardware-sensors`, `#privacy`

---

<a id="item-6"></a>
## [Kill Your Darlings: Abandon Traditional Network Edge for Zero Trust](https://taggart-tech.com/edge/) ⭐️ 7.0/10

A blog post argues that traditional network edge security should be abandoned in favor of VPN-based zero-trust architectures, sparking a Hacker News discussion with 177 points and 87 comments. The debate highlights a broader industry shift toward zero-trust network access (ZTNA) and challenges security teams to rethink perimeter-based defenses, while also exposing under-addressed risks in industrial OT environments. Commenters noted that the article is simplistic compared to the 12-year-old Zero Trust paper, and that WireGuard natively lacks OIDC-based identity features that Tailscale provides, raising tradeoffs around central trust nodes and enrollment.

hackernews · renehsz · Dec 15, 01:44 · [Discussion](https://news.ycombinator.com/item?id=50899866)

**Background**: Zero trust is a security model that assumes no implicit trust based on network location and instead verifies every access request. WireGuard is a modern, high-performance VPN protocol, while Tailscale builds a mesh VPN on top of WireGuard with added identity and access controls. Traditional network edge security relies on perimeter defenses like firewalls and VPN concentrators to separate trusted internal networks from untrusted external ones.

<details><summary>References</summary>
<ul>
<li><a href="https://tailscale.com/compare/wireguard">WireGuard ® vs . Tailscale | Which is Better for You?</a></li>
<li><a href="https://www.cisco.com/site/us/en/learn/topics/security/what-is-zero-trust-network-access-ztna.html">What is Zero Trust Network Access (ZTNA)? - Cisco</a></li>
<li><a href="https://www.manufacturing.net/iot/blog/22327504/the-four-security-challenges-manufacturing-has-to-overcome">The Four Security Challenges Manufacturing Has... | Manufacturing.net</a></li>

</ul>
</details>

**Discussion**: Commenters critiqued the article's simplicity relative to the Zero Trust paper, debated WireGuard versus Tailscale tradeoffs, raised concerns about insecure industrial OT edge systems with no upgrade budget, and speculated that AI agents will handle much internal security work by 2027.

**Tags**: `#network-security`, `#zero-trust`, `#wireguard`, `#vpn`, `#security-architecture`

---

<a id="item-7"></a>
## [Ethan Marcotte Criticizes Figma's Unwanted AI Features](https://ethanmarcotte.com/wrote/no-home/) ⭐️ 7.0/10

Ethan Marcotte published an essay titled "No home" criticizing Figma for shipping unwanted AI features and surveillance-like behavior, which sparked a Hacker News discussion with 504 points and 200 comments. The essay highlights how product management culture and engagement metrics can lead to user-hostile design and feature creep, affecting designers and users of widely used tools like Figma. The critique focuses on Figma's AI features, with commenters pointing to a blue microphone icon and a pop-up on the canvas as examples of surveillance-like behavior; the essay also questions whether internal objections were raised.

hackernews · mikhael · Dec 14, 18:15 · [Discussion](https://news.ycombinator.com/item?id=50894248)

**Background**: Figma is a collaborative interface design tool that recently launched a suite of AI features. Ethan Marcotte is a veteran web designer known for coining the term "responsive design" and for writing about design ethics and labor. Dark patterns refer to user interface designs that trick or manipulate users into actions that benefit the company.

<details><summary>References</summary>
<ul>
<li><a href="https://ethanmarcotte.com/wrote/generative/">Generative. — Ethan Marcotte</a></li>
<li><a href="https://www.good.box/horizon/2026-12-15-4">Ethan Marcotte 批评监控式 AI 产品功能 · goodBOX</a></li>
<li><a href="https://uxforai.com/p/ai-for-ux-figma-and-the-gods-of-hammers">AI for UX: Figma and the Gods of Hammers</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed with the critique, blaming the professionalization of product management and its focus on engagement and growth metrics for forcing unwanted features on users. Some shared similar experiences with other products, such as Patreon and iOS Music, and called for greater organizational accountability.

**Tags**: `#product-design`, `#ai-ethics`, `#dark-patterns`, `#figma`, `#tech-culture`

---

<a id="item-8"></a>
## [Google Launches Proactive Gemini Agent for Consumers](https://gemini.google/overview/agent/) ⭐️ 7.0/10

Google launched Gemini Agent, a proactive consumer AI assistant that surfaces relevant information without being prompted, initially available free to users 18 and older with personal Google accounts in the US, Canada, Australia, and South Korea across mobile, web, and desktop. This marks a notable product milestone in the shift from reactive chatbots to proactive AI agents that take initiative on their own, and Google is bringing it to mass-market consumers first rather than enterprise Workspace users. The rollout is limited to four countries and personal Google accounts, and Google has not mentioned any third-party integrations or support for the Model Context Protocol (MCP), an open standard for connecting AI applications to external data sources and tools.

hackernews · asdfologist · Dec 14, 17:12 · [Discussion](https://news.ycombinator.com/item?id=50893169)

**Background**: Proactive AI agents are autonomous workflows that run on schedules, events, or signals and take initiative without a user prompt, completing tasks such as briefings, alerts, and follow-up suggestions. MCP is an open-source standard introduced by Anthropic for connecting AI applications to external systems like databases, search engines, and tools, replacing fragmented integrations with a single protocol.

<details><summary>References</summary>
<ul>
<li><a href="https://modelcontextprotocol.io/">What is the Model Context Protocol ( MCP )? - Model Context Protocol</a></li>
<li><a href="https://www.anthropic.com/news/model-context-protocol">Introducing the Model Context Protocol \ Anthropic</a></li>
<li><a href="https://www.teamazing.com/blog/proactive-ai-agents-guide/">Proactive AI Agents: The 2026 Guide | teamazing</a></li>

</ul>
</details>

**Discussion**: Commenters were impressed by how well the agent anticipates their interests, with one noting it surfaced a nearby shop selling produce they had previously complained about not finding. Others criticized the limited regional rollout, the unusual consumer-first strategy over Workspace, the lack of third-party integrations or MCP support, and general confusion about how consumers can sign up or upgrade.

**Tags**: `#AI agents`, `#Google Gemini`, `#product launch`, `#consumer AI`, `#MCP`

---

<a id="item-9"></a>
## [France's Treasury Directorate Hit by Unauthorized Intrusion](https://presse.economie.gouv.fr/acces-illegitime-au-systeme-dinformation-de-la-direction-generale-du-tresor/) ⭐️ 7.0/10

France's Ministry of Economy and Finance disclosed that unauthorized actors accessed the information system of the Direction générale du Trésor (French Treasury Directorate), with some services proactively taken offline. Reports indicate the attackers exploited a recent critical Microsoft application-related vulnerability to gain entry. The breach of a core economic policy and sovereign debt management body raises concerns about the security of sensitive financial and policy data, and it could accelerate France's push to reduce reliance on non-European software vendors. It also highlights how quickly newly patched enterprise vulnerabilities are weaponized against government targets. The Direction générale du Trésor is a policy department that advises the government on economic and financial policy and manages sovereign debt via Agence France Trésor; it does not collect taxes, unlike the separate Direction générale des Finances publiques. The specific vulnerability has not been officially confirmed, though community speculation points to a recent .NET/IIS remote code execution flaw, and France's cybersecurity agency ANSSI is expected to be involved in the response.

hackernews · LelouBil · Dec 14, 21:12 · [Discussion](https://news.ycombinator.com/item?id=50897197)

**Background**: The Direction générale du Trésor is part of the French Ministry of Economy and Finance and produces economic forecasts, advises on national and international economic policy, and manages France's sovereign debt. It is often confused with the US Treasury or with France's tax-collecting public finance directorate, but its role is primarily analytical and policy-oriented. Government information systems in France are defended and coordinated by ANSSI, the national cybersecurity authority.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Direction_générale_du_Trésor">Direction générale du Trésor - Wikipedia</a></li>
<li><a href="https://globaltechlive.com/news/french-treasury-microsoft-flaw-cyberattack-2026-12-12">French Treasury Directorate Information System Targeted in ...</a></li>
<li><a href="https://cyber.gouv.fr/en/">France's Cybersecurity Agency — ANSSI</a></li>

</ul>
</details>

**Discussion**: Commenters clarified that the hacked agency is the French Treasury, a policy body that does not collect taxes, making theories about targeting taxpayers or Bitcoin holders less likely, though some noted France's history of crypto-related violent crime. Others debated vendor responsibility, suggesting the French government's push to reduce dependence on Microsoft may make it convenient to blame the vendor, while suspecting the root cause was a recently patched .NET/IIS RCE vulnerability.

**Tags**: `#cybersecurity`, `#government`, `#France`, `#data breach`, `#vulnerability`

---

<a id="item-10"></a>
## [Sarah Drasner: AI Lowers WASM Friction, Raises Sandbox Demand](https://simonwillison.net/2026/Dec/14/sarah-drasner/) ⭐️ 6.0/10

In a December 12, 2026 blog post titled "Recalculating How We Use WebAssembly," Sarah Drasner argues that AI now absorbs much of the toolchain and FFI/binding friction that previously kept teams from targeting WASM. She adds that AI is simultaneously creating a large new need for fast, portable sandboxes to run agent-generated code. The argument reframes WASM as newly practical for teams that dismissed it a couple of years ago, without requiring a Google-sized platform team. It is especially relevant to builders of plugin systems, edge compute, multi-client shared logic, and sandboxes for agent-generated code. The post is a short link-blog excerpt with no accompanying discussion, so its value is moderate rather than urgent. The core claim rests on two shifts: AI tooling handling binding and toolchain work, and agent-generated code driving demand for isolated execution environments.

rss · Simon Willison · Dec 14, 23:01

**Background**: WebAssembly (WASM) is a portable binary instruction format that runs in browsers and, increasingly, on servers and edge platforms as a sandboxed compute unit. FFI (foreign function interface) bindings and toolchain complexity have long been cited as barriers to adopting WASM outside the browser. AI agents that generate and execute code need fast, isolated sandboxes, a role WASM is well suited to fill.

<details><summary>References</summary>
<ul>
<li><a href="https://sarah.dev/blog/recalculating-how-we-use-webassembly/">Recalculating How We Use WebAssembly - sarah.dev</a></li>
<li><a href="https://developer.nvidia.com/blog/sandboxing-agentic-ai-workflows-with-webassembly/">Sandboxing Agentic AI Workflows with WebAssembly</a></li>
<li><a href="https://codeoxi.com/blog/webassembly-beyond-the-browser">WebAssembly in 2026: Wasm Beyond the Browser Guide — CodeOxi</a></li>

</ul>
</details>

**Tags**: `#webassembly`, `#sandboxing`, `#ai-agents`, `#edge-compute`, `#plugin-systems`

---

<a id="item-11"></a>
## [Datasette adds UI for extracting columns into foreign-key tables](https://simonwillison.net/2026/Dec/14/refactoring-tables/) ⭐️ 5.0/10

Simon Willison has landed an unreleased Datasette feature called "extract columns" (PR #3225) that provides a web UI for refactoring a denormalized table by moving one or more columns into a separate table linked by a foreign key. The feature is a UI layer over the existing sqlite-utils extract mechanism and was demonstrated as part of Datasette Advent Day 14. This makes database normalization accessible to Datasette users who prefer a point-and-click workflow over writing Python or CLI commands, supporting Willison's broader effort to evolve Datasette into a data-cleaning tool. It could lower the barrier for analysts and journalists cleaning messy SQLite datasets. The feature is not yet available in an alpha release, so users must wait for a future Datasette version to try it. It wraps the sqlite-utils extract mechanism, which already supports extracting columns into a separate table via both the Python API and the command-line tool.

rss · Simon Willison · Dec 14, 23:52

**Background**: Database normalization is the process of structuring a relational database to reduce redundancy and improve data integrity, often by moving repeated values into lookup tables linked by foreign keys. Denormalized tables, which duplicate data for convenience or performance, can be refactored into normalized form using tools like sqlite-utils extract. Datasette is an open-source tool for exploring and publishing SQLite databases, and sqlite-utils is its companion library for manipulating SQLite data.

<details><summary>References</summary>
<ul>
<li><a href="https://sqlite-utils.datasette.io/en/2.20/cli.html">sqlite - utils command-line tool — sqlite - utils 2.20 documentation</a></li>
<li><a href="https://simonwillison.net/2020/Sep/23/sqlite-utils-extract/">Refactoring databases with sqlite - utils extract</a></li>
<li><a href="https://en.wikipedia.org/wiki/Database_normalization">Database normalization - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#sqlite`, `#data-cleaning`, `#database-refactoring`, `#open-source`

---

<a id="item-12"></a>
## [sqlite-utils 4.4 adds before_swap callback for table transforms](https://simonwillison.net/2026/Dec/14/sqlite-utils/) ⭐️ 4.0/10

sqlite-utils 4.4 adds a `before_swap=` callback parameter to `table.transform()` and `table.extract()`, allowing users to inspect or modify the replacement table after rows are copied but before it replaces the original table (PR #1064). The feature was suggested by GPT-6.3 Astra to resolve an edge case in Datasette's column extraction implementation. This gives developers a hook into the critical window between data copying and the atomic table swap, which is useful for validating or fixing up data before the change becomes permanent. It is a small but practical addition for anyone building schema-migration tooling on top of sqlite-utils, including Datasette. The callback fires after rows have been copied into the replacement table but before the swap occurs, so any modifications made inside it are reflected in the final table. The release is a minor point version with no breaking changes noted, and the feature is documented in the Python API reference under "before_swap".

rss · Simon Willison · Dec 14, 22:41

**Background**: SQLite's ALTER TABLE support is limited, so tools like sqlite-utils implement schema changes by creating a new replacement table, copying rows into it, and then swapping it in place of the original. `table.transform()` applies complex schema transformations this way, while `table.extract()` moves columns into a separate lookup table and replaces them with a foreign key. Because the swap is the point of no return, a callback just before it lets callers verify or adjust the replacement table safely.

<details><summary>References</summary>
<ul>
<li><a href="https://sqlite-utils.datasette.io/en/stable/cli.html">sqlite - utils command-line tool - sqlite - utils</a></li>
<li><a href="https://github.com/simonw/sqlite-utils/releases">Releases · simonw/ sqlite - utils</a></li>
<li><a href="https://eztoolset.com/sqlite-alter-table-vs-table-rebuild-which-schema-changes-need-a-rebuild/">SQLite ALTER TABLE vs. Rebuild: When You Need One</a></li>

</ul>
</details>

**Tags**: `#sqlite-utils`, `#sqlite`, `#release`, `#python`, `#datasette`

---