---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 14 items, 14 important content pieces were selected

---

1. [Chrome to Stop Trusting ECDSA P-256 CA Keys by 2027](#item-1) ⭐️ 8.0/10
2. [Engineer quits Big Tech to build physics engine with AI agents](#item-2) ⭐️ 8.0/10
3. [How Far Behind Are Open-Weight Models? A Technical Analysis](#item-3) ⭐️ 8.0/10
4. [Qwen Releases Qwen4-35B-A3B Open-Weight MoE Model](#item-4) ⭐️ 8.0/10
5. [Cloudflare commits to full post-quantum cryptography by 2027](#item-5) ⭐️ 8.0/10
6. [Tailscale v1.106 adds post-quantum key exchange to WireGuard VPN](#item-6) ⭐️ 8.0/10
7. [MiniMax-M4: Open-Weight Multimodal MoE with 2.74T Parameters](#item-7) ⭐️ 8.0/10
8. [OpenEuroLLM Releases Prelude 9B Fully Open Model](#item-8) ⭐️ 8.0/10
9. [Essay on 'Intellectual Debt' from Generative AI Sparks Debate](#item-9) ⭐️ 7.0/10
10. [Superlogical launches Rex terminal workspace to general availability](#item-10) ⭐️ 7.0/10
11. [Unmodified 748B DeepSeek-v4.1-Flash runs on a single RTX 4090 via RAM offloading](#item-11) ⭐️ 7.0/10
12. [Laravel for COBOL: A Humorous Integration Project Sparks Discussion](#item-12) ⭐️ 6.0/10
13. [Datasette tutorial covers table creation, data entry, and new label column](#item-13) ⭐️ 6.0/10
14. [datasette-graphql 3.1a0 adds auth-aware GraphQL queries](#item-14) ⭐️ 5.0/10

---

<a id="item-1"></a>
## [Chrome to Stop Trusting ECDSA P-256 CA Keys by 2027](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Google announced that Chrome will stop trusting Certification Authority (CA) keys using ECDSA P-256 (secp256r1) as of March 15, 2027, and outlined its plans for transitioning to post-quantum cryptography. This policy change affects all websites whose certificate chains include a P-256 CA key, forcing them to migrate to alternative algorithms and potentially accelerating the industry-wide shift to post-quantum cryptography. Affected sites must obtain replacement certificates whose chains contain no P-256 CA key before the deadline, ideally issued under a CA following the CNSA 1.0 algorithm suite; the announcement also references post-quantum transition plans, though specific hybrid algorithms like X25519MLKEM768 are being adopted by browsers.

hackernews · arwt · Dec 4, 05:16 · [Discussion](https://news.ycombinator.com/item?id=50756729)

**Background**: ECDSA P-256 is an elliptic curve digital signature algorithm widely used in TLS certificates for its strong security and small key size. Certificate authorities (CAs) are trusted entities that issue digital certificates, and browsers like Chrome maintain a trust store of CA keys; if a CA key is distrusted, any certificate chain anchored to it becomes invalid. Post-quantum cryptography (PQC) refers to algorithms designed to resist attacks from future quantum computers, and hybrid approaches combine classical and PQC algorithms for transition security.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html">Google Chrome to Distrust P-256 CA Keys in March 2027 Amid ...</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>

</ul>
</details>

**Discussion**: Commenters linked the announcement to a rumor from Bruce Schneier that ECC P-256 may have been broken, sparking speculation about curve security. Others noted Firefox's comparable post-quantum transition plan, questioned why browsers converge on X25519MLKEM768 instead of NSA-recommended P-384 and MLKEM-1024, and highlighted the difficulty of updating certificates in IoT and industrial systems.

**Tags**: `#HTTPS`, `#TLS`, `#post-quantum cryptography`, `#Chrome`, `#certificate authorities`

---

<a id="item-2"></a>
## [Engineer quits Big Tech to build physics engine with AI agents](https://drawsolve.com/blog/building-with-ai) ⭐️ 8.0/10

A mechanical engineer with 23 years of hardware experience left Big Tech in April to build a first-principles engineering physics engine solo using LLM coding agents. Over 1,000 sessions and ~300k lines of code, he found that newer frontier models made most of his 5-month, 89-step pipeline obsolete within two weeks, allowing him to refactor down to 15 steps and delete ~100k lines while improving the engine. This first-hand account shows how quickly LLM coding agents are advancing and how they can enable a single domain expert to build complex software that previously required a team. It also highlights the mental load of agentic development and raises questions about the value of human expertise and software in an AI-driven world. The author emphasizes the challenge of preventing architectural drift across 1,000+ agent sessions and the importance of defining clear boundaries between the LLM (which formulates symbolic residual equations) and the deterministic solver (which handles all math and goal-seeking). The test suite is about 75% the size of the product, indicating a strong focus on validation.

hackernews · James_Stryker_D · Dec 4, 00:55 · [Discussion](https://news.ycombinator.com/item?id=50754860)

**Background**: LLM coding agents are AI systems that can autonomously write, refactor, and debug code given high-level instructions. A physics engine is software that simulates physical systems, often using numerical methods to solve equations of motion. The author's approach combines LLM-generated symbolic equations with a deterministic solver, leveraging the strengths of both AI and traditional computation.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/kaushikb11/awesome-llm-agents">GitHub - kaushikb11/awesome-llm-agents: A curated list of ... How to Run a Local AI Coding Agent (2026): Ollama + VS Code Setup GitHub - Prat011/awesome-llm-skills: A curated list of ... A Practical Guide to Building AI Agents | OpenAI LLM Agent Benchmarks (December 2026): 133 Agentic Evals ...</a></li>
<li><a href="https://dev.to/mnemehq/architectural-drift-is-the-silent-tax-on-ai-assisted-development-2i81">Architectural drift is the silent tax on AI - assisted development</a></li>

</ul>
</details>

**Discussion**: Commenters resonated with the mental load of agentic coding, with some noting that the original scaffolding was not wasted as it provided context for later AI improvements. Others debated whether the value of software is diminished by AI, since similar results might be achieved with fewer engineers and licenses using AI tools.

**Tags**: `#AI-assisted coding`, `#LLM agents`, `#software engineering`, `#physics engine`, `#career change`

---

<a id="item-3"></a>
## [How Far Behind Are Open-Weight Models? A Technical Analysis](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka published a blog post analyzing the performance gap between open-weight AI models and closed frontier models, which sparked a lively Hacker News discussion with 679 points and 539 comments. This analysis is significant because it quantifies how closely open models are catching up to proprietary ones, which affects decisions about model adoption, cost, and innovation in the AI ecosystem. The discussion highlights that open models may lag by 6-7 months according to some estimates, and commenters note issues like benchmark gaming, asymmetric information advantages of closed labs, and the practical utility of older models with proper guardrails.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**Background**: Open-weight models are AI models whose learned parameters (weights) are publicly released, allowing anyone to download and run them locally. Closed models, like those from OpenAI or Anthropic, are accessible only via API and keep their weights proprietary. Benchmarks such as MMLU and GPQA are standardized tests used to compare model capabilities, but they can be gamed if models are trained on them.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Open_weights">Open weights - Wikipedia</a></li>
<li><a href="https://hai.stanford.edu/ai-definitions/what-is-an-open-weight-model">What is an Open-Weight Model? - Stanford HAI</a></li>
<li><a href="https://sentryml.com/posts/llm-benchmarks/">LLM Benchmarks Explained : What the Numbers Mean and Miss</a></li>

</ul>
</details>

**Discussion**: Commenters expressed skepticism about benchmark comparisons, with some arguing that older models are adequate for many tasks and that the 'race' mindset is counterproductive. Others noted the asymmetric information dynamics and the practical cost advantages of open models, while some questioned the reliability of benchmarks due to potential gaming.

**Tags**: `#open-weight-models`, `#LLM-benchmarks`, `#AI-research`, `#open-source-AI`, `#model-comparison`

---

<a id="item-4"></a>
## [Qwen Releases Qwen4-35B-A3B Open-Weight MoE Model](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Qwen has released Qwen4-35B-A3B, a new open-weight Mixture-of-Experts model with 35 billion total parameters and approximately 3 billion activated parameters, featuring a native 1,048,576-token context window and multimodal capabilities. The release quickly gained traction on Hacker News, drawing 731 points and 165 comments within hours. This model brings high-end open-weight capabilities to a size that can run on consumer or small-business hardware, potentially enabling a new wave of local inference and fine-tuning projects similar to the ecosystem that grew around Qwen3.8-27B. Its strong benchmark performance and multimodal support make it a compelling option for developers seeking capable, self-hosted AI without relying on cloud APIs. According to vLLM recipes, the model includes 20B N-gram embeddings and a 2B MTP module, and it scores 25 on the Artificial Analysis Intelligence Index v5.0.2, slightly below Mistral Large 4 (26) and Qwen3.8-Flash-Next (28). Community members report that NVFP4 quantization incurs accuracy loss within measurement error, and Unsloth has released quantized GGUF weights for local use.

hackernews · Philpax · Dec 4, 02:12 · [Discussion](https://news.ycombinator.com/item?id=50755448)

**Background**: Mixture-of-Experts (MoE) is an architecture that activates only a subset of a model's parameters for each input, allowing large total parameter counts while keeping inference costs low. Open-weight models like those from Qwen are released with downloadable weights, enabling local deployment, fine-tuning, and community experimentation. Local inference refers to running these models on one's own hardware (e.g., GPUs) rather than through cloud APIs, which offers privacy, cost control, and customization.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/Qwen/Qwen4-35B-A3B">Qwen/Qwen4-35B-A3B · Hugging Face</a></li>
<li><a href="https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B">Qwen/Qwen4-35B-A3B | vLLM Recipes</a></li>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/qwen4-35b-a3b">Alibaba Cloud Model Studio:qwen4-35b-a3b</a></li>

</ul>
</details>

**Discussion**: Commenters shared hands-on benchmarks: one reported 438 tokens/s on an RTX 6000 MaxQ 96GB with NVFP4 quantization, while another noted over 100 tokens/s for a single client on an RTX 6000. Some praised its coding and image-to-HTML capabilities, with one calling it the first local model to impress in such tasks, though others noted it falls short of Qwen3.8-Flash-Next in complex prompt adherence. Overall sentiment is enthusiastic, with many seeing potential for a finetuning ecosystem similar to that of Qwen3.8-27B.

**Tags**: `#LLM`, `#Qwen`, `#open-weight models`, `#AI benchmarks`, `#local inference`

---

<a id="item-5"></a>
## [Cloudflare commits to full post-quantum cryptography by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare announced that all its products and internal infrastructure will be fully post-quantum by 2027, and it will mandate that critical vendors use post-quantum cryptography to protect its data. As one of the largest web infrastructure and CDN providers, Cloudflare's move will accelerate the industry-wide transition to post-quantum cryptography and affect countless websites and services that rely on its network. The plan includes making Cloudflare Tunnel post-quantum and extending post-quantum protection to origin connections, though full details on algorithm choices and migration timelines are still emerging.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**Background**: Post-quantum cryptography refers to cryptographic algorithms designed to resist attacks from future quantum computers, which could break widely used schemes like RSA and elliptic curve cryptography using Shor's algorithm. NIST has been standardizing post-quantum algorithms, and organizations are increasingly urged to transition to them to prevent 'harvest now, decrypt later' attacks.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://csrc.nist.gov/pubs/ir/8547/ipd">IR 8547, Transition to Post-Quantum Cryptography Standards | CSRC Joint statement on transition to post-quantum cryptography ... NIST Report Provides Guidelines for Transition to Post ... Accelerating Mozilla's post-quantum cryptography transition NSA Advises Immediate Transition to Post-Quantum Cryptography ... Preparing for the Post-Quantum Era: A Call to Action - CISA Post-Quantum Cryptography Initiative - CISA</a></li>
<li><a href="https://openai.com/index/joint-statement-post-quantum-cryptography/">Joint statement on transition to post-quantum cryptography ...</a></li>

</ul>
</details>

**Discussion**: Commenters expressed healthy skepticism, questioning whether post-quantum algorithms will resist AI-driven cryptanalysis and whether the rush is premature given immature standards. Others emphasized the need for decentralization and warned against complacency for those not using Cloudflare.

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#security`, `#quantum computing`, `#web infrastructure`

---

<a id="item-6"></a>
## [Tailscale v1.106 adds post-quantum key exchange to WireGuard VPN](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 introduces post-quantum key exchange to its WireGuard-based VPN, providing protection against harvest-now-decrypt-later attacks. This is a significant practical step toward quantum resistance for a widely-used VPN tool, as it mitigates the risk of encrypted traffic being stored today and decrypted by future quantum computers. The implementation provides a quantum-resistant ephemeral key exchange but does not make all security properties of WireGuard's Noise handshake quantum-resistant; the exchange is theoretically vulnerable to man-in-the-middle attacks, which are outside the scope of harvest-now-decrypt-later threats.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**Background**: Post-quantum cryptography (PQC) refers to cryptographic algorithms designed to be secure against attacks by quantum computers. Harvest-now-decrypt-later (HNDL) is an attack where adversaries capture encrypted data today and store it until a future quantum computer can break the key exchange. WireGuard is a modern, open-source VPN protocol that uses state-of-the-art cryptography like the Noise protocol framework and Curve25519.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography - Wikipedia</a></li>
<li><a href="https://qsentinel.com/knowledge-base/post-quantum/harvest-now-decrypt-later-the-quantum-threat-you-face-today/">Harvest Now Decrypt Later : The Quantum Threat You Face Today</a></li>
<li><a href="https://www.wireguard.com/">WireGuard : fast, modern, secure VPN tunnel</a></li>

</ul>
</details>

**Discussion**: Commenters generally praised Tailscale for this practical step, with tptacek noting that the quantum resistance applies to the ephemeral key exchange but not to MITM protection, which is acceptable for HNDL. Others highlighted use cases like tunneling non-PQC-ready apps and mentioned alternatives like OpenZiti and NetBird, while some criticized the privacy banner.

**Tags**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#VPN`, `#security`

---

<a id="item-7"></a>
## [MiniMax-M4: Open-Weight Multimodal MoE with 2.74T Parameters](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax released MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts model with 2.74 trillion total parameters, 66 billion active parameters per token, and a 1-million-token context window. The model achieves 3x the throughput of Kimi K3.1 on NVIDIA GB300 when deployed on Huawei's 950DT chips at 100 tokens per second, despite the 950DT having only 50% of the GB300's HBM capacity and 13% of its compute. This release demonstrates that open-weight models can achieve significant serving efficiency on domestic Chinese chips, potentially reducing reliance on NVIDIA hardware for large-scale AI inference. The claimed 3x throughput advantage on Huawei chips could shift cost dynamics in the AI industry and intensify competition in the AI chip market. The model's technical report is noted for its breadth and depth, particularly in reinforcement learning, and community members have highlighted its detailed documentation. However, some users have raised concerns about potential benchmark overfitting, citing past experiences with MiniMax M2 and M3 not holding up in real-world use.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**Background**: Mixture-of-Experts (MoE) is a neural network architecture where only a subset of parameters (experts) is activated per token, reducing computational cost while maintaining high capacity. MiniMax is a Chinese AI company that has previously released models like M2 and M3. Huawei's Ascend chips are domestic alternatives to NVIDIA GPUs, and their performance for LLM inference has been a topic of interest as Chinese companies seek to reduce dependence on US hardware.

<details><summary>References</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax-AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://openrouter.ai/minimax/minimax-m4">MiniMax M 4 - API Pricing & Benchmarks | OpenRouter</a></li>

</ul>
</details>

**Discussion**: Community reactions are mixed: some express amazement at the cost efficiency on Huawei chips, suggesting it validates concerns about NVIDIA's dominance, while others caution about benchmark overfitting based on past MiniMax models. The technical report received praise for its detail, and users shared experiences testing the model's reasoning levels via OpenRouter.

**Tags**: `#LLM`, `#Mixture-of-Experts`, `#multimodal`, `#open-weight`, `#Huawei`

---

<a id="item-8"></a>
## [OpenEuroLLM Releases Prelude 9B Fully Open Model](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

OpenEuroLLM has released Prelude 9B, a 9-billion-parameter multilingual dense base model trained on 1,024 GPUs over 10 trillion tokens, with the base model, pre- and post-anneal checkpoints, intermediate checkpoints, training data, code, and W&B logs all under Apache 2.0. This release is a significant transparency milestone for open-source AI, as it provides full observability into the training process and could foster reproducibility and trust in European AI development. The model is text-only and multilingual, with an instruct version pending; a 32B model is in progress and its training progress can be monitored on Hugging Face Spaces.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**Background**: OpenEuroLLM is a European consortium building open large language models, funded by the European High-Performance Computing Joint Undertaking (EuroHPC JU) and backed by supercomputers like Leonardo and LUMI. Fully open models release not only weights but also training data, code, and logs, enabling full reproducibility and scrutiny, unlike models that only open-source their weights.

<details><summary>References</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM</a></li>
<li><a href="https://www.startuphub.ai/ai-news/ai-research/2026/openeurollm-opens-its-first-model-prelude-9b">OpenEuroLLM opens its first model, Prelude 9B | StartupHub.ai</a></li>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B - OpenEuroLLM</a></li>

</ul>
</details>

**Discussion**: Commenters generally welcome the release as a genuine open-source effort with full observability, but some express skepticism about the limited impact of such initiatives and suspect funding motives, while others see it as an important signal that Europe is catching up.

**Tags**: `#LLM`, `#open-source`, `#Europe`, `#AI research`, `#model training`

---

<a id="item-9"></a>
## [Essay on 'Intellectual Debt' from Generative AI Sparks Debate](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

Noema Magazine published an essay introducing the concept of 'intellectual debt'—the hidden cost of relying on generative AI for thinking and problem-solving—which sparked a Hacker News discussion with 151 comments. As generative AI becomes ubiquitous in knowledge work, understanding the trade-off between efficiency gains and the erosion of deep understanding is crucial for developers, researchers, and organizations. The essay draws on Joan Didion's idea that writing is how we discover what we think, suggesting that outsourcing cognitive work to AI may weaken our ability to reason and maintain technical judgment.

hackernews · theanonymousone · Dec 4, 07:24 · [Discussion](https://news.ycombinator.com/item?id=50757517)

**Background**: Intellectual debt is analogous to technical debt: shortcuts in understanding accumulate and must eventually be repaid, often with interest, when systems fail or require deep debugging. Cognitive offloading, the use of external tools to reduce mental load, is beneficial in moderation but can lead to dependency and skill atrophy when overused.

<details><summary>References</summary>
<ul>
<li><a href="https://www.accenture.com/en/insights/consulting/build-tech-balance-debt">Managing technical debt in the age of generative AI . Learn more.</a></li>
<li><a href="https://arxiv.org/abs/2506.08872">[2506.08872] Your Brain on ChatGPT: Accumulation of Cognitive Debt ...</a></li>
<li><a href="https://evidencebased.education/resource/cognitive-offloading-what-is-it-and-why-is-it-important-2/">Cognitive Offloading : What is it and why is it important?</a></li>

</ul>
</details>

**Discussion**: Commenters generally agreed that while delegating coding tasks to AI is acceptable, delegating technical decision-making is risky. Some shared anecdotes of rejecting AI-generated code that the author couldn't explain, and others noted that AI can also help manage technical debt, coining the term 'technical dividends'.

**Tags**: `#generative-ai`, `#intellectual-debt`, `#software-engineering`, `#cognitive-offloading`, `#hacker-news`

---

<a id="item-10"></a>
## [Superlogical launches Rex terminal workspace to general availability](https://www.superlogical.com/updates/rex-available-to-everyone) ⭐️ 7.0/10

Superlogical has released Rex, a terminal-based workspace and multiplexer, to general availability for all users. The launch was announced on Hacker News by co-founder Mitchell Hashimoto (mitchellh), where it received 885 points and 302 comments. Rex aims to combine terminal emulation, multiplexing, and workspace features into a single tool, potentially simplifying workflows for developers who currently juggle multiple terminals and tmux sessions. Its launch by a well-known developer and the intense community discussion highlight strong interest in rethinking terminal productivity tools. Rex is built on libghostty, the terminal emulator library from Ghostty, and offers native tabs/splits, persistent sessions, and an iOS app. However, it is not open source, which raised concerns about trust and security among commenters.

hackernews · kylebarron · Dec 3, 17:20 · [Discussion](https://news.ycombinator.com/item?id=50749139)

**Background**: A terminal multiplexer like tmux allows multiple terminal sessions to be accessed in a single window, and sessions can be detached and reattached later, surviving dropped connections. Ghostty is a fast, cross-platform terminal emulator that uses platform-native UI and GPU acceleration, and its libghostty library enables embedding terminal functionality. Superlogical, founded by Mitchell Hashimoto (creator of Ghostty and co-founder of HashiCorp), aims to build a unified system for interactive, automatic, and production work, starting with a terminal multiplexer.

<details><summary>References</summary>
<ul>
<li><a href="https://www.superlogical.com/">Superlogical</a></li>
<li><a href="https://www.bitdoze.com/superlogical-rex/">Superlogical Rex : Ghostty Creator's Terminal Multiplexer</a></li>
<li><a href="https://ghostty.org/">Ghostty</a></li>

</ul>
</details>

**Discussion**: Commenters expressed both enthusiasm and skepticism: some praised Rex's snappy experience and iOS app as improvements over Ghostty and tmux, while others questioned its value proposition and raised security concerns about using a non-open-source terminal. The founder responded to FAQs, and users requested features like option+click cursor placement.

**Tags**: `#terminal`, `#developer-tools`, `#product-launch`, `#open-source`, `#Hacker News`

---

<a id="item-11"></a>
## [Unmodified 748B DeepSeek-v4.1-Flash runs on a single RTX 4090 via RAM offloading](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 7.0/10

A blog post from Axel Labs demonstrates running the full, unmodified 748B-parameter DeepSeek-v4.1-Flash model on a single consumer RTX 4090 GPU by offloading most of the model to system RAM. The setup reportedly relies on roughly 500GB of RAM to hold the model weights outside VRAM. This demonstrates that even trillion-scale-class models can technically run on consumer hardware, which could broaden access to frontier open models for researchers and small teams. However, the massive RAM requirement and likely slow inference speed limit its practical value compared to multi-GPU or quantized alternatives. The approach uses extensive RAM offloading, meaning model weights are stored in system memory and streamed to the GPU as needed, which introduces significant latency. The blog does not appear to report token throughput, and the practicality hinges on having hundreds of gigabytes of RAM, which can cost tens of thousands of dollars.

hackernews · bobbitybobob · Dec 3, 20:30 · [Discussion](https://news.ycombinator.com/item?id=50751970)

**Background**: DeepSeek-v4.1-Flash is the smallest model in DeepSeek's new architecture family, featuring native visual understanding and an asymmetric structure; Hugging Face lists it at 763B parameters. Large language models normally must fit entirely in GPU VRAM to run efficiently, and the RTX 4090 has only 24GB. RAM offloading is a technique that keeps model weights or KV cache in CPU memory and transfers them to the GPU on demand, enabling models larger than VRAM to run at the cost of speed.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash">deepseek-ai/DeepSeek-V4.1-Flash · Hugging Face</a></li>
<li><a href="https://www.deepseek.com/en/news/deepseek-v4-1-flash/">DeepSeek | Introducing DeepSeek-V4.1-Flash: smarter, faster ...</a></li>
<li><a href="https://www.techreviewer.com/tech-specs/nvidia-rtx-4090-gpu-for-llms/">Is the GeForce RTX 4090 Good for Running LLMs? - TechReviewer RTX 4090 24GB Local LLM (2026): Runs 32B at est. 39 tok/s Running LLMs on NVIDIA GeForce RTX 4090: What You Can Run Best AI Models for the RTX 4090 (2026): Use All 24GB Running LLMs on NVIDIA RTX 4090: What You Can Run GPU Guide for LLM Deployment - RTX 4090 to A100 Benchmarks (2026) RTX 4090 LLM Benchmarks: Performance Across 4K – 131K Context ...</a></li>

</ul>
</details>

**Discussion**: Commenters were impressed by the technical feat but skeptical of its practicality, with one noting it requires '~$20k worth of RAM' and another calling for serious NVMe offloading optimizations instead. Several shared their own setups: one runs a quantized DeepSeek 4.1 Flash at ~300 tok/s on a multi-GPU server for medium teams, while another with dual 3090s and 4090s plus 512GB RAM gets only 40 tok/s decode. Others suggested the RTX 5090 as a better target for KV cache optimization and wished for full-quality inference with only 128GB of RAM.

**Tags**: `#LLM inference`, `#hardware optimization`, `#DeepSeek`, `#RAM offloading`, `#consumer GPU`

---

<a id="item-12"></a>
## [Laravel for COBOL: A Humorous Integration Project Sparks Discussion](https://github.com/pihedy/laravel-cobol) ⭐️ 6.0/10

A GitHub project called 'laravel-cobol' has been created to integrate the Laravel PHP framework with COBOL, generating amused and insightful discussion on Hacker News. This project highlights the ongoing relevance of legacy systems like COBOL and the challenges of modernizing them, while also serving as a humorous commentary on the lengths developers will go to bridge old and new technologies. The project includes a benchmark table, which commenters noted showed a p99 latency of ~700 ms for a single Laravel route, possibly due to PHP running without OPcache or on the dev server.

hackernews · choult · Dec 3, 16:37 · [Discussion](https://news.ycombinator.com/item?id=50748433)

**Background**: Laravel is a popular open-source PHP web framework known for its elegant syntax and rapid development capabilities. COBOL is a compiled English-like programming language designed for business use, still widely used in mainframe systems for large-scale transaction processing, especially in finance and government. Legacy system modernization involves updating these outdated systems to modern platforms, which can be a complex and lengthy process.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/COBOL_programming_language">COBOL programming language</a></li>
<li><a href="https://en.wikipedia.org/wiki/Software_modernization">Software modernization - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters found the project humorous, with some sharing personal experiences maintaining COBOL systems. Others pointed out that COBOL has evolved with object-oriented features in recent standards, and one noted the benchmark results seemed unrealistic for production PHP.

**Tags**: `#Laravel`, `#COBOL`, `#legacy systems`, `#web frameworks`, `#humor`

---

<a id="item-13"></a>
## [Datasette tutorial covers table creation, data entry, and new label column](https://simonwillison.net/2026/Dec/3/creating-tables-and-data-entry/) ⭐️ 6.0/10

Simon Willison released a video tutorial (Day 3 of Datasette Advent) demonstrating how to create tables, insert and update data, alter tables, and set up foreign key and many-to-many relationships in Datasette. The video highlights the new ability to set a table's "label column," a feature added in Datasette 1.0a47 that lets Datasette know which columns to use when summarizing a related record. This tutorial makes Datasette's data entry and relationship modeling capabilities more accessible, helping users move beyond read-only exploration to actively building and maintaining SQLite-backed datasets. The label column feature improves the usability of relational data by providing human-readable summaries in linked tables. The video uses the command `uvx --pre datasette sightings.db --create --root` to launch Datasette without prior installation; `--pre` fetches the latest alpha, `--create` initializes the database if missing, and `--root` provides a root login URL for full permissions. The label column setting is available in Datasette 1.0a47 and later.

rss · Simon Willison · Dec 3, 23:59

**Background**: Datasette is an open-source tool for exploring and publishing data, typically backed by SQLite databases. It allows users to browse tables, run SQL queries, and interact with data through a web interface. The label column feature is part of the upcoming 1.0 release, which introduces improvements for data editing and relationship management. uvx is a command from the uv Python package manager that runs CLI tools in isolated environments without permanent installation.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.astral.sh/uv/reference/cli/">Commands | uv - Astral</a></li>
<li><a href="https://pydevtools.com/handbook/reference/uvx/">uvx: Run Python CLI Tools in Isolated Environments</a></li>
<li><a href="https://sqlite.work/resolving-sqlite-foreign-key-errors-and-managing-many-to-many-relationships/">Resolving SQLite Foreign Key Errors and Managing Many - to - Many ...</a></li>

</ul>
</details>

**Tags**: `#Datasette`, `#SQLite`, `#data-entry`, `#tutorial`, `#open-source`

---

<a id="item-14"></a>
## [datasette-graphql 3.1a0 adds auth-aware GraphQL queries](https://simonwillison.net/2026/Dec/3/datasette-graphql/) ⭐️ 5.0/10

datasette-graphql 3.1a0 now runs GraphQL queries as the signed-in actor, enabling access to authenticated instances and tables via cookie or API token. It also upgrades the bundled GraphiQL from 1.5.1 to 4.1.2 and fixes endpoint handling when Datasette runs with a base_url, including in Datasette Lite. This release makes the GraphQL API usable on protected Datasette instances, expanding its applicability to private or authenticated datasets. The Datasette Lite compatibility also enables shareable live demos of GraphQL queries without running a dedicated server. The plugin now requires Datasette 1.0a47 or later. GraphiQL was bumped to 4.1.2 but not to versions 5 or 6 because those switch from CodeMirror to Monaco, which lacks a good mobile experience.

rss · Simon Willison · Dec 3, 19:04

**Background**: Datasette is an open-source tool for exploring and publishing data, typically SQLite databases, and datasette-graphql is a plugin that automatically exposes a GraphQL API for those databases. GraphiQL is an in-browser IDE for writing and testing GraphQL queries. Datasette Lite is a version of Datasette that runs entirely in the browser using Pyodide, a Python runtime compiled to WebAssembly.

<details><summary>References</summary>
<ul>
<li><a href="https://datasette.io/plugins/datasette-graphql">datasette-graphql - a plugin for Datasette</a></li>
<li><a href="https://lite.datasette.io/">Datasette Lite</a></li>
<li><a href="https://github.com/simonw/datasette-lite">GitHub - simonw/datasette-lite: Datasette running in your ...</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#graphql`, `#release-notes`, `#authentication`, `#open-source`

---