---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 11 items, 11 important content pieces were selected

---

1. [Asahi Linux 7.4 Progress Report Details Apple Silicon Driver Work](#item-1) ⭐️ 8.0/10
2. [Essay Warns AI Access Restrictions Could Lock Down the Future](#item-2) ⭐️ 7.0/10
3. [GPU-Accelerated JSON Parsing via Parallel Prefix Sums](#item-3) ⭐️ 7.0/10
4. [New Collision Attacks Cut 38-Step SHA-512 Cost to 2^53.58](#item-4) ⭐️ 7.0/10
5. [Nvidia AI Chips Now Use 6–9% of Global EUV Capacity](#item-5) ⭐️ 7.0/10
6. [Armin Ronacher's Year-End Essay on Agentic Engineering and Open Source](#item-6) ⭐️ 7.0/10
7. [Tinyapps.org: Catalog of Sub-1.44MB Software for Windows and Mac](#item-7) ⭐️ 6.0/10
8. [40th Chaos Communication Congress (40C3) Announced for December 2026](#item-8) ⭐️ 6.0/10
9. [New stool test detects 90% of colorectal cancer cases](#item-9) ⭐️ 6.0/10
10. [Simon Willison: Coding Agents Slash Tolerance for Technical Debt](#item-10) ⭐️ 6.0/10
11. [Alex Chan Serves Read-Only Git Repos via Static Site Generator](#item-11) ⭐️ 5.0/10

---

<a id="item-1"></a>
## [Asahi Linux 7.4 Progress Report Details Apple Silicon Driver Work](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux published its Linux 7.4 progress report, covering continued upstream kernel patches, a fix for 96 kHz speaker playback on M1 MacBook Air and Pro, a new MSR video processing driver, improved trackpad palm rejection, and M3 virtualization support. The report also includes an in-depth reverse-engineering breakdown of the trackpad's Taptic Engine. These updates improve daily usability for Linux users on Apple Silicon Macs and expand support to newer M3 hardware, while the detailed reverse-engineering documentation benefits the broader open-source hardware community. The work also demonstrates how Asahi Linux continues to upstream drivers into the mainline kernel. The report notes that initial DeviceTrees for M5 family devices were submitted, enough to boot to a framebuffer, and that Michael Reeves sent upstream patches for hardware-accelerated virtual machines on Apple M3 devices. The Taptic Engine analysis explains how precisely timed vibrations can create constructive interference wavefronts across the trackpad surface.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**Background**: Asahi Linux is a project that ports the Linux kernel and related software to Apple Silicon-powered Macs by reverse-engineering the SoCs, which lack official public documentation from Apple. Its flagship distribution is Fedora Asahi Remix, and the project aims to polish Linux to the point where it can be used as a daily OS. Modern MacBook trackpads are Force Touch trackpads that use force sensors and a small motor called the Taptic Engine to simulate clicks without the surface moving.

<details><summary>References</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report: Linux 7.4 - Asahi Linux</a></li>
<li><a href="https://en.wikipedia.org/wiki/Asahi_Linux">Asahi Linux - Wikipedia</a></li>
<li><a href="https://clacky.app/blog/why-macbook-trackpad-clicks-without-moving/">Why a MacBook trackpad clicks without moving · Clacky blog</a></li>

</ul>
</details>

**Discussion**: Commenters praised the progress reports as a treasure trove of information, with particular admiration for the detailed Taptic Engine and sample-rate reverse-engineering analysis. Some users said they prefer Asahi Linux over other Linux-on-Apple-Silicon projects, while others noted they are holding off until Touch ID is supported and asked for status comparisons among the various projects.

**Tags**: `#linux`, `#apple-silicon`, `#asahi-linux`, `#reverse-engineering`, `#drivers`

---

<a id="item-2"></a>
## [Essay Warns AI Access Restrictions Could Lock Down the Future](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 7.0/10

A December 2026 opinion piece titled "Pulling up the ladder, locking down the future" argues that restricting access to powerful AI models to a handful of corporations will stifle research and social progress. The essay sparked a large Hacker News discussion with 476 comments debating AI access, corporate control of research, and the tension between law and justice. The debate touches on a central question of the AI era: whether frontier models should be tightly controlled by a few companies or remain broadly accessible to researchers and the public. With just a handful of firms dominating frontier AI development, compute, and distribution, policy choices about access could shape who is able to do research and build on AI technology. The piece is an opinion essay rather than a technical report, and the discussion highlights a key distinction between pursuing equality of access and pursuing independence from any single AI lab's rules. Commenters note that practical independence may come from being prepared to switch between models rather than competing directly with large labs.

hackernews · joshstrange · Dec 27, 15:02 · [Discussion](https://news.ycombinator.com/item?id=51074546)

**Background**: Frontier AI models are developed and distributed by a small number of companies that also control much of the necessary compute infrastructure, raising concerns about power concentration. Meanwhile, the debate between open-weight models, which users can download, modify, and run themselves, and closed models, which are accessed through managed APIs, has become a major fault line in AI policy. Proposals to restrict access to the most powerful models have drawn pushback from startup founders and cybersecurity experts alike.

<details><summary>References</summary>
<ul>
<li><a href="https://perspectivelabs.org/who-actually-controls-ai-right-now/">Who Actually Controls the Most Powerful AI Models Right Now?</a></li>
<li><a href="https://www.pbs.org/newshour/science/whats-the-difference-between-closed-open‑source-and-open-weight-ai-a-researcher-explains">What's the difference between closed, open‑source and open ...</a></li>
<li><a href="https://www.quettor.com/signals/startup-founders-oppose-ai-model-access-restrictions">AI Founders Push Back Against Model Access Restrictions | Quettor</a></li>

</ul>
</details>

**Discussion**: Commenters largely sympathized with the essay's argument that "law is not justice," citing historical struggles such as abolition, desegregation, and marriage equality that required breaking unjust laws. One commenter expressed depression at seeing mathematician Terence Tao querying an open model about math, fearing that research may soon require employment at a handful of American corporations. Others pushed back on the essay's implicit goal of equality, arguing that independence—being able to switch away from any lab's rules—is a more realistic and useful aim, and one commenter rejected the framing that cartel dictatorship or rogue AI are the only two options.

**Tags**: `#AI policy`, `#open access`, `#corporate control`, `#ethics`, `#society`

---

<a id="item-3"></a>
## [GPU-Accelerated JSON Parsing via Parallel Prefix Sums](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

A blog post titled "JSON Huang" presents an algorithm for parsing JSON on GPUs using parallel prefix sums and a monadic state machine, accompanied by a Rust library called `pleasant`. The author is working locally to make the parser outperform simdjson in both raw throughput and energy efficiency, using `graph.profile()` to guide optimizations. This work explores GPU acceleration for JSON parsing, a task traditionally dominated by CPU-based SIMD libraries like simdjson, and could open new avenues for high-throughput data processing in analytics and database systems. It also provides a clear educational explanation of how prefix sums enable parallel state machines, which is valuable for practitioners of parallel algorithm design. The algorithm relies on parallel prefix sums (scan) to compute state transitions in parallel, a technique commonly used in GPU programming to convert data-dependent parallelism into efficient parallel execution. However, for small documents, GPU overheads may outweigh gains, and benchmarks that account for data transfer costs are still needed to assess real-world performance.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**Background**: JSON parsing is typically performed on CPUs using SIMD instructions, with simdjson being a prominent library that parses JSON at gigabytes per second. Parallel prefix sum (also known as scan) is a fundamental building block in GPU computing that computes all-prefix-sums of an array in parallel, often used to enable parallel state machines. A monadic state machine is a functional programming construct that sequences stateful computations, which can be adapted for parallel parsing by using prefix sums to resolve state dependencies.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Prefix_sum">Prefix sum - Wikipedia</a></li>
<li><a href="https://developer.nvidia.com/gpugems/gpugems3/part-vi-gpu-computing/chapter-39-parallel-prefix-sum-scan-cuda">Chapter 39. Parallel Prefix Sum (Scan) with CUDA | NVIDIA Developer</a></li>
<li><a href="https://github.com/simdjson/simdjson">GitHub - simdjson/simdjson: Parsing gigabytes of JSON per ...</a></li>

</ul>
</details>

**Discussion**: The Hacker News discussion (461 points, 87 comments) shows strong interest in the algorithm, with praise for the clear explanation of prefix sums and monads. Commenters raise concerns about GPU transfer overheads for small documents and benchmark methodology, while one shares a competing implementation (StringZilla v6) with SIMD CPU and GPU backends, and another reports a 3.4–3.8× speedup using Apple Metal for selective search workloads.

**Tags**: `#gpu-computing`, `#json-parsing`, `#parallel-algorithms`, `#simd`, `#performance-optimization`

---

<a id="item-4"></a>
## [New Collision Attacks Cut 38-Step SHA-512 Cost to 2^53.58](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

Researchers have published new collision attacks on step-reduced SHA-512 that find 37- and 38-step collisions at a cost of 2^53.58, roughly 1,479 V100 GPU-hours, down from 2^99 a year earlier. The work also extends the methods to 38–39 steps of SHA-256, though full 80-step SHA-512 remains unbroken. The rapid drop in attack cost—from 28 steps in 2024 to practical 38-step collisions now—signals accelerating progress in hash cryptanalysis and raises questions about how much security margin SHA-2 retains. It matters to anyone relying on SHA-2 family hashes, from TLS and code signing to blockchain systems, even though deployed full-round SHA-512 is not at risk today. SHA-512 has 80 steps in total, so these attacks target a heavily weakened variant; cryptanalysis of SHA-2 conventionally uses the term "steps" where other algorithms say "rounds," with each SHA-2 round being a single step. The paper's authors include Hongbo Yu, a co-author of the 2005 MD5 and SHA-1 collision papers, and the attack cost of 2^53.58 is equivalent to about 1,479 V100-hours.

hackernews · quantumauditlab · Dec 27, 11:10 · [Discussion](https://news.ycombinator.com/item?id=51072633)

**Background**: SHA-512 is the 64-bit member of the NIST SHA-2 hash family (FIPS PUB 180-4), widely used for integrity checks, digital signatures, and password hashing. A collision attack finds two different inputs with the same hash output, which would undermine a hash function's security; for a 512-bit hash, a generic birthday attack costs about 2^256. Cryptanalysts study step-reduced versions to measure how much security margin remains before an attack reaches the full algorithm, and SHA-2 has resisted full attacks for 25 years, unlike MD5 and SHA-1 which fell within a decade of publication.

<details><summary>References</summary>
<ul>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA-512 | IACR Cryptology ePrint Archive</a></li>
<li><a href="https://news.ycombinator.com/item?id=51072633">New Collision Attacks on SHA-512 (37- and 38-step...) | Hacker News</a></li>
<li><a href="https://en.wikipedia.org/wiki/Hash_function_security_summary">Hash function security summary - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters broadly agreed the result is impressive but stressed that full 80-step SHA-512 is nowhere near broken, with one noting that 57-round attacks were already known and that the title could mislead readers into thinking AI had broken a fundamental algorithm. Several argued for "cryptomaxxing"—choosing larger keys and internal states—given that attacks keep improving and AI appears to be accelerating that progress, while others questioned why SHA-2 literature says "steps" instead of "rounds."

**Tags**: `#cryptography`, `#SHA-512`, `#collision-attacks`, `#hash-functions`, `#security`

---

<a id="item-5"></a>
## [Nvidia AI Chips Now Use 6–9% of Global EUV Capacity](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI estimates that Nvidia's AI chips consumed 6–9% of the world's EUV lithography capacity in 2026, up from roughly 1% in 2023. This marks a rapid increase in the share of the most advanced chipmaking capacity dedicated to AI hardware. The growing share means AI chip production will increasingly depend on how fast global EUV capacity can expand, making the AI hardware supply chain more capital-intensive and concentrated. This could affect pricing, availability, and the pace of AI infrastructure buildout across the industry. The estimate comes from Epoch AI and highlights that a large portion of EUV capacity is tied to high-bandwidth memory (HBM) production, which is primarily used in AI data centers. The analysis underscores that as Nvidia's share grows, AI chip output becomes more sensitive to global EUV capacity growth.

hackernews · acossta · Dec 27, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51073598)

**Background**: EUV lithography uses 13.5 nm extreme ultraviolet light to pattern intricate circuits on silicon wafers, enabling the most advanced semiconductor nodes. It is a highly complex and capital-intensive process, and ASML is the sole supplier of EUV lithography systems. High-bandwidth memory (HBM) is a stacked memory technology critical for AI accelerators, and its production also relies on advanced lithography capacity.

<details><summary>References</summary>
<ul>
<li><a href="https://epoch.ai/data-insights/nvidia-euv-capacity-share">Nvidia's AI chips use 6–9% of world EUV capacity, up from 1% ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/EUV_lithography">EUV lithography - Wikipedia</a></li>
<li><a href="https://explainx.ai/blog/nvidia-ai-chips-6-9-percent-world-euv-capacity-epoch-ai-december-2026">Nvidia EUV Capacity Share: 6-9% in 2026, Up From 1% ...</a></li>

</ul>
</details>

**Discussion**: Commenters highlighted that about 50% of EUV capacity goes to HBM manufacturing used solely by AI data centers, raising concerns about supply-chain concentration and the vulnerability of relying on a single Dutch company, ASML. Others noted that this capital-intensive wave makes startup innovation harder compared to commodity hardware, and questioned what consumes the remaining 91% of EUV capacity.

**Tags**: `#AI hardware`, `#semiconductor manufacturing`, `#EUV lithography`, `#Nvidia`, `#supply chain`

---

<a id="item-6"></a>
## [Armin Ronacher's Year-End Essay on Agentic Engineering and Open Source](https://simonwillison.net/2026/Dec/27/endings-and-beginnings/) ⭐️ 7.0/10

Armin Ronacher published a year-end essay titled "Endings and Beginnings" on December 27, 2026, arguing that agentic engineering is about to disrupt software communities across Python, Rust, and JavaScript. He warns that the people who have opted out of the AI conversation are precisely whose voices and experience are most needed to guide the transition. The essay is amplified by Simon Willison's endorsement and frames a central tension of the AI era: open source communities won the fight for freely available software under liberal licenses, but large language models trained on open information are now being enclosed by the companies that came first. It matters because it argues that opting out of the agentic engineering debate leaves the communities most affected without a seat at the table. Ronacher acknowledges that many communities see this change as an existential threat and that they are not wrong about the risks, yet he argues much of what is happening aligns with the values open source advocates originally fought for. He also notes that the coming reconfiguration of labor and the moral challenges involved make broad participation especially important.

rss · Simon Willison · Dec 27, 11:54

**Background**: Agentic engineering refers to the practice of using engineering expertise to orchestrate and oversee AI agents through the software development process, treating agents as tools rather than as the force building an entire codebase end-to-end. Armin Ronacher is the creator of widely used Python tools including Flask, Jinja, and Click, and has become a prominent commentator on coding agents. Simon Willison, who highlighted the essay, is a well-known developer and AI commentator.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ibm.com/think/topics/agentic-engineering">What is agentic engineering? - IBM</a></li>
<li><a href="https://www.langchain.com/blog/agentic-engineering-redefining-software-engineering">Agentic Engineering: How Swarms of AI Agents Are Redefining ...</a></li>
<li><a href="https://lucumr.pocoo.org/2026/1/18/agent-psychosis/">Agent Psychosis: Are We Going Insane? | Armin ...</a></li>

</ul>
</details>

**Tags**: `#agentic-engineering`, `#AI-agents`, `#open-source`, `#software-engineering`, `#commentary`

---

<a id="item-7"></a>
## [Tinyapps.org: Catalog of Sub-1.44MB Software for Windows and Mac](https://tinyapps.org/) ⭐️ 6.0/10

Tinyapps.org, a long-running curated catalog of software weighing 1.44MB or less, resurfaced on Hacker News and drew 67 comments. The site defines a tiny app as any application under 1.44MB, spanning entries from the 448-byte Tiny IDEA to the 1,400KB QNX Demo Disk. The discussion highlights a renewed interest in minimal-footprint software as a counterpoint to today's multi-hundred-megabyte applications, with developers sharing modern sub-1MB projects and historical anecdotes. It also serves as a practical reference for retro-computing enthusiasts and anyone building lightweight tools for constrained environments. The catalog is described by its maintainer as an aging collection that now functions mainly as an irregular tech blog and document vault, with categories covering system, file, network, graphics, and misc utilities. Notable entries include the 409KB OffByOne Web Browser with HTML 3.2 support, the 392KB DoubleKiller duplicate-file finder, and the 180KB Custom Addressbook; some links, such as the QNX Demo Disk, now point to the Wayback Machine because the original vendor removed them.

hackernews · _mpn_ · Dec 27, 13:45 · [Discussion](https://news.ycombinator.com/item?id=51073734)

**Background**: The 1.44MB threshold corresponds to the capacity of a high-density 3.5-inch floppy disk, which was the standard removable storage medium for PCs and Macs in the 1990s. In that era, software had to fit on one or a few floppies and be downloaded over slow modems, so developers optimized aggressively for size. Tinyapps.org preserves that ethos by cataloging well-made, self-contained applications that run without large dependencies.

<details><summary>References</summary>
<ul>
<li><a href="https://tinyapps.org/">tinyapps.org</a></li>
<li><a href="https://tinyapps.org/faq.html">tinyapps.org / FAQ tinyapps.org / file tinyapps.org / misc tinyapps.org / network tinyapps.org / graphics</a></li>
<li><a href="https://en.wikipedia.org/wiki/Floppy_disk">Floppy disk - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were largely nostalgic and enthusiastic: one developer shared milktea, a TUI framework for building sub-2MB native apps, while another recalled running a Windows 95 shareware newsletter in 1996–97 where most apps were under 2MB due to 28.8Kbps modems. Others contributed modern examples, including a 1.19MB 3D animation tool for Windows 98 and an 88KB WebAssembly game written in Odin, and noted that the site was discussed on Hacker News nine years earlier.

**Tags**: `#software-engineering`, `#minimalism`, `#retro-computing`, `#open-source`, `#developer-tools`

---

<a id="item-8"></a>
## [40th Chaos Communication Congress (40C3) Announced for December 2026](https://events.ccc.de/congress/2026/infos/startpage.html) ⭐️ 6.0/10

The Chaos Computer Club has published the official info page for the 40th Chaos Communication Congress (40C3), scheduled for 27–30 December 2026 at Hamburg Messe. The page provides livestream links, talk schedules, and community resources for the annual hacker conference. The Chaos Communication Congress is one of the largest and most influential hacker conferences in the world, alongside DEF CON, and its talks on security, cryptography, privacy, and digital rights often shape industry and policy discussions in Europe. The event's continued growth and community engagement highlight the enduring importance of open technical discourse. The congress will take place over four days (27–30 December 2026) at Hamburg Messe, with livestreams available via streaming.media.ccc.de/40c3. The event is organized by the Chaos Computer Club, Europe's largest association of hackers with 7,700 registered members.

hackernews · sebastian_z · Dec 27, 15:05 · [Discussion](https://news.ycombinator.com/item?id=51074580)

**Background**: The Chaos Communication Congress is an annual hacker conference organized by the Chaos Computer Club (CCC), a German association founded in 1981 that advocates for transparency, freedom of information, and digital rights. The congress has been held regularly at the end of each year since 1984, with the current 27–30 December schedule established in 2005. It features lectures and workshops on security, cryptography, privacy, and online freedom of speech, and is considered one of the largest events of its kind alongside DEF CON.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Chaos_Communication_Congress">Chaos Communication Congress</a></li>
<li><a href="https://en.wikipedia.org/wiki/Chaos_Computer_Club">Chaos Computer Club</a></li>
<li><a href="https://events.ccc.de/congress/2026/infos/startpage.html">40th Chaos Communication Congress</a></li>

</ul>
</details>

**Discussion**: Community members shared livestream links and recommended talks such as 'Routing ohne CPU,' 'Fuzzing is not dead,' and 'Formal verification in Lean,' while some expressed concern that the selection of interesting talks has become slimmer over the years. Others noted they would miss the event in person and rely on streams, and one user asked the NewPipie app team to improve video discovery for CCC content.

**Tags**: `#conference`, `#CCC`, `#security`, `#privacy`, `#community`

---

<a id="item-9"></a>
## [New stool test detects 90% of colorectal cancer cases](https://www.sciencedaily.com/releases/2026/12/261220230524.htm) ⭐️ 6.0/10

A new stool-based screening test for colorectal cancer reports a 90% sensitivity for detecting cancer cases, according to a news report that sparked discussion on Hacker News. Non-invasive stool tests can lower barriers to screening and reach people who avoid colonoscopy, but the 90% sensitivity is not a breakthrough compared with existing options like Cologuard (~94%) and the test does not detect or remove precancerous polyps. The test's 90% sensitivity falls short of Cologuard's roughly 94%, and unlike colonoscopy it cannot identify or remove precancerous polyps, meaning a positive result still requires follow-up colonoscopy and false positives can cause weeks of anxiety.

hackernews · brandonb · Dec 27, 18:46 · [Discussion](https://news.ycombinator.com/item?id=51076855)

**Background**: Colorectal cancer screening options include stool-based tests such as the fecal immunochemical test (FIT), which checks for hidden blood in the stool, and Cologuard, which detects altered DNA and blood abnormalities associated with cancer or precancerous polyps. Colonoscopy remains the definitive screening method because it can both visualize the bowel and remove precancerous polyps before they become cancerous. Stool tests are cheaper and easier to repeat at home but may miss some polyps and do not look inside the bowel.

<details><summary>References</summary>
<ul>
<li><a href="https://www.medicalnewstoday.com/articles/cologuard-for-cancer-screening">Cologuard for cancer screening: How it works and more</a></li>
<li><a href="https://medlineplus.gov/ency/patientinstructions/000704.htm">Fecal immunochemical test ( FIT ): MedlinePlus Medical Encyclopedia</a></li>
<li><a href="https://www.bassmedicalgroup.com/video-hub/difference-between-stool-test-colonoscopy">Stool Test vs Colonoscopy | Dr. Rishi Sharma</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed that colonoscopy remains superior because it removes precancerous polyps, with several saying they would rather get the scope than risk a false-positive home test. Others noted that government-mailed stool kits lower barriers to testing and are cheap, sensible public health policy, while some pointed out that a 90% sensitivity is worse than Cologuard's ~94%.

**Tags**: `#healthcare`, `#medical-testing`, `#cancer-screening`, `#public-health`, `#diagnostics`

---

<a id="item-10"></a>
## [Simon Willison: Coding Agents Slash Tolerance for Technical Debt](https://simonwillison.net/2026/Dec/27/hn-51072289/) ⭐️ 6.0/10

In a Hacker News comment on an interview with Colin Percival, Simon Willison said that since leaning heavily into coding agents, his tolerance for technical debt has dropped sharply. He noted that refactoring work like restructuring a method into a new class and updating tests, docs, and call sites can now be delegated as a quick, reviewable side quest. This observation reframes technical debt from a deliberate time trade-off into something that can be cheaply paid down on demand, which could change how developers and teams decide when to accept or fix debt. It also signals that AI-assisted development is shifting engineering culture toward higher code quality expectations rather than just faster feature delivery. The post is a brief personal anecdote rather than a data-backed study, and it is framed as a comment on a broader Hacker News discussion about Colin Percival's interview on disclosure, Tarsnap, and security debt. The key caveat is that the claim rests on Willison's individual experience with coding agents, not on measured team-level outcomes.

rss · Simon Willison · Dec 27, 10:05

**Background**: Technical debt is the accumulated cost of shortcuts taken in software design that must be paid back later through refactoring and maintenance. Coding agents are LLM-powered tools that can plan and act on a codebase using the same tools as a developer, such as an editor, terminal, or CI job. Colin Percival is the founder of Tarsnap and a longtime FreeBSD developer, and his interview discussed why fixes are hard to get accepted, released, and deployed.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2025/Jun/29/agentic-coding/">Agentic Coding : The Future of Software Development with Agents</a></li>
<li><a href="https://securityarsenal.com/blog/colin-percival-interview-govern-ai-coding-agents-and-reduce-security-debt-safely">Colin Percival Interview: Govern AI Coding Agents and Reduce ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Colin_Percival">Colin Percival - Wikipedia</a></li>

</ul>
</details>

**Discussion**: The linked Hacker News thread is described as a substantive discussion, and the broader sentiment around the comment is that coding agents make small refactors cheap enough to do routinely. Commenters also raised the counterpoint that producing a fix is not the same as getting it accepted, released, and deployed, which limits how much debt can actually be cleared.

**Tags**: `#technical-debt`, `#coding-agents`, `#AI-assisted-development`, `#software-engineering`, `#hacker-news`

---

<a id="item-11"></a>
## [Alex Chan Serves Read-Only Git Repos via Static Site Generator](https://simonwillison.net/2026/Dec/27/git-repos-static/) ⭐️ 5.0/10

Alex Chan migrated their public projects off GitHub by exploiting Git's dumb HTTP protocol, which allows a read-only repository to be served as plain static files over HTTP. The approach lets a static site generator publish browsable, clonable Git repositories without any dedicated Git server. It offers a practical, low-cost path to self-hosting public open-source projects without relying on GitHub or running a full Git server, which appeals to developers concerned about platform dependence and hosting costs. The technique also shows that Git's older, rarely used dumb protocol still has real value for simple read-only distribution. The dumb protocol is fully read-only and works by having git clone issue ordinary HTTP requests for the repository's static files, so it cannot accept pushes or support private access. Because it is hard to secure or make private, most cloud and on-premises Git hosts refuse to use it, making static hosting one of the few natural fits.

rss · Simon Willison · Dec 27, 12:25

**Background**: Git can transfer data between repositories in two main ways: the "smart" protocol, which uses a dedicated server process, and the "dumb" protocol, which simply serves the repository's internal files as static content over HTTP. In the dumb protocol, git clone fetches those files with a series of HTTP requests and reconstructs the repository locally. It is rarely used today because it offers no write access and is difficult to secure, but it remains a legitimate way to publish read-only repositories on any static web host.

<details><summary>References</summary>
<ul>
<li><a href="https://git-scm.com/book/en/v2/Git-Internals-Transfer-Protocols">Git - Transfer Protocols</a></li>
<li><a href="https://echowritescode.dev/post/the-git-dumb-protocol-is-neat">The Git " Dumb " Protocol Is Neat | Echo Writes Code</a></li>
<li><a href="https://to1ne.github.io/git-scm.com/book/en/v2/Git-on-the-Server-The-Protocols">Git - The Protocols</a></li>

</ul>
</details>

**Tags**: `#git`, `#static-site-generators`, `#open-source`, `#self-hosting`, `#web-hosting`

---