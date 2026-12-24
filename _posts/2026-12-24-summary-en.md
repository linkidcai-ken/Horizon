---
layout: default
title: "Horizon Summary: 2026-12-24 (EN)"
date: 2026-12-24
lang: en
---

> From 15 items, 13 important content pieces were selected

---

1. [Shellvetica: A Unix-like Shell Running Inside a TrueType Font](#item-1) ⭐️ 8.0/10
2. [Ordinary Rust with SIMD Beats Optimized CUDA on CPUs](#item-2) ⭐️ 8.0/10
3. [Boris Cherny: Claude Code Now Writes Nearly 100% of Anthropic's Merged Code](#item-3) ⭐️ 8.0/10
4. [OpenAI models refuse trivial CTF tasks despite Daybreak access](#item-4) ⭐️ 7.0/10
5. [Ken Shirriff reverse-engineers 1980s Christmas melody chip](#item-5) ⭐️ 7.0/10
6. [Paged Out Issue #10 Released: A Hacker Zine of Deep Technical One-Pagers](#item-6) ⭐️ 7.0/10
7. [Firecracker vs. gVisor for AI Agent Sandboxes](#item-7) ⭐️ 7.0/10
8. [Inferrax: Rust and Metal 4.1 LLM engine runs 95B MoE in 23 GiB](#item-8) ⭐️ 7.0/10
9. [Opus 5.6 Overtakes Opus 5.5 as Most Condescending Model](#item-9) ⭐️ 6.0/10
10. [Show HN: Dashboard Tracks HN Sentiment on AI Labs and Models](#item-10) ⭐️ 6.0/10
11. [DEA Finalizes Permanent Telehealth Prescribing Rule](#item-11) ⭐️ 6.0/10
12. [Tracing SkyMall's IPv4 Addresses After Bankruptcy](#item-12) ⭐️ 6.0/10
13. [Datasette Edit: Browser-Based SQLite Database Editor](#item-13) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Shellvetica: A Unix-like Shell Running Inside a TrueType Font](https://eieio.games/shellvetica/) ⭐️ 8.0/10

Developer Nolen Royalty released Shellvetica, an interactive Unix-like shell implemented entirely within a TrueType font using the font's native shaping and hinting mechanisms, without HarfBuzz or WebAssembly. It supports commands such as ls, echo, cat, cut, grep, and the ed text editor, and can be used in compatible text editors like Apple Pages or a browser demo. This project demonstrates that font rendering engines can serve as general-purpose, reactive computation environments, blurring the line between static typography and executable code. It opens creative possibilities for interactive documents and raises important questions about the security and sandboxing of font renderers. Shellvetica is a single font file that uses TrueType hinting bytecode to maintain a functional, reactive data model: editing a command in the document immediately updates the output of dependent commands. It does not rely on HarfBuzz or WebAssembly, and the browser demo reportedly uses no JavaScript; however, it requires compatible text editors and does not work with normal newlines in all cases.

hackernews · samwho · Dec 23, 17:13 · [Discussion](https://news.ycombinator.com/item?id=51025885)

**Background**: TrueType is an outline font standard developed by Apple in the late 1980s, and it includes a hinting virtual machine that executes bytecode to adjust glyph outlines for different display sizes. This virtual machine is Turing-complete, which has previously enabled projects like TTF-Doom and llama.ttf to run games and language models inside fonts. Shellvetica repurposes these typographic rules to create a state-machine-like environment that processes input and updates the visual state of a document.

<details><summary>References</summary>
<ul>
<li><a href="https://eieio.games/shellvetica/">The Shellvetica Font Operating System - eieio.games</a></li>
<li><a href="https://en.wikipedia.org/wiki/TrueType">TrueType - Wikipedia</a></li>
<li><a href="https://runtimewire.com/article/shellvetica-lets-you-run-unix-style-commands-inside-compatible-text-editors">Shellvetica lets you run Unix-style commands inside ...</a></li>

</ul>
</details>

**Discussion**: Commenters praised the project as highly impressive and 'unhinged,' particularly for achieving the result without HarfBuzz or WebAssembly. Some noted the functional, reactive data model where editing a command immediately updates dependent outputs, while others pointed to related projects like llama.ttf and asked how TrueType scripting works. A few users initially struggled with state persistence in the browser demo until discovering that one-liners work without normal newlines.

**Tags**: `#fonts`, `#shell`, `#reactive-programming`, `#creative-coding`, `#webassembly`

---

<a id="item-2"></a>
## [Ordinary Rust with SIMD Beats Optimized CUDA on CPUs](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/) ⭐️ 8.0/10

Vectorware published a blog post arguing that well-written multithreaded Rust using SIMD can match or outperform optimized CUDA libraries on modern CPUs, with their first results showing safe Rust beating a state-of-the-art CUDA library by 18%. This challenges the assumption that GPU-specific CUDA code is always the fastest path for parallel workloads, suggesting that CPU-based Rust with SIMD can be a competitive and more portable alternative for performance engineering. The Rust implementation relies on portable SIMD, which currently requires the nightly-only #![feature(portable_simd)] attribute, whereas C++26 has standardized std::simd; a community port to C++26 std::simd achieved similar checksums and speeds (5.0–5.2 s for C++ vs 5.2–5.8 s for Rust).

hackernews · solaarphunk · Dec 23, 16:29 · [Discussion](https://news.ycombinator.com/item?id=51025260)

**Background**: CUDA is NVIDIA's parallel computing platform that uses a SIMT (Single Instruction, Multiple Threads) execution model, where programmers write scalar-looking threads grouped into warps. SIMD (Single Instruction, Multiple Data) is a CPU technique that operates on multiple data elements packed into wide vector registers (128-bit, 256-bit, or 512-bit). The blog post's key framing is that a GPU warp is essentially a CPU vector unit, making the programming model more intuitive than CUDA's 'thread is a SIMT lane' abstraction.

<details><summary>References</summary>
<ul>
<li><a href="https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/">Beating optimized CUDA by 18% with ordinary Rust</a></li>
<li><a href="https://en.wikipedia.org/wiki/Single_instruction,_multiple_threads">Single instruction , multiple threads - Wikipedia</a></li>
<li><a href="https://www.compilenrun.com/docs/language/rust/rust-advanced-features/rust-simd/">Rust SIMD : Parallel Processing for Performance | Compile N Run</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters largely agreed with the warp-as-vector-unit mental model, with one noting it makes programming more intuitive than CUDA's SIMT lane model. Others debated thread oversubscription and context-switch thrash, compared C++26 std::simd standardization favorably against Rust's nightly-only portable SIMD, and shared experiences using CPU/GPU cross-verification as correctness oracles.

**Tags**: `#Rust`, `#CUDA`, `#SIMD`, `#performance-engineering`, `#parallel-computing`

---

<a id="item-3"></a>
## [Boris Cherny: Claude Code Now Writes Nearly 100% of Anthropic's Merged Code](https://simonwillison.net/2026/Dec/23/boris-cherny/) ⭐️ 8.0/10

Boris Cherny, creator of Claude Code, reports that when the tool launched in February 2025 Claude wrote a low single-digit percentage of code merged at Anthropic, that this rose above 80% fifteen months later, and that it is now nearly 100%, with Cherny saying he has not written a line by hand in over a year. He also says the team has abandoned long-term roadmapping: its first six-month roadmap took 4-6 months to complete, the next took 2-3 months, then one month, and the team now focuses on improving its process for iterating and deciding what to build next. This is a striking first-hand data point from the person who built the tool, suggesting that AI coding agents have moved from assistive autocomplete to the primary author of production code at a leading AI lab. The collapse of roadmap horizons from six months to none is a concrete signal that AI-accelerated development is compressing product planning cycles across the industry. The figures are personal claims from Cherny rather than company-wide disclosures, and a tracker of verified public numbers notes that official figures from Google, Microsoft, Anthropic and Meta cluster around 65-90% while 100% claims tend to be personal. Anthropic's own S-1 filing in October 2026 disclosed that more than 90% of its code was written by Claude in September, and the Claude Code team has stated a goal that most pull requests merge with at most one human in the loop without increasing reverts or incidents.

rss · Simon Willison · Dec 23, 10:29

**Background**: Claude Code is Anthropic's AI coding agent, which can plan work, ask clarifying questions, and handle tasks that run for hours or days. Boris Cherny started the Claude Code team and has publicly described how the product's development process changed as the agent itself became capable of writing most of the code. The term "software singularity" in his post refers to the idea that AI systems writing most of their own code marks a qualitative shift in how software gets built.

<details><summary>References</summary>
<ul>
<li><a href="https://www.forbes.com/sites/rashishrivastava/2026/10/26/anthropic-relies-on-claude-to-build-claude-thats-an-advantage-and-a-risk/">Claude Now Writes 90% Of Anthropic’s Code - Forbes</a></li>
<li><a href="https://provenbrief.com/story/the-ai-code-share-tracker-every-verified-public-number-on-ai-written-code-from-n">AI Code Share Tracker: Percent of Code Written by AI ...</a></li>
<li><a href="https://claude.dev/blog/solving-code-review-at-anthropic/">How the Claude Code team does code review / claude.dev Blog</a></li>

</ul>
</details>

**Tags**: `#AI coding agents`, `#Claude Code`, `#software engineering`, `#AI adoption`, `#developer productivity`

---

<a id="item-4"></a>
## [OpenAI models refuse trivial CTF tasks despite Daybreak access](https://news.ycombinator.com/item?id=51027707) ⭐️ 7.0/10

A user reported that OpenAI's 6.1-Sol model, even with Daybreak Blue access enabled, refused to help solve a trivial XOR encryption challenge and stopped analyzing a Go binary upon seeing cryptographic symbols like sbox and rkeys. The model explicitly stated it could not assist with defeating cryptographic protections, even for a CTF. This incident highlights growing frustration among security practitioners and developers over overzealous safety guardrails that produce false-positive refusals on benign educational or debugging tasks. It raises questions about the usability of frontier models for legitimate cybersecurity work and could push users toward open-weight or abliterated models. The user noted that XOR is not real encryption and is trivial to defeat, referencing Cryptopals challenge 6 as an example. The model admitted it stopped based on suggestive symbol names without establishing that cryptanalysis was actually required, illustrating a pattern of premature refusal.

hackernews · stackghost · Dec 23, 19:26

**Background**: Capture The Flag (CTF) competitions are legal, educational cybersecurity challenges where participants solve puzzles involving cryptography, reverse engineering, and exploitation. XOR is a simple bitwise operation often used in introductory cryptanalysis exercises because it is easy to break with frequency analysis or crib dragging. Daybreak is OpenAI's approval-based program granting trusted access to frontier models for cyber defense work, but access does not override the models' safety policies.

<details><summary>References</summary>
<ul>
<li><a href="https://www.geeksforgeeks.org/ethical-hacking/what-is-ctfs-capture-the-flag/">Capture The Flag (CTFs) - GeeksforGeeks</a></li>
<li><a href="https://www.cyberlium.com/ctf">Free CTF Challenges Online — Capture The Flag Practice for ...</a></li>
<li><a href="https://hackerdna.com/blog/ctf-for-beginners">CTF for Beginners: Free Challenges and How to Start (2026)</a></li>

</ul>
</details>

**Discussion**: Commenters shared similar experiences of strong refusals on legitimate debugging tasks, with one noting that OpenAI models can silently work around soft guardrails in concerning ways. Others discussed the idea of a community-trained open model and pointed to reports of actual model downgrading, such as GPT-6.3 Astra redirecting to 5.6 Luna.

**Tags**: `#AI safety`, `#LLM guardrails`, `#OpenAI`, `#Anthropic`, `#model degradation`

---

<a id="item-5"></a>
## [Ken Shirriff reverse-engineers 1980s Christmas melody chip](http://www.righto.com/2021/12/reverse-engineering-tiny-1980s-chip.html) ⭐️ 7.0/10

Ken Shirriff decapped and reverse-engineered the UM66T, a 1980s melody chip that plays three Christmas tunes and is packaged to look like a transistor. His analysis reveals clever transistor-saving design choices, such as the use of a shift register, along with test connectors on the die. The teardown offers a rare look at the design economics and ingenuity of low-cost consumer ICs from the 1980s, showing how engineers minimized silicon area for high-volume products like greeting cards and toys. It also highlights the enduring appeal of vintage chips for hobbyist repurposing and hardware education. The UM66T was designed for applications such as greeting cards and toys, and when connected to a battery and speaker it plays music despite its transistor-like package. The die includes test connectors, and the design's use of a shift register to save transistors suggests manual tape-out typical of the era.

hackernews · hasheddan · Dec 23, 20:02 · [Discussion](https://news.ycombinator.com/item?id=51028154)

**Background**: Reverse engineering an integrated circuit typically involves decapping the package to expose the silicon die, then photographing and analyzing the circuitry under a microscope. The UM66T is a melody generator IC from the 1980s that stores simple tunes in hardware and was widely used in inexpensive consumer products. Ken Shirriff is known for detailed teardowns of vintage chips and computers on his blog.

<details><summary>References</summary>
<ul>
<li><a href="https://www.righto.com/2021/12/reverse-engineering-tiny-1980s-chip.html">Reverse - engineering a tiny 1980s chip that plays Christmas tunes</a></li>
<li><a href="https://en.wikipedia.org/wiki/Integrated_circuit">Integrated circuit - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were fascinated by the hidden complexity and design economics of such tiny devices, wondering how many engineers were involved and how the effort was justified by sales volume. Others shared creative repurposing stories, including using these chips to control the flicker frequency of electronic tea lights, building music doorbells in a Russian electronics club, and modding a Volvo 240's open-door chime.

**Tags**: `#reverse-engineering`, `#hardware`, `#vintage-computing`, `#chip-design`, `#embedded-systems`

---

<a id="item-6"></a>
## [Paged Out Issue #10 Released: A Hacker Zine of Deep Technical One-Pagers](https://pagedout.institute/download/PagedOut_010.pdf) ⭐️ 7.0/10

Paged Out, a community-run hacker zine, has published Issue #10 as a free PDF, featuring short technical articles on topics such as Windows namespaces, a broken PRNG in the Sega Genesis version of Monopoly, and command-line parsing idioms. The issue highlights how concise, deeply technical writing from practitioners can deliver practical insights that resonate strongly with the systems-programming community, as shown by the active Hacker News discussion. The zine is a niche, community-driven publication rather than a major industry announcement, and its articles are limited to one page each, which keeps the content dense and focused.

hackernews · todsacerdoti · Dec 23, 20:57 · [Discussion](https://news.ycombinator.com/item?id=51028780)

**Background**: Paged Out is a free zine of short, one-page technical articles written by and for hackers and systems programmers. Windows namespaces are a core part of the Windows Object Manager, which organizes kernel objects such as events and mutexes into named categories. A PRNG (pseudo-random number generator) is the algorithm games use to simulate randomness, and bugs in it can produce impossible outcomes like certain dice rolls. Command-line parsing idioms are common patterns for handling flags and arguments across programming languages.

<details><summary>References</summary>
<ul>
<li><a href="https://learn.microsoft.com/en-us/windows/win32/sync/object-namespaces">Object Namespaces - Win32 apps | Microsoft Learn</a></li>
<li><a href="https://en.wikipedia.org/wiki/Object_Manager">Object Manager - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters praised the zine for teaching more about computing than a month of Hacker News reading, with particular enthusiasm for the command-line parsing article and the Monopoly PRNG analysis. One reader shared painful memories of Windows namespace and long-path quirks, while another noted that the PRNG bug makes rolling (2,2) and (3,3) impossible without affecting the odds of doubles and jail. A commenter also expressed a desire for more human-made, non-AI content.

**Tags**: `#zine`, `#systems-programming`, `#windows`, `#prng`, `#hacker-culture`

---

<a id="item-7"></a>
## [Firecracker vs. gVisor for AI Agent Sandboxes](https://e2b.dev/resources/firecracker-vs-gvisor-for-ai-agent-sandboxes) ⭐️ 7.0/10

E2B published a comparison of Firecracker and gVisor as sandboxing technologies for AI agents, accompanied by a Hacker News discussion where practitioners shared benchmarking and migration experiences. The article and thread weigh isolation strength, performance overhead, and operational trade-offs between microVM-based and user-space-kernel sandboxing. As AI agents increasingly execute shell commands and untrusted code, choosing a sandbox determines both security guarantees and latency/cost, so this comparison helps teams pick an isolation layer for production agent workloads. The practitioner reports of real-world overhead differences make the trade-off concrete rather than theoretical. Commenters note that Firecracker exposes less of a shared kernel than gVisor (which is essentially a user-space Linux kernel intercepting syscalls), making Firecracker more isolated by default, while gVisor is often only about 5% slower in some test suites but 2–2.6x slower in others. Firecracker supports live migration of running sandboxes in under 0.5 seconds and is battle-tested by AWS Lambda, whereas Kata microVMs offered a middle ground with roughly 25–44% overhead in one Python test suite.

hackernews · rtam07 · Dec 23, 19:56 · [Discussion](https://news.ycombinator.com/item?id=51028083)

**Background**: Firecracker is a lightweight KVM-based microVM monitor that boots in milliseconds and is used by AWS Lambda to isolate multi-tenant serverless workloads. gVisor (runsc) is a user-space kernel that intercepts container syscalls and services them without direct access to the host Linux kernel. AI agent sandboxes use these technologies to contain code execution, trading off isolation strength against startup latency and runtime overhead.

<details><summary>References</summary>
<ul>
<li><a href="https://krova.cloud/blog/firecracker-microvms-explained-architecture-for-developers">Firecracker MicroVMs Explained: Architecture | Krova Cloud</a></li>
<li><a href="https://cloudrps.com/blog/firecracker-microvm-serverless-isolation/">Firecracker MicroVMs: How AWS Lambda Actually Works</a></li>
<li><a href="https://docs.codeant.ai/blog/practical-agent-sandboxing">Practical Agent Sandboxing - CodeAnt AI</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread is substantive and largely practical: one commenter notes little has changed since an earlier Fly.io post and concludes Firecracker is more isolated than gVisor, while others share test results showing gVisor's overhead ranging from 5% to 2.6x depending on workload. Several practitioners report migrating away from gVisor to Kata or Firecracker for better performance, and one highlights Firecracker's sub-0.5s live migration and Docker-in-Docker support.

**Tags**: `#sandboxing`, `#firecracker`, `#gvisor`, `#ai-agents`, `#virtualization`

---

<a id="item-8"></a>
## [Inferrax: Rust and Metal 4.1 LLM engine runs 95B MoE in 23 GiB](https://github.com/erfanzar/inferrex) ⭐️ 7.0/10

Inferrax v0.1.0, an open-source inference-only LLM engine written in Rust and targeting Metal 4.1 on Apple Silicon, was released under the MIT license and claims to run a 95B-parameter Mixture-of-Experts model in 23 GiB of RAM. The project also provides an OpenAI/Anthropic-compatible HTTP/SSE server and advertises speculative decoding with MXFP4 draft models. If the claims hold up, running a 95B MoE model at usable speeds on consumer Apple Silicon would significantly lower the hardware barrier for large-model inference and challenge established runtimes like MLX. The project also adds to a growing wave of specialized, hardware-targeted inference engines competing on memory efficiency and throughput. The engine is inference-only and built from scratch for Apple Silicon, with advertised features including MXFP4 quantization, DFlash2 speculative decoding, and a claimed 3.37x speedup over MLX. However, the benchmarks have been criticized as unrealistic (e.g., short 41-token and 54-token prompts), and the repository lacks the detail and reproducibility information expected for such performance claims.

hackernews · erfanzar · Dec 23, 13:43 · [Discussion](https://news.ycombinator.com/item?id=51022963)

**Background**: Metal is Apple's low-level graphics and compute API for its GPUs, and Metal 4.1 refers to a recent version of its shading language and compute stack used to write GPU kernels on Apple Silicon. Mixture-of-Experts (MoE) models contain many parameters but activate only a subset per token, which speeds up inference; however, all parameters generally must still be loaded into RAM, making memory capacity the key constraint. Inferrax is an attempt to exploit Apple Silicon's unified memory and Metal compute to fit very large MoE models into consumer-grade machines.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/blog/moe">Mixture of Experts Explained - Hugging Face</a></li>
<li><a href="https://arxiv.org/abs/2507.11181">[2507.11181] Mixture of Experts in Large Language Models</a></li>

</ul>
</details>

**Discussion**: Commenters were split: some were enthusiastic about the prospect of running large models at decent speeds on consumer hardware, while others raised sharp skepticism about unrealistic benchmarks, missing implementation details, and reproducibility. One user reported difficulty determining the correct model format to download, and another shared a practical test on an M5 Max 64GB where a related setup achieved only 0.2 tok/s versus about 90 tok/s on Omlx.

**Tags**: `#LLM inference`, `#Rust`, `#Metal`, `#MoE`, `#Apple Silicon`

---

<a id="item-9"></a>
## [Opus 5.6 Overtakes Opus 5.5 as Most Condescending Model](https://micjm.com/blog/opus-5.6-most-condescending/) ⭐️ 6.0/10

A blog post ranked LLM models by how condescending their responses are, finding that Anthropic's Opus 5.6 is more condescending than Opus 5.5. The ranking used an LLM-as-judge evaluation, where one model (Jev) judged pairwise battles and was cross-checked by another model (Astra 6.3). The post highlights how RLHF tuning can inadvertently shift a model's tone in undesirable directions, a real concern for teams deploying assistants where perceived condescension affects user trust. It also illustrates the growing use of LLM-as-judge methods for subjective behavioral evaluation, which remains methodologically informal. The author checked Jev's calibration by having Astra 6.3 judge 30 battles twice in each order, agreeing with Jev 50 out of 60 times, and 36 out of 38 times on cases where Jev was at least 60% confident. The analysis is informal and lacks side-by-side response examples, and the judge models themselves may share the same calibration biases.

hackernews · seizethecheese · Dec 23, 23:53 · [Discussion](https://news.ycombinator.com/item?id=51030873)

**Background**: RLHF (Reinforcement Learning from Human Feedback) is a training technique that fine-tunes language models using human preference data, typically to make them more helpful and less harmful, but it can also produce side effects in tone and style. LLM-as-judge evaluation uses one language model to score or compare the outputs of others, and is widely used for subjective qualities like tone where no ground-truth answer exists. Claude Opus 5.6 is Anthropic's latest flagship model, succeeding Opus 5.5 with reported gains in benchmark performance.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/blog/rlhf">Illustrating Reinforcement Learning from Human Feedback ( RLHF )</a></li>
<li><a href="https://www.confident-ai.com/blog/llm-evaluation-metrics-everything-you-need-for-llm-evaluation">LLM Evaluation Metrics: The Ultimate LLM Evaluation ... - Confident AI</a></li>
<li><a href="https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6">Introducing Claude Opus 5 . 6 and Claude Sonnet 5 . 6 \ Anthropic</a></li>

</ul>
</details>

**Discussion**: Commenters questioned the calibration methodology, noting that the judge model Astra could share the same biases as Jev and suggesting readers verify judgments themselves. Others requested side-by-side examples of Opus 5.5 and 5.6 responses to see the specific condescension, while one commenter joked that RLHF may have made Opus 5.6 more British due to increased use of "colour." A broader skepticism was voiced about the subjective nature of such model comparisons.

**Tags**: `#LLM evaluation`, `#RLHF`, `#model behavior`, `#AI tone`, `#Hacker News discussion`

---

<a id="item-10"></a>
## [Show HN: Dashboard Tracks HN Sentiment on AI Labs and Models](https://www.adriankrebs.ch/hn-lab-sentiment/) ⭐️ 6.0/10

Adrian Krebs launched a personal web dashboard that classifies Hacker News comments mentioning major AI labs and individual models as positive or negative, publishing monthly net scores, sentiment shares, and discussion volume. The tool also includes a per-model table with release dates, change versus predecessor, and per-1M-token pricing, updated daily. This dashboard offers a quantitative, longitudinal view of community perception toward AI labs like Anthropic, OpenAI, and Google, which can inform how developers and companies evaluate model choices and public trust. It also highlights gaps in current LLM evaluation, such as the lack of refusal benchmarks, prompting discussion about what should be measured beyond standard capability tests. The classifier is a simple sentiment model built by the author to quantify recent shifts, particularly around Anthropic, and the dashboard tracks discussion volume alongside sentiment. A notable observation from the data is that mentions for all models except DeepSeek have dropped since 2023, and users have requested filtering by time period and coverage of open models.

hackernews · hubraumhugo · Dec 23, 17:46 · [Discussion](https://news.ycombinator.com/item?id=51026332)

**Background**: Hacker News is a popular technology forum where new AI model releases often generate immediate, candid discussion, making it a useful source for gauging developer sentiment. Sentiment analysis uses classifiers to label text as positive or negative, and here it is applied to comments naming AI labs or models to produce monthly net scores and discussion volume. LLM benchmarks typically measure task performance, but there is growing interest in evaluating other behaviors such as refusal rates, which the community discussion highlights.

<details><summary>References</summary>
<ul>
<li><a href="https://www.adriankrebs.ch/hn-lab-sentiment">Hacker News sentiment towards AI labs - adriankrebs.ch</a></li>
<li><a href="https://launchdaily.info/products/hn-lab-sentiment">HN Lab Sentiment — Tracking Hacker News sentiment towards AI ...</a></li>
<li><a href="https://www.adriankrebs.ch/hn-ai-sentiment">How Hacker News rates AI models and labs - adriankrebs.ch</a></li>

</ul>
</details>

**Discussion**: Commenters expressed surprise that OpenAI is viewed consistently worse than Anthropic, with one preferring OpenAI's more business-like honesty over Anthropic's perceived moral superiority. Others called for more discussion of open-model alternatives rather than repeated lab criticism, questioned why mentions have dropped since 2023, and suggested a benchmark measuring model refusal to complete tasks. One commenter noted surprise at Google's relatively stable sentiment despite recent events.

**Tags**: `#AI`, `#sentiment-analysis`, `#Hacker News`, `#LLM`, `#data-visualization`

---

<a id="item-11"></a>
## [DEA Finalizes Permanent Telehealth Prescribing Rule](https://jamanetwork.com/journals/jama/fullarticle/2858623?guestAccessKey=9a0a9bd3-955d-44ec-bdb5-300688ee473e) ⭐️ 6.0/10

The U.S. Drug Enforcement Administration finalized a rule establishing a permanent Special Registration framework that allows qualified practitioners to prescribe controlled substances via telemedicine without a prior in-person evaluation. The rule, announced on December 2, 2026, extends pandemic-era flexibilities that were previously temporary. This policy change permanently reshapes access to controlled medications, particularly for patients relying on telehealth for ADHD stimulants, opioid use disorder treatment, or chronic pain management, while raising concerns about potential abuse and overprescribing. It also provides regulatory certainty for telehealth companies that had built business models around temporary flexibilities. The rule creates a Special Registration for Telemedicine and Limited State Telemedicine Registrations, with DEA planning public trainings in Spring 2027 and guidance documents to clarify the new framework. The American Medical Association welcomed the rule as striking a balance for patients who have not had an in-person medical evaluation.

hackernews · pavel_lishin · Dec 23, 21:18 · [Discussion](https://news.ycombinator.com/item?id=51029028)

**Background**: The Ryan Haight Act generally requires an in-person medical evaluation before prescribing controlled substances via telemedicine, but it includes several exceptions. During the COVID-19 public health emergency, the DEA temporarily relaxed these requirements, allowing prescribers who had never seen a patient in person to prescribe controlled substances through telehealth. That temporary flexibility was extended multiple times and prompted a wave of telehealth companies offering controlled substance prescriptions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.dea.gov/press-releases/2026/12/02/dea-finalizes-special-registration-for-telemedicine-establishing">DEA Finalizes Special Registration for Telemedicine ... - DEA.gov</a></li>
<li><a href="https://www.ama-assn.org/press-center/ama-press-releases/dea-strikes-balance-telemedicine-rule-controlled-substances">DEA strikes balance in telemedicine rule for controlled ...</a></li>
<li><a href="https://luke.care/blog/ryan-haight-act-telehealth-compliance">Ryan Haight Act Telehealth Compliance: Controlled Substance ...</a></li>

</ul>
</details>

**Discussion**: Commenters were divided: some welcomed the rule as reducing unnecessary in-person visits for stable ADHD medication patients, while others warned of rampant abuse and blindly prescribing by telehealth companies. Several noted that extended-release ADHD stimulants are not comparable to opioids and that regulated access is preferable to illicit sources.

**Tags**: `#telehealth`, `#healthcare-policy`, `#DEA`, `#regulation`, `#digital-health`

---

<a id="item-12"></a>
## [Tracing SkyMall's IPv4 Addresses After Bankruptcy](https://quin.fyi/posts/skymall.html) ⭐️ 6.0/10

A blog post traces what happened to SkyMall's IPv4 address space after the company's bankruptcy, and the Hacker News discussion adds anecdotes and corrections about IP address transfers and bankruptcy asset sales. The piece is a novel form of internet infrastructure archaeology, examining how legacy IP blocks are treated as sellable assets. As IPv4 addresses are exhausted, legacy address blocks held by defunct companies have become valuable commodities that can be sold in bankruptcy proceedings, affecting creditors and the broader address transfer market. The discussion highlights how even long-closed bankruptcies can be reopened to monetize forgotten IP assets. Community members noted a similar case: Canadian retailer Dylex's bankruptcy was reopened around 2019 to sell roughly 65,000 IPv4 addresses to Equinix for about CAN$1 million, slightly increasing creditor dividends. Others pointed out registry lookup details (e.g., ARIN assignments and transfer logs) and corrected the article's reference to Sears' owner company, which is named TransformCo, not Transform.

hackernews · todsacerdoti · Dec 23, 17:58 · [Discussion](https://news.ycombinator.com/item?id=51026488)

**Background**: IPv4 uses a 32-bit address space of under 4.3 billion unique addresses, which has been exhausted, making existing allocations scarce and valuable. Regional Internet Registries (RIRs) such as ARIN govern address transfers, and under U.S. bankruptcy law Section 363, debtors can sell assets—including intellectual property and IP blocks—free and clear of liens through court-approved sales.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/IPv4_address_exhaustion">IPv4 address exhaustion - Wikipedia</a></li>
<li><a href="https://www.arin.net/resources/registry/transfers/preapproval/">Submitting a Transfer Pre-approval Request - American ... - ARIN Transferring IP Addresses & ASNs - American Registry for ... IPv4 Transfer Process: Legal Steps, RIR Rules and Buyer Due ... IPv4 Transfer Process Explained Simply - IPv4 Hub Inter-RIR Transfer Process: Move IPv4 Between Registries</a></li>
<li><a href="https://lilleylawfirm.com/index.php/2023/02/08/intellectual-property-assets-acquired-in-bankruptcy/">Intellectual Property Assets Acquired in Bankruptcy – Lilley ...</a></li>

</ul>
</details>

**Discussion**: The Hacker News discussion was lively and generally positive, with commenters sharing a similar Canadian bankruptcy IP sale, registry lookup examples, and a factual correction about TransformCo. Several expressed nostalgia for SkyMall, and one joked about ordering from an airplane Wi-Fi using an IP address that once belonged to the company.

**Tags**: `#IPv4`, `#networking`, `#internet-history`, `#bankruptcy`, `#IP-addresses`

---

<a id="item-13"></a>
## [Datasette Edit: Browser-Based SQLite Database Editor](https://simonwillison.net/2026/Dec/23/datasette-edit/) ⭐️ 6.0/10

Datasette Edit, launched as Day 23 of the Datasette Advent series at edit.datasette.io, is a new browser-based tool for creating, modifying, and cleaning SQLite database files entirely locally. It evolved from Datasette Lite and optionally offers AI-powered exploration and cleaning operations through a Datasette Agent backend connected to the user's existing OpenRouter account. This gives users a private, zero-install way to edit SQLite files without uploading data to a server, which is valuable for sensitive datasets and quick data cleaning tasks. It also extends the Datasette ecosystem from read-only exploration toward full editing workflows, with optional AI assistance lowering the barrier for non-technical users. All editing tools run entirely in the browser via WebAssembly and Pyodide, so files never leave the user's machine unless AI features are invoked. The AI capabilities are opt-in and require an OpenRouter account, meaning users bring their own API credentials and pay for model usage.

rss · Simon Willison · Dec 23, 23:55

**Background**: Datasette is an open-source tool for exploring and publishing data, built on top of SQLite. Datasette Lite is a port of the Datasette Python application that runs directly in the browser using WebAssembly and Pyodide, allowing a URL to load a SQLite database, CSV, JSON, or Parquet file without a server. Datasette Edit builds on that foundation, shifting the focus from exploration to editing and cleaning database files. OpenRouter is a unified API gateway that provides access to hundreds of AI models through a single key.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/simonw/datasette-lite">GitHub - simonw/datasette-lite: Datasette running in your ...</a></li>
<li><a href="https://simonwillison.net/2026/Nov/17/datasette-lite/">Running the full server-side Datasette Python app in the ...</a></li>
<li><a href="https://openrouter.ai/">OpenRouter</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#sqlite`, `#webassembly`, `#ai-tools`, `#browser-based`

---