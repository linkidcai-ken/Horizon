---
layout: default
title: "Horizon Summary: 2026-12-05 (EN)"
date: 2026-12-05
lang: en
---

> From 21 items, 18 important content pieces were selected

---

1. [Did AI Rediscover a Cryptographic Attack NSA Knew Since 2015?](#item-1) ⭐️ 8.0/10
2. [Anthropic Proposes Measuring Model Capabilities to Pace AI Frontier](#item-2) ⭐️ 8.0/10
3. [Noema Essay Warns of 'Intellectual Debt' from Generative AI](#item-3) ⭐️ 8.0/10
4. [Unconfirmed Rumor Claims ECC P-256 Broken, Sparked by NSA Post-Quantum Guidance](#item-4) ⭐️ 8.0/10
5. [Guide to Finding and Upgrading SSH and PGP Keys to Modern Curves](#item-5) ⭐️ 7.0/10
6. [Claude still vulnerable to old jailbreak exploits, IEEE Spectrum reports](#item-6) ⭐️ 7.0/10
7. [CleanYourTV: Remove Ads and Bloat from Android TV and Google TV](#item-7) ⭐️ 7.0/10
8. [Thunderbird transitions to Thunderbird Technologies Corporation](#item-8) ⭐️ 7.0/10
9. [Article Proposes Spectrum of AI-Assisted Coding Practices](#item-9) ⭐️ 7.0/10
10. [OS Design Ditches Threads for Actor Model](#item-10) ⭐️ 7.0/10
11. [Got PQC? Site and HN Discussion on Post-Quantum Migration](#item-11) ⭐️ 7.0/10
12. [Datasette Lite runs full Datasette Python app in the browser via WebAssembly](#item-12) ⭐️ 7.0/10
13. [OpenAI Dot Makes Unprompted Discovery, Sparking Debate on Proactive AI](#item-13) ⭐️ 6.0/10
14. [OpenVolCap: Open-Source Volumetric Capture with Raspberry Pi Cameras](#item-14) ⭐️ 6.0/10
15. [Simon Willison discusses Datasette and Python 3.11 on Talk Python podcast](#item-15) ⭐️ 5.0/10
16. [Humorous Quiz Site Identifies Your Trinitarian Heresy](#item-16) ⭐️ 4.0/10
17. [Truck crash destroys Oakland bookseller's rare occult collection](#item-17) ⭐️ 4.0/10
18. [uv 0.13.13 adds WASM target triples and preview proxy-index features](#item-18) ⭐️ 3.0/10

---

<a id="item-1"></a>
## [Did AI Rediscover a Cryptographic Attack NSA Knew Since 2015?](https://an.dywa.ng/ecc.html) ⭐️ 8.0/10

An article on an.dywa.ng explores whether recent AI-driven cryptanalysis independently rediscovered an attack on elliptic curve cryptography that the NSA may have known about since 2015, when the agency warned of 'recent discoveries' affecting ECC. The piece sparked a large Hacker News discussion (795 points, 560 comments) featuring expert commentary from Alfred Menezes and speculation about NSA capabilities and China's SM2 standard. If AI can independently rediscover or accelerate cryptanalytic attacks, it could reshape how quickly weaknesses in widely deployed elliptic curve systems are found, affecting everything from TLS and messaging apps to cryptocurrencies like Bitcoin and Ethereum that rely on ECC. The discussion also raises questions about government advance knowledge and the urgency of transitioning to post-quantum cryptography. The article remains speculative rather than a confirmed breakthrough; commenters cite Alfred Menezes' plausible supposition that the NSA may have an algorithm breaking elliptic curves with effort proportional to (2^N)^(1/3), which would leave 256-bit curves vulnerable to rich nations while 384-bit curves stay safe. Others note that China's SM2 standard (GB/T 32918.3-2016) uses secp256r1 with unexplained twist parameters and lacks higher-security curve equivalents.

hackernews · cbeuw · Dec 4, 16:00 · [Discussion](https://news.ycombinator.com/item?id=50762585)

**Background**: Elliptic curve cryptography (ECC) is a public-key approach based on the algebraic structure of elliptic curves over finite fields, widely used because it offers strong security with small key sizes. In 2015 the NSA issued an unusual warning about 'recent discoveries that impact the security of some cryptographic systems currently in use,' specifically naming ECC, which fueled speculation that the agency had found a secret weakness. The news connects to broader industry moves toward post-quantum cryptography, as agencies advise accelerating migration away from classical public-key systems.

<details><summary>References</summary>
<ul>
<li><a href="https://an.dywa.ng/ecc.html">Did AI rediscover a cryptographic attack NSA had known since 2015?</a></li>
<li><a href="https://news.ycombinator.com/item?id=50762585">Did AI rediscover a cryptographic attack NSA had known since 2015 ?</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic - curve cryptography - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters are largely skeptical of the claim, with one arguing that the NSA's security tiers (AES-128/P256 for secret, one step up for top secret) look like a natural industry-following approach rather than evidence of a hidden break. Others highlight Menezes' (2^N)^(1/3) hypothesis and note the curious timing and parameters of China's SM2 standard, while some share anecdotes about NSA involvement in past cryptographic standards like DES.

**Tags**: `#cryptography`, `#AI`, `#elliptic curves`, `#NSA`, `#security`

---

<a id="item-2"></a>
## [Anthropic Proposes Measuring Model Capabilities to Pace AI Frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) ⭐️ 8.0/10

Anthropic published a research post proposing that model capabilities be measured to pace the AI frontier, sharing internal compute data and responding to OpenAI's perplexity-based standard. The post reveals that most Claude models released this year were trained with less than 1e26 FLOPs, often considerably less. This is a significant industry development because it signals that two leading AI labs (Anthropic and OpenAI) plus Microsoft AI are converging on shared metrics for measuring model capabilities, which could become a de facto 'speed limit' for frontier AI development. Such standards could inform regulation and help keep competition alive while addressing safety concerns. Anthropic notes that public discussions have typically over-estimated training compute for its models, and that increases in AI R&D productivity might even make it possible for model developers to achieve more with less compute. The proposal is framed as a full response to OpenAI's earlier suggestion to use pretraining loss (perplexity) as a measure of general intelligence.

hackernews · georgehill · Dec 4, 19:32 · [Discussion](https://news.ycombinator.com/item?id=50765700)

**Background**: Perplexity, or pretraining loss, measures how well a language model predicts text and has been proposed by OpenAI's chief scientist Jakub Pachocki as a central metric for tracking frontier model intelligence. The concept of 'pacing the frontier' refers to deliberately slowing down or coordinating the pace of AI capability advances, a idea supported by over 1,100 employees from major AI labs in a July 28 letter. Regulatory contexts include the EU AI Act and California's SB 53, which require safety evaluations and reporting for frontier models.

<details><summary>References</summary>
<ul>
<li><a href="https://www.lesswrong.com/posts/63Jz9KEikesjYXqjS/openai-shares-perplexity-as-measure-of-intelligence">OpenAI Shares Perplexity As Measure of Intelligence — LessWrong</a></li>
<li><a href="https://www.pacingthefrontier.com/">Pacing the Frontier</a></li>
<li><a href="https://www.linkedin.com/news/story/anthropic-openai-push-for-limits-on-frontier-models-7834292/">Anthropic, OpenAI push for 'limits' on frontier models | LinkedIn</a></li>

</ul>
</details>

**Discussion**: Commenters generally welcomed Anthropic's transparency in sharing internal data, with some calling for regulation to make such disclosures mandatory to preserve competition. However, others questioned the underlying assumption, suggesting that as AI-generated data increasingly enters training sets, perplexity may become a less meaningful measure of capability.

**Tags**: `#AI safety`, `#model evaluation`, `#AI governance`, `#Anthropic`, `#frontier models`

---

<a id="item-3"></a>
## [Noema Essay Warns of 'Intellectual Debt' from Generative AI](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 8.0/10

A Noema magazine essay argues that reliance on generative AI creates 'intellectual debt'—a hidden cost where humans lose the expertise needed to understand and maintain AI-generated outputs. The piece extends the concept of technical debt to knowledge work, warning that as AI produces more of our culture, our ability to verify and sustain it erodes. This matters because it reframes AI adoption as a long-term trade-off: short-term productivity gains may come at the cost of deep expertise and system maintainability. It affects knowledge workers, educators, and organizations that increasingly delegate cognitive tasks to AI without accounting for future costs. The essay draws parallels to technical debt, where quick fixes optimize for the short term but hurt future adaptability, and notes that generative AI has made intellectual debt routine in knowledge work, extending beyond hospitals and credit bureaus to how culture is consumed and produced. It also references earlier warnings about intellectual debt and cognitive offloading, including MIT research on 'Your Brain on ChatGPT.'

hackernews · theanonymousone · Dec 4, 07:24 · [Discussion](https://news.ycombinator.com/item?id=50757517)

**Background**: Technical debt is a software engineering metaphor for the future costs incurred by taking shortcuts today, such as quick fixes or poor documentation, which compound over time. 'Intellectual debt' applies this idea to knowledge: when we rely on AI to generate answers or code without understanding them, we accumulate a deficit of expertise that must eventually be repaid. The essay, discussed widely on Hacker News, questions whether humans or AI agents will bear that cost.

<details><summary>References</summary>
<ul>
<li><a href="https://www.noemamag.com/intellectual-debt-after-generative-ai/">Intellectual Debt After Generative AI - noemamag.com</a></li>
<li><a href="https://en.wikipedia.org/wiki/Technical_debt">Technical debt - Wikipedia</a></li>
<li><a href="https://explainx.ai/blog/intellectual-debt-generative-ai-noema-zittrain-december-2026">Intellectual Debt After Generative AI: What Zittrain and ...</a></li>

</ul>
</details>

**Discussion**: Commenters largely praised the essay as one of the most insightful philosophy pieces on AI in years, with many sharing personal experiences of cognitive atrophy from relying on LLMs. Some raised counterpoints, such as whether AI agents themselves could repay the debt, while others compared the shift to the declining value of physical strength in the modern economy.

**Tags**: `#generative-ai`, `#intellectual-debt`, `#philosophy`, `#expertise`, `#hacker-news`

---

<a id="item-4"></a>
## [Unconfirmed Rumor Claims ECC P-256 Broken, Sparked by NSA Post-Quantum Guidance](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html) ⭐️ 8.0/10

A Hacker News discussion (313 points, 142 comments) is analyzing an unconfirmed rumor that the elliptic curve P-256 has been broken, which surfaced alongside NSA's December 2026 advisory urging an immediate transition to post-quantum cryptography (CNSA 2.0). Commenters are debating the rumor's plausibility, with one popular theory suggesting a new n^(1/3) algorithm for the elliptic curve discrete logarithm problem that would reduce P-256's security from 2^128 to about 2^85. If true, a break of P-256 would undermine a vast amount of deployed TLS, code-signing, and government infrastructure, and would force an urgent migration far sooner than the post-quantum timeline anticipated. Even as a rumor, it is accelerating pressure on organizations to adopt CNSA 2.0 and PQC algorithms. Commenters note that NSA's advisory explicitly excludes P-256 by referencing CNSA 1.0's long-standing exclusion of curves other than P-384/P-521, and that it also implicates X25519 and Ed25519; no official statement confirms any algorithmic breakthrough, and the rumored attack would still be nation-state-level, not accessible to ordinary attackers.

hackernews · arto · Dec 4, 21:25 · [Discussion](https://news.ycombinator.com/item?id=50767100)

**Background**: Elliptic curve cryptography (ECC) relies on the hardness of the elliptic curve discrete logarithm problem (ECDLP): given points P and Q = kP, it should be infeasible to recover k. P-256 is a NIST-standard curve widely used in TLS and ECDSA, offering roughly 128-bit security. CNSA 2.0 is the NSA's suite of post-quantum algorithms approved for national security systems, and its guidance recommends transitioning away from classical public-key cryptography.

<details><summary>References</summary>
<ul>
<li><a href="https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF">Immediate Actions to Push Toward Post - Quantum</a></li>
<li><a href="https://words.filippo.io/nsa-advisory/">What to Make of the NSA Advisory</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic-curve cryptography - Wikipedia</a></li>

</ul>
</details>

**Discussion**: The discussion is skeptical and analytical: some commenters criticize the vague leaking of unconfirmed rumors and call for explicit official statements, while others note that NSA's exclusion of P-256 merely reiterates CNSA 1.0 and does not itself prove a break. A widely shared theory posits a new n^(1/3) ECDLP algorithm reducing P-256 to ~2^85 security, but commenters agree such an attack would remain nation-state-level.

**Tags**: `#cryptography`, `#elliptic-curves`, `#post-quantum`, `#security`, `#NSA`

---

<a id="item-5"></a>
## [Guide to Finding and Upgrading SSH and PGP Keys to Modern Curves](https://sethmlarson.dev/how-to-find-and-upgrade-256-bit-curve-keys) ⭐️ 7.0/10

Seth Larson published a practical guide on locating existing SSH and PGP keys and migrating them to modern elliptic curves such as P-256, ED25519, and Curve25519. This guide helps security-conscious engineers adopt stronger cryptography, but migration involves tradeoffs like ssh-agent limitations and compatibility with legacy systems. The guide covers scanning for public keys and upgrading them, while community discussion highlights edge cases such as Secure Enclave's P-256-only support and JWT header size limits due to larger signatures.

hackernews · lumpa · Dec 4, 22:28 · [Discussion](https://news.ycombinator.com/item?id=50767789)

**Background**: SSH and PGP keys are used for secure authentication and encryption. Modern elliptic curve algorithms like ED25519 and Curve25519 offer strong security with smaller keys compared to RSA, but upgrading requires careful consideration of tooling and compatibility.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic-curve cryptography - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Curve25519">Curve 25519 - Wikipedia</a></li>
<li><a href="https://datatracker.ietf.org/doc/html/rfc8410">RFC 8410 - Algorithm Identifiers for Ed 25519 , Ed448, X25519, and...</a></li>

</ul>
</details>

**Discussion**: Commenters debated the necessity of upgrading from ED25519, noted ssh-agent's limited key listing, and raised concerns about compatibility with iOS Secure Enclave and JWT header size limits.

**Tags**: `#security`, `#ssh`, `#cryptography`, `#pgp`, `#key-management`

---

<a id="item-6"></a>
## [Claude still vulnerable to old jailbreak exploits, IEEE Spectrum reports](https://spectrum.ieee.org/anthropic-ipo-security) ⭐️ 7.0/10

An IEEE Spectrum article reports that Anthropic's Claude model remains susceptible to previously known jailbreak exploits, reigniting debate about the effectiveness of refusal training. The story sparked a Hacker News discussion with 319 points and 180 comments on the limits of current AI safety approaches. This highlights a persistent, unsolved problem in LLM safety: refusal training alone may never fully prevent harmful outputs, affecting how AI companies design security architectures and how users trust model safeguards. The discussion reflects growing skepticism that alignment via refusal training is sufficient, pushing toward defense-in-depth approaches. The article notes that Claude still falls for old jailbreak exploits, and commenters point out that open-weight uncensored models like Heretic-Uncensored are freely available and can produce similar harmful content on consumer hardware. Proposals include tiered filtering with a separate monitor model and security-by-design with approval mechanisms.

hackernews · speckx · Dec 4, 18:03 · [Discussion](https://news.ycombinator.com/item?id=50764475)

**Background**: Jailbreaking refers to techniques that bypass an LLM's safety mechanisms to elicit harmful or unethical content. Refusal training is a common alignment method where models are trained to decline inappropriate requests, but it can be brittle and may cause over-refusal of benign queries. Researchers are exploring alternative architectures, such as safety layers within models and external filtering systems, to complement refusal training.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/pdf/2410.15236">Jailbreaking and Mitigation of Vulnerabilities in Large Language Models</a></li>
<li><a href="https://arxiv.org/html/2408.17003v1">Safety Layers of Aligned Large Language Models: The Key to ...</a></li>

</ul>
</details>

**Discussion**: Commenters largely agree that refusal training is not a complete solution: some argue the problem is unsolvable given open-weight models, others propose tiered filtering or building security around the model assuming it will be fooled. A notable counterpoint is that Claude sometimes over-refuses mundane requests on ethical grounds, showing the trade-off between safety and usefulness.

**Tags**: `#LLM security`, `#jailbreak`, `#AI safety`, `#alignment`, `#Anthropic`

---

<a id="item-7"></a>
## [CleanYourTV: Remove Ads and Bloat from Android TV and Google TV](https://cleanyour.tv/) ⭐️ 7.0/10

CleanYourTV is a new tool that debloats Android TV and Google TV devices over Wi-Fi by disabling ad and telemetry packages and replacing the stock launcher with a clean, Apple TV-style launcher, all without root and with a one-line restore option. This matters because smart TV users are increasingly frustrated with ads and bloatware on their devices, and CleanYourTV offers a simple, reversible solution that improves privacy and performance without requiring technical expertise. The tool uses ADB over Wi-Fi to disable selected packages, does not uninstall anything, and includes a one-line restore command; it also provides model-specific profiles and firmware checks to avoid issues.

hackernews · kls0e · Dec 4, 15:44 · [Discussion](https://news.ycombinator.com/item?id=50762368)

**Background**: Android TV and Google TV are smart TV platforms that often come with pre-installed apps and services that display ads and collect telemetry. Debloating is the process of disabling or removing these unwanted components to improve performance and privacy, typically done using Android Debug Bridge (ADB) commands. CleanYourTV simplifies this process by automating the steps and providing a user-friendly interface.

<details><summary>References</summary>
<ul>
<li><a href="https://cleanyour.tv/">CleanYourTV : remove ads and bloat from Android TV and Google TV</a></li>
<li><a href="https://github.com/Gathin23/cleanyourtv">GitHub - Gathin23/ cleanyourtv : Debloat any Android or Google TV ...</a></li>
<li><a href="https://www.wikiprompt.org/android-tv-debloat-and-control-via-adb">Android TV debloat and control via ADB | Wikiprompt</a></li>

</ul>
</details>

**Discussion**: Commenters discussed using AI agents like Claude to assist with setup, with some warning about potential bans but noting that regular ADB commands are safe; others shared alternative tools for WebOS and highlighted existing solutions like Flauncher and SmartTube, while one pointed out that Android TV's 'Apps only mode' can achieve similar results.

**Tags**: `#android-tv`, `#debloating`, `#privacy`, `#adb`, `#smart-tv`

---

<a id="item-8"></a>
## [Thunderbird transitions to Thunderbird Technologies Corporation](https://blog.thunderbird.net/2026/12/our-next-chapter-thunderbird-technologies-corporation/) ⭐️ 7.0/10

Thunderbird announced its transition into a corporation called Thunderbird Technologies Corporation, marking a significant organizational change for the open-source email client. The announcement sparked community discussion about the future direction of Thunderbird and its new services. This organizational shift could affect the development, funding, and product strategy of Thunderbird, a widely-used open-source email client. It may lead to new services like Thundermail while raising concerns about bloatware and privacy among users. Thunderbird is currently operated by MZLA Technologies Corporation, a subsidiary of the Mozilla Foundation, and the new corporation may further formalize its commercial activities. The announcement comes as Thunderbird expands to Android via a fork of K-9 Mail and develops the Thundermail email service.

hackernews · abraham · Dec 4, 18:12 · [Discussion](https://news.ycombinator.com/item?id=50764602)

**Background**: Thunderbird is a free, open-source email client managed by the Thunderbird Council and operated by MZLA Technologies Corporation, a subsidiary of the Mozilla Foundation. It is known for its privacy focus and customization options, and has recently expanded to Android through a fork of K-9 Mail. The move to a corporation reflects a trend among open-source projects to establish commercial entities for sustainability.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Thunderbird_mail_client">Thunderbird mail client</a></li>
<li><a href="https://www.thunderbird.net/en-US/about/">Who We Are — Thunderbird</a></li>

</ul>
</details>

**Discussion**: Community comments show mixed feelings: some users appreciate Thunderbird's functionality but criticize its outdated interface and high RAM usage, while others worry about bloatware and unwanted email services. There is also optimism about Thundermail and its potential to compete with Gmail, but concerns about the Android app being a soft fork of K-9 Mail.

**Tags**: `#Thunderbird`, `#open-source`, `#email`, `#corporation`, `#community-discussion`

---

<a id="item-9"></a>
## [Article Proposes Spectrum of AI-Assisted Coding Practices](https://dmitryfrank.com/articles/ai_for_coding_in_2026) ⭐️ 7.0/10

Dmitry Frank's article introduces a spectrum of AI-assisted coding practices ranging from 'vibezero' (full manual review) to 'vibefull' (complete reliance on AI), and the Hacker News discussion explores real-world tradeoffs and evolving norms. This framework helps developers and teams articulate their approach to AI coding agents, fostering discussions about code quality, review practices, and organizational pressures in an era of rapid AI adoption. The spectrum includes intermediate levels like 'vibetyping' (constant refactoring and checking) and 'vibejunior' (less frequent review), with community members suggesting additional levels like 'vibe search' for agentic research without direct code use.

hackernews · dimonomid · Dec 4, 16:33 · [Discussion](https://news.ycombinator.com/item?id=50763084)

**Background**: Vibe coding is a term coined to describe AI-assisted programming where developers describe tasks in natural language and LLMs generate code, often with minimal manual review. As AI coding agents become more capable, developers are experimenting with different levels of oversight, balancing productivity gains against code quality and maintainability concerns.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Vibe_coding">Vibe coding - Wikipedia</a></li>
<li><a href="https://simonwillison.net/2025/Mar/19/vibe-coding/">Not all AI - assisted programming is vibe coding (but vibe coding ...)</a></li>

</ul>
</details>

**Discussion**: Commenters shared diverse experiences: some moved from strict review to more relaxed approaches (vibejunior+vibefull) after realizing productivity gains, while others noted organizational pressure to deliver quickly (vibefull) despite concerns about understanding code. One commenter proposed an additional 'vibe search' level for using agents for research without direct code generation.

**Tags**: `#AI coding`, `#LLM agents`, `#software engineering`, `#developer productivity`, `#code review`

---

<a id="item-10"></a>
## [OS Design Ditches Threads for Actor Model](https://www.timdbg.com/posts/dbgos-actor-model/) ⭐️ 7.0/10

A blog post on timdbg.com explores the design of an operating system that eliminates traditional threads in favor of the Actor Model, sparking a substantive Hacker News discussion. This approach could fundamentally change how concurrency is handled in OS design, potentially simplifying synchronization and improving scalability, and it affects developers and researchers interested in alternative concurrency models. The article likely details how actors communicate via message passing without shared state, but community members note tradeoffs such as the need for remote procedure calls and potential blocking issues, as well as the possibility of using linear types for efficient message passing.

hackernews · ingve · Dec 4, 09:34 · [Discussion](https://news.ycombinator.com/item?id=50758542)

**Background**: The Actor Model is a mathematical model of concurrent computation where 'actors' are the universal primitives, communicating only through asynchronous messages. Traditional operating systems use threads with shared memory and locks, which can lead to complexity and bugs. This post explores building an OS where actors replace threads entirely.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Actor_model">Actor model - Wikipedia</a></li>
<li><a href="https://stackoverflow.com/questions/3583137/how-does-actors-work-compared-to-threads">multithreading - How does Actors work compared to threads ...</a></li>

</ul>
</details>

**Discussion**: Commenters provided historical context, noting that COBOL programs in the 1970s used queues in a similar way. Some expressed skepticism about non-blocking claims, pointing out that actor systems often introduce RPC and other tradeoffs. Others recommended foundational talks and suggested extending the model with linear types for ownership transfer.

**Tags**: `#actor-model`, `#operating-systems`, `#concurrency`, `#threads`, `#hackernews`

---

<a id="item-11"></a>
## [Got PQC? Site and HN Discussion on Post-Quantum Migration](https://www.gotpqc.com/) ⭐️ 7.0/10

A new website, gotpqc.com, launched to help users check and migrate to post-quantum cryptography, sparking a Hacker News discussion with 310 points and 157 comments. As quantum computing advances, the need to transition from vulnerable classical algorithms like ECC and RSA to quantum-resistant ones becomes urgent, affecting web services, IoT devices, and critical infrastructure worldwide. The discussion highlighted practical challenges, such as IoT devices with limited hardware accelerators and tiny CPUs, and the role of Let's Encrypt in driving adoption; tools like Qualys SSL Labs and Firefox's developer tools can check for PQC support.

hackernews · owenthejumper · Dec 4, 11:50 · [Discussion](https://news.ycombinator.com/item?id=50759568)

**Background**: Post-quantum cryptography (PQC) refers to algorithms designed to be secure against attacks from quantum computers. NIST has been standardizing PQC algorithms since 2016, with the first selections announced in 2022. Migration involves replacing widely used public-key algorithms like RSA and ECC, which quantum computers could break, with PQC alternatives.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Post-Quantum_Cryptography_Standardization">Post-Quantum Cryptography Standardization</a></li>
<li><a href="https://www.gsma.com/solutions-and-impact/technologies/security/wp-content/uploads/2025/02/Post-Quantum-Cryptography-Executice-Summary-Feb-2025-1.pdf">Post Quantum Cryptography in IoT - gsma.com</a></li>

</ul>
</details>

**Discussion**: Commenters expressed concerns about the practicality of PQC migration for IoT devices and debated whether the current push is premature or mischaracterized, with some suggesting it's an ECC-specific issue rather than a general quantum threat. Others shared tools for checking PQC readiness, such as SSL Labs and browser developer tools.

**Tags**: `#post-quantum cryptography`, `#security`, `#web`, `#IoT`, `#Hacker News`

---

<a id="item-12"></a>
## [Datasette Lite runs full Datasette Python app in the browser via WebAssembly](https://simonwillison.net/2026/Dec/4/datasette-lite/) ⭐️ 7.0/10

Simon Willison published a video introduction to Datasette Lite (lite.datasette.io), which runs the server-side Datasette Python web application entirely in the browser using WebAssembly and Pyodide. The demo uses the 2019 Squirrel Census dataset, showing faceted browsing and a MapLibre-powered map of NYC squirrels. This shows that a full-featured Python data exploration tool can run client-side with no server, lowering the barrier for sharing and exploring datasets and pointing toward a broader trend of serverless, in-browser data tooling. Datasette Lite supports almost all of Datasette's regular functionality, including viewing tables, applying facets, running custom SQL, and exporting results as CSV or JSON; it can also load remote CSVs via URL parameters and install plugins such as datasette-maplibre.

rss · Simon Willison · Dec 4, 23:34

**Background**: Datasette is an open-source tool by Simon Willison for exploring and publishing data as an interactive website and API, traditionally run as a Python server. WebAssembly (Wasm) lets code compiled from languages like C or Rust run at near-native speed in the browser sandbox, and Pyodide is a port of CPython to WebAssembly that includes a package system and precompiled scientific libraries. Datasette Lite combines the two so the Python application executes locally in the browser tab.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2022/May/4/datasette-lite/">Datasette Lite : a server-side Python web application running in...</a></li>
<li><a href="https://github.com/pyodide/pyodide">GitHub - pyodide/pyodide: Pyodide is a Python distribution ... Pyodide — Version 314.0.8 Pyodide - GitHub Run Real Python in Browsers With Pyodide and WebAssembly Running Python in the Browser with Pyodide | Wasm Docs</a></li>
<li><a href="https://github.com/simonw/datasette">GitHub - simonw/datasette: An open source multi-tool for ...</a></li>

</ul>
</details>

**Tags**: `#WebAssembly`, `#Pyodide`, `#Datasette`, `#client-side`, `#data-exploration`

---

<a id="item-13"></a>
## [OpenAI Dot Makes Unprompted Discovery, Sparking Debate on Proactive AI](https://echo.ls/dots-cwc/) ⭐️ 6.0/10

A blog post describes how an OpenAI 'Dot' proactively discovered relevant information without being explicitly asked, such as checking for street closures or finding a relevant livestream. The post sparked a Hacker News discussion with 229 points and 89 comments about the value and risks of proactive AI agents. This anecdote highlights a shift from reactive chatbots to proactive AI agents that can anticipate user needs, potentially saving time and money. It also raises questions about trust, privacy, and the balance between helpfulness and overreach in autonomous systems. The examples are anecdotal and come from a single blog post, not a controlled study. OpenAI's Dots are proactive assistants that are now available globally on Plus, Pro, Business Standard, and Business Premium plans, and enabled by default on ChatGPT Enterprise.

hackernews · maplet · Dec 5, 00:32 · [Discussion](https://news.ycombinator.com/item?id=50768834)

**Background**: OpenAI introduced Dots in September 2026 as proactive assistants that can work across complex projects and everyday tasks, learning what matters to users and helping before being asked. This contrasts with traditional LLM chatbots that respond only to explicit prompts. The discussion reflects growing interest in agentic AI, where systems plan and act autonomously.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/introducing-dots/">Introducing dots - OpenAI</a></li>
<li><a href="https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/">Bringing dots to more people in ChatGPT - OpenAI</a></li>

</ul>
</details>

**Discussion**: Commenters shared real-world examples of proactive AI helpfulness, such as reminding about fire extinguisher disposal and catching a tax error that saved £750. However, some expressed skepticism about marketing hype and concerns about giving AI access to personal data, highlighting a tension between potential benefits and privacy risks.

**Tags**: `#AI agents`, `#proactive AI`, `#LLM applications`, `#community discussion`, `#AI skepticism`

---

<a id="item-14"></a>
## [OpenVolCap: Open-Source Volumetric Capture with Raspberry Pi Cameras](https://ritmps.github.io/chumps/) ⭐️ 6.0/10

OpenVolCap is a free and open-source volumetric capture system that uses DIY Raspberry Pi-based cameras called "Chump" to capture 4D human performance data with a one-click pipeline to Postshot and Instant NGP formats. This project lowers the barrier to volumetric capture by offering an affordable, DIY alternative to expensive commercial multi-camera studios, making 4D human performance capture accessible to researchers, indie developers, and hobbyists. The system relies on Raspberry Pi-based cameras and a one-click processing pipeline that outputs to Postshot and Instant NGP formats, though the quality and scalability compared to professional setups remain unclear.

hackernews · bongoherbert · Dec 4, 18:01 · [Discussion](https://news.ycombinator.com/item?id=50764457)

**Background**: Volumetric capture records a three-dimensional space, such as a performance, as volumetric video that can be viewed from any angle in VR or 3D displays. It typically involves multi-camera setups and computer vision techniques like photogrammetry and 3D reconstruction from multi-view images. Open-source projects like VCL3D/VolumetricCapture exist, but OpenVolCap distinguishes itself with its low-cost Raspberry Pi approach.

<details><summary>References</summary>
<ul>
<li><a href="https://ritmps.github.io/chumps/">OpenVolCap - ritmps.github.io</a></li>
<li><a href="https://en.wikipedia.org/wiki/Volumetric_capture">Volumetric capture</a></li>
<li><a href="https://github.com/VCL3D/VolumetricCapture">GitHub - VCL3D/VolumetricCapture: A multi-sensor capture ...</a></li>

</ul>
</details>

**Discussion**: The only comment on Hacker News asks whether HN has an academic category and suggests highlighting more academic work, indicating interest in seeing more research-oriented content rather than technical debate about the project itself.

**Tags**: `#volumetric-capture`, `#open-source`, `#computer-vision`, `#3d-reconstruction`, `#graphics`

---

<a id="item-15"></a>
## [Simon Willison discusses Datasette and Python 3.11 on Talk Python podcast](https://simonwillison.net/2026/Dec/4/talk-python/) ⭐️ 5.0/10

Simon Willison appeared as a guest on episode 571 of the Talk Python podcast with Michael Kennedy, discussing Datasette Lite, Datasette Agent, and his argument for adopting Python 3.11 now that Python 3.15 is on the horizon. He also promoted the PSF annual fundraiser and the Call for Proposals for PyCon US 2027, which has a deadline of December 19th. The episode highlights practical tools for working with SQLite databases in the browser and via AI assistance, and it makes a case for developers to adopt Python 3.11 now that newer versions are on the horizon. It also signals upcoming opportunities for community involvement through the PSF fundraiser and PyCon US 2027 proposals. Datasette Lite runs the full Datasette server-side Python web application entirely in the browser using Pyodide, a WebAssembly build of Python. Datasette Agent is an open source plugin that provides an extensible AI assistant for querying and charting SQLite data, requiring reliable tool calls and SQL generation from models.

rss · Simon Willison · Dec 4, 23:54

**Background**: Datasette is an open source multi-tool for exploring and publishing data, built on SQLite. Datasette Lite packages Datasette with WebAssembly so it runs entirely in the browser without a Python server. Datasette Agent is a newer plugin that adds an AI assistant for interacting with SQLite databases. Python 3.15 was released in October 2026, and Willison argues that its arrival makes it safe to adopt Python 3.11, which is several versions older but still supported.

<details><summary>References</summary>
<ul>
<li><a href="https://agent.datasette.io/">Datasette Agent : an AI assistant for Datasette to help explore and...</a></li>
<li><a href="https://devopen.io/python-3-15-release-date/">Python 3 . 15 Release Date: Out Since October 9, 2026 - DevOpen</a></li>

</ul>
</details>

**Tags**: `#python`, `#datasette`, `#podcast`, `#open-source`

---

<a id="item-16"></a>
## [Humorous Quiz Site Identifies Your Trinitarian Heresy](https://blesswrong.com/) ⭐️ 4.0/10

A website called 'blesswrong.com' offers a humorous quiz that tells users which Trinitarian heresy they have fallen into, and it sparked a large Hacker News discussion mixing theology, grammar corrections, and tangential debates. The quiz and its discussion highlight how theological concepts like the Trinity can engage a broad tech audience, even if only as a playful diversion, and show the community's appetite for off-topic intellectual banter. The quiz is purely satirical and not a serious theological tool; commenters noted grammatical errors in the title ('hath ye' should be 'have ye' or 'hast thou') and pointed out that it omits Protestant-specific controversies like the nature of the Eucharist or sola scriptura.

hackernews · rachelshu · Dec 4, 17:48 · [Discussion](https://news.ycombinator.com/item?id=50764235)

**Background**: The Trinity is a central Christian doctrine defining one God in three distinct persons: Father, Son, and Holy Spirit. Trinitarian heresies are beliefs that deviate from this orthodox understanding, such as modalism (the persons are modes of one God) or Arianism (the Son is subordinate). The quiz likely categorizes users into such heresies based on their answers.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Trinity">Trinity - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/List_of_heresies_in_the_Catholic_Church">List of heresies in the Catholic Church - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/List_of_Christian_heresies">List of Christian heresies - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters engaged in a lively debate: some defended the Trinity against the quiz's seemingly mocking tone, others corrected the grammar, and some recommended related humorous content like 'St. Patrick's Bad Analogies'. A few noted that the quiz ignores Protestant-specific heresies, while an atheist commented on the aesthetic appeal of the filioque clause.

**Tags**: `#theology`, `#humor`, `#quiz`, `#religion`, `#off-topic`

---

<a id="item-17"></a>
## [Truck crash destroys Oakland bookseller's rare occult collection](https://oaklandside.org/2026/11/25/pratum-rare-books-big-rig-crash-wuum/) ⭐️ 4.0/10

A truck crash destroyed much of an Oakland bookseller's rare occult book collection, upending his future, though some items were salvaged from the wreckage. The bookseller, Pratum, had been evicted earlier and was moving his collection when the accident occurred. This loss highlights the fragility of niche cultural collections and the personal and financial risks faced by independent booksellers who deal in rare and antiquarian materials. It also underscores how logistical failures can have irreversible consequences for small-scale preservation efforts. Some books were salvaged: rescuers found three dumpsters' worth of bags, though one mostly contained truck parts, and many items appear recoverable. The bookseller had intermingled purchased books with personal belongings, and a dispute with the buyer arose over unpacking the first shipment.

hackernews · gnabgib · Dec 4, 17:56 · [Discussion](https://news.ycombinator.com/item?id=50764364)

**Background**: Rare occult books are antiquarian works on esoteric subjects like ceremonial magic and mysticism, often scarce and valued by collectors. Independent booksellers specializing in such niche materials operate on thin margins and rely on careful logistics to move inventory. This story follows an earlier eviction that forced the bookseller to relocate his collection.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/The_Magus_(Barrett_book)">The Magus (Barrett book ) - Wikipedia</a></li>
<li><a href="https://www.ebay.com/b/Occult-Antiquarian-Collectible-Books/29223/bn_55177105">Occult Antiquarian & Collectible Books for sale - eBay</a></li>

</ul>
</details>

**Discussion**: Commenters expressed relief that some books were salvaged and noted the story's layered backstory, including a dispute between buyer and seller. Some said they would volunteer to help with cleanup and restoration, while others compared the situation to plots in fiction.

**Tags**: `#news`, `#rare-books`, `#human-interest`, `#hackernews`, `#logistics`

---

<a id="item-18"></a>
## [uv 0.13.13 adds WASM target triples and preview proxy-index features](https://github.com/astral-sh/uv/releases/tag/0.13.13) ⭐️ 3.0/10

uv 0.13.13, released on 2026-12-04, adds the `wasm32-pyemscripten_2026_0` target triple, accepts `wasm32-pyemscripten_2025_0` as an alias for the Pyodide 2025 target triple, and fixes the inline-metadata hint shown when a PEP 723 script references an undeclared index. It also introduces several preview features for proxy indexes, including selecting an upstream index by URL, allowing the default index to be a proxy while retaining upstream URLs in `uv.lock`, and configuring proxy indexes via environment variables such as `UV_PROXY_INDEX`. This release improves uv's support for WebAssembly-based Python environments like Pyodide and refines the developer experience for PEP 723 single-file scripts, while the preview proxy-index features signal ongoing work to make uv more flexible in enterprise or mirrored package-index setups. Users working with WASM targets or custom index configurations will benefit from these incremental improvements. The proxy-index features are marked as preview and include merging equivalent `proxy-for` values during `uv tool upgrade`, preserving proxy authentication, and resolving relative paths in symlinked PEP 832 redirect files. Bug fixes also redact CloudFront and Google Cloud Storage signing credentials in logs and prevent registries from requesting Sigstore signing credentials during trusted publishing.

github · astral-releases-bot[bot] · Dec 4, 15:28

**Background**: uv is an extremely fast Python package and project manager written in Rust by Astral, designed to replace tools like pip, pip-tools, virtualenv, and others. PEP 723 defines a standard for embedding inline metadata in single-file Python scripts so tools can automatically resolve dependencies, while Pyodide is a WebAssembly-based Python distribution that runs in browsers and edge environments and uses target triples like `wasm32-pyemscripten_2025_0` to identify its platform. Proxy indexes in uv allow redirecting package requests through an intermediary index, which is useful for caching, access control, or mirroring in corporate environments.

<details><summary>References</summary>
<ul>
<li><a href="https://peps.python.org/pep-0723/">PEP 723 – Inline script metadata | peps . python .org</a></li>
<li><a href="https://pyodide.org/en/stable/index.html">Pyodide — Version 314.0.8</a></li>
<li><a href="https://github.com/astral-sh/uv">GitHub - astral-sh/ uv : An extremely fast Python package and project...</a></li>

</ul>
</details>

**Tags**: `#python`, `#packaging`, `#uv`, `#release-notes`, `#wasm`

---