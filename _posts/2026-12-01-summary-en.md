---
layout: default
title: "Horizon Summary: 2026-12-01 (EN)"
date: 2026-12-01
lang: en
---

> From 16 items, 15 important content pieces were selected

---

1. [Dario Amodei's Part 2 Essay Calls for Pacing Frontier AI](#item-1) ⭐️ 9.0/10
2. [Anthropic Finds Theoretical Quantum Speedup Against Structured Lattice Cryptography](#item-2) ⭐️ 8.0/10
3. [Anthropic Releases 283-Page Lean 4 Formalization of Quantum Lattice Algorithms](#item-3) ⭐️ 8.0/10
4. [USB2Shell Exploit Gains Root on Linux via Malicious USB Device](#item-4) ⭐️ 8.0/10
5. [Homomorphic encrypted Llama 3.1 8B runs at 1.7 tokens per second](#item-5) ⭐️ 8.0/10
6. [OpenAI Proposes Superintelligence Limits and Safety Gates](#item-6) ⭐️ 8.0/10
7. [Netflix's GlowNet AI upscales low-fidelity media to production-grade HDR](#item-7) ⭐️ 8.0/10
8. [Cloudflare Releases Open-Weight Clairic Document Extraction Models](#item-8) ⭐️ 7.0/10
9. [Hetzner launches EU-hosted LLM inference API](#item-9) ⭐️ 7.0/10
10. [Cloudflare: Post-Quantum Cryptography Still Safe Despite New Cryptanalysis](#item-10) ⭐️ 7.0/10
11. [Best Buy Reverses Course, Will Sell 4K UHD Discs Again](#item-11) ⭐️ 6.0/10
12. [Redheads' MC1R Mutation Linked to Higher Anesthesia Needs](#item-12) ⭐️ 6.0/10
13. [CrowdGPT: Collaborative AI Training on Consumer GPUs Sparks Debate](#item-13) ⭐️ 6.0/10
14. [Advent of Puzzles launches 25 daily logic puzzles for December](#item-14) ⭐️ 6.0/10
15. [Simon Willison builds Week Progress dashboard to track Claude Code usage](#item-15) ⭐️ 3.0/10

---

<a id="item-1"></a>
## [Dario Amodei's Part 2 Essay Calls for Pacing Frontier AI](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 9.0/10

Dario Amodei published 'We Must Pace the Frontier, Part 2,' a follow-up essay arguing that AI progress should be deliberately slowed so safety measures can keep up, and outlining a three-step plan plus early legislative principles for frontier AI. As CEO of Anthropic, one of the leading frontier labs, Amodei's proposal carries significant weight in AI policy debates and could influence how governments and companies approach regulation and competitive dynamics. The essay suggests requiring frontier AI companies to grant embedded evaluators employee-like access to independently assess safety practices, and it outlines five principles for legislation including risk assessment requirements and testing.

hackernews · denysvitali · Nov 30, 13:35 · [Discussion](https://news.ycombinator.com/item?id=50699609)

**Background**: Frontier AI models are the most advanced systems at the leading edge of capability, typically developed by a small number of labs such as Anthropic, OpenAI, and Google DeepMind. AI existential risk refers to the possibility that advanced AI could cause human extinction or an irreversible collapse of humanity's long-term potential, a concern highlighted by surveys showing many AI researchers assign a non-trivial probability to extremely negative outcomes.

<details><summary>References</summary>
<ul>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">Dario Amodei — We Must Pace the Frontier , Part 2</a></li>
<li><a href="https://en.wikipedia.org/wiki/Existential_risk_from_artificial_intelligence">Existential risk from artificial intelligence - Wikipedia</a></li>
<li><a href="https://www.laurenceo.com/intelligence/glossary/frontier-ai-model">What Is Frontier AI model ? Definition and Why It Matters</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were largely skeptical: some dismissed existential risk as a bad sci-fi plot, others argued non-US labs have no incentive to slow down, and several questioned who actually sets the pace, noting that announced pauses are often followed by new model releases due to tight competition.

**Tags**: `#AI safety`, `#AI policy`, `#existential risk`, `#frontier models`, `#Anthropic`

---

<a id="item-2"></a>
## [Anthropic Finds Theoretical Quantum Speedup Against Structured Lattice Cryptography](https://cirg.org/statements/1/) ⭐️ 8.0/10

Anthropic researchers have discovered a theoretical quantum algorithm that achieves a speedup against structured lattice cryptography, breaking a long-held asymptotic assumption about the exponential scaling of quantum attacks on structured module lattices. The finding does not affect current NIST post-quantum security targets or any practical cryptographic systems. This result challenges a foundational theoretical assumption underlying the security analysis of structured lattice schemes like ML-KEM and ML-DSA, which are among NIST's chosen post-quantum standards. While not an immediate practical break, it underscores the need for continued cryptanalytic scrutiny and diversity in post-quantum algorithm selection. The attack is a 'galactic algorithm' requiring a cryptographically relevant quantum computer that does not yet exist, and even optimized versions could not be executed today. The speedup applies only to structured lattices, with no improvement found for classical attacks on mainstream lattice systems or for quantum attacks on unstructured lattices.

hackernews · nwcs · Nov 30, 22:55 · [Discussion](https://news.ycombinator.com/item?id=50707834)

**Background**: Lattice-based cryptography is a leading approach to post-quantum cryptography, with structured variants like module lattices offering efficiency advantages over unstructured ones. NIST has standardized several lattice-based schemes (e.g., ML-KEM, ML-DSA) as part of its post-quantum cryptography project. The security of these schemes relies on assumptions about the hardness of certain lattice problems for both classical and quantum computers.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lattice-based_cryptography">Lattice-based cryptography - Wikipedia</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post - Quantum Cryptography | CSRC</a></li>
<li><a href="https://eprint.iacr.org/2026/098">Structured Module Lattice-based Cryptography</a></li>

</ul>
</details>

**Discussion**: Commenters generally view the finding as less severe than initially rumored, noting it is a theoretical result against a hypothetical larger version of some PQC algorithms and that no NIST security targets have been broken. Some highlight the positive evidence for unstructured lattice systems, while others point out that the broken asymptotic assumption still represents a meaningful theoretical advance.

**Tags**: `#cryptography`, `#post-quantum`, `#lattice-cryptography`, `#quantum-computing`, `#security-research`

---

<a id="item-3"></a>
## [Anthropic Releases 283-Page Lean 4 Formalization of Quantum Lattice Algorithms](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf) ⭐️ 8.0/10

Anthropic's formal-math repository released a 283-page Lean 4 formalization of quasi-polynomial quantum algorithms for integral and module lattices, as part of a set of four papers on lattices. This marks a significant milestone in AI-generated formal mathematics. This demonstrates AI's growing capability to produce substantial, machine-verified mathematical proofs, potentially accelerating research in quantum algorithms and post-quantum cryptography. It also raises questions about the role of AI in mathematical discovery and the verification of complex results. The algorithms are described as 'galactic' because their running time bounds are asymptotic and not practical for parameter sets used in ML-KEM and ML-DSA. The formalization is part of a broader effort to formalize lattice-based cryptography in Lean 4.

hackernews · Skrillor · Nov 30, 23:00 · [Discussion](https://news.ycombinator.com/item?id=50707904)

**Background**: Lean 4 is an interactive theorem prover and programming language that allows mathematicians to write proofs that can be machine-verified. Lattice-based cryptography is a cornerstone of post-quantum cryptography, with standards like ML-KEM and ML-DSA recently announced by NIST. Quasi-polynomial quantum algorithms for lattices are theoretical algorithms that run in time 2^{O((log n)^c)} and are relevant to assessing the security of lattice-based cryptosystems against quantum attacks.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf">Contribute to anthropics/formal-math development by creating an...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Module-Lattice-Based_Digital_Signature_Standard">Module-Lattice-Based Digital Signature Standard</a></li>

</ul>
</details>

**Discussion**: Commenters compared this to Karpathy's 2015 RNN work, noting the leap from almost-compiling LaTeX to a 283-page novel proof. Some expressed a desire for Anthropic to publish more technical AI papers, while others pointed out the algorithms' impracticality and a hash mismatch.

**Tags**: `#quantum algorithms`, `#formal verification`, `#Lean 4`, `#AI for math`, `#lattices`

---

<a id="item-4"></a>
## [USB2Shell Exploit Gains Root on Linux via Malicious USB Device](https://usb2shell.com/) ⭐️ 8.0/10

Researchers at Drivesec disclosed CVE-2026-98232, a stack out-of-bounds bug in the Linux SCSI core (scsi_cdl_enable()) that is triggered when a crafted USB storage device is plugged in, allowing an attacker to execute commands as root within seconds without any user interaction. The flaw affects Linux 6.5 and later and has been fixed in kernel versions 6.6.158, 6.12.112, 6.18.54, 7.2.8, and 7.3. This is a physical exploit that can compromise locked or unattended Linux systems, making it a significant threat for kiosks, servers, and laptops in public or shared environments. It highlights the risks of trusting USB devices and underscores the importance of timely kernel updates and security models like Qubes OS. The vulnerability allows the device to read up to 64 bytes of kernel stack and overwrite one stack byte, which researchers turned into root command execution. Exploitation requires physical access for a short time and works even if the system is locked or no one is logged in, but it is not remotely exploitable.

hackernews · matanyall · Nov 30, 21:26 · [Discussion](https://news.ycombinator.com/item?id=50706614)

**Background**: USB devices are automatically scanned by the Linux kernel upon connection, and the SCSI driver handles storage commands. The bug was introduced with support for Command Duration Limits in Linux 6.5. Attackers can craft a USB device that exploits this driver to gain root access, similar to a rubber duck attack but more powerful because it exploits a kernel vulnerability rather than just emulating input devices.

<details><summary>References</summary>
<ul>
<li><a href="https://usb2shell.com/">usb 2shell: Root on Linux from a USB Plug-In (CVE-2026-98232)</a></li>
<li><a href="https://cybersecuritynews.com/new-usb2shell-attack/">New USB2shell Attack Lets Hackers Gain Root Access with a ...</a></li>
<li><a href="https://thehackernews.com/2026/12/usb2shell-linux-kernel-flaw-lets.html">USB2Shell Linux Kernel Flaw Lets Malicious USB Devices Gain ...</a></li>

</ul>
</details>

**Discussion**: Commenters noted that this is more sophisticated than a rubber duck attack because it exploits the SCSI driver, allowing root access even on locked systems. Some pointed out that the fix is already in stable kernels (e.g., 7.2.8) and that Qubes OS mitigates the risk by isolating USB devices in unprivileged VMs. Others raised concerns about Linux filesystems not being hardened against malicious malformed filesystems.

**Tags**: `#security`, `#linux`, `#usb`, `#exploit`, `#kernel`

---

<a id="item-5"></a>
## [Homomorphic encrypted Llama 3.1 8B runs at 1.7 tokens per second](https://bel.belfortlabs.com/) ⭐️ 8.0/10

Belfort Labs demonstrated a homomorphically encrypted version of Meta's Llama 3.1 8B model running at 1.7 tokens per second, marking a notable technical milestone for privacy-preserving AI inference. This shows that fully homomorphic encryption (FHE) can now handle a real 8B-parameter LLM at a usable, albeit slow, speed, potentially enabling confidential inference where the model provider never sees user data in plaintext. The 1.7 tokens/s rate is far slower than unencrypted inference, and experts note that FHE may struggle to scale to larger Mixture-of-Experts (MoE) models; also, the model provider can still learn message lengths, which could leak information.

hackernews · solyin · Nov 30, 22:27 · [Discussion](https://news.ycombinator.com/item?id=50707490)

**Background**: Homomorphic encryption is a cryptographic technique that allows computations to be performed directly on encrypted data without decrypting it first, so the result remains encrypted and can only be decrypted by the data owner. This enables privacy-preserving outsourced computation, such as running an LLM on a cloud server without exposing the input. Llama 3.1 8B is a popular open-weight large language model released by Meta in July 2024. FHE inference for LLMs is still mostly a research direction due to its high computational overhead.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Homomorphic_encryption">Homomorphic encryption</a></li>
<li><a href="https://en.wikipedia.org/wiki/Llama_3.1">Llama 3.1</a></li>
<li><a href="https://www.privatemode.ai/blog/privacy-preserving-inference">Privacy-preserving LLM inference</a></li>

</ul>
</details>

**Discussion**: Commenters expressed excitement about the progress but noted that performance is lower than hoped and that FHE may not scale well to larger MoE models. Some pointed out that confidential computing with trusted execution environments offers comparable privacy with better performance, while others highlighted subtle privacy leaks such as message length.

**Tags**: `#homomorphic encryption`, `#privacy-preserving ML`, `#LLM inference`, `#FHE`, `#confidential computing`

---

<a id="item-6"></a>
## [OpenAI Proposes Superintelligence Limits and Safety Gates](https://openai.com/index/people-must-remain-in-control-of-the-future/) ⭐️ 8.0/10

OpenAI published a policy post signed by Sam Altman and Greg Brockman outlining two principles: evolving limits on how smart superintelligence becomes relative to people, and requiring demonstrated safeguards before crossing successive capability thresholds. The company also disclosed it paused training and evaluation of its most capable model to align with these principles. This is a significant governance proposal from a leading AI lab that could shape industry norms and regulatory frameworks for frontier AI, potentially influencing how governments approach superintelligence oversight. It affects AI developers, policymakers, and the broader public concerned about AI risk. The proposal suggests using a 'perplexity-based' metric to measure intelligence relative to humans, an unusual choice, and ties progress to safety demonstrations at capability thresholds. OpenAI also revealed it paused training of its most capable model, though specifics on the thresholds and enforcement mechanisms remain vague.

hackernews · j4mie · Nov 30, 18:49 · [Discussion](https://news.ycombinator.com/item?id=50704063)

**Background**: Superintelligence refers to hypothetical AI systems that surpass human intelligence across all domains. As AI capabilities advance rapidly, labs and governments are debating how to ensure such systems remain under human control, with proposals ranging from capability limits to safety certifications. OpenAI's principles add to a growing body of governance frameworks, including its Frontier Governance Framework aligned with EU and California regulations.

<details><summary>References</summary>
<ul>
<li><a href="https://aiweekly.co/alerts/openai-proposes-perplexity-based-caps-on-superintelligence">OpenAI proposes capability caps on superintelligence</a></li>
<li><a href="https://interestingengineering.com/ai-robotics/openai-superintelligence-human-control-guardrails">OpenAI says it would stop pursuing superintelligence if ...</a></li>
<li><a href="https://openai.com/index/openai-frontier-governance-framework/">OpenAI’s Frontier Governance Framework</a></li>

</ul>
</details>

**Discussion**: Commenters debated the proposal's motives, with some arguing the biggest risk is decentralized misuse by bad actors rather than misalignment, and others seeing the principles as a regulatory moat for big labs. A few questioned the framing of 'losing control' and proposed radical solutions like nationalizing compute infrastructure.

**Tags**: `#AI governance`, `#AI safety`, `#superintelligence`, `#regulation`, `#OpenAI`

---

<a id="item-7"></a>
## [Netflix's GlowNet AI upscales low-fidelity media to production-grade HDR](https://netflixtechblog.com/how-netflix-turns-low-fidelity-media-into-production-grade-hdr-with-glownet-a13b8b1ae8da) ⭐️ 8.0/10

Netflix introduced GlowNet, a deep learning system that upscales low-fidelity media to production-grade HDR by expanding color gamut, dynamic range, and bit depth, and optionally upscaling resolution in a single pass. This technology could allow Netflix to remaster older or lower-quality content for modern HDR displays, improving viewer experience and potentially setting a new standard for AI-driven video enhancement in the streaming industry. GlowNet is part of Netflix's Content Hub tool library and is described as a production-grade fidelity engine for Netflix Studio productions, but it is not publicly available for download or testing outside Netflix productions.

hackernews · mfrw · Nov 30, 18:56 · [Discussion](https://news.ycombinator.com/item?id=50704184)

**Background**: HDR (High Dynamic Range) video offers greater contrast and color accuracy than standard dynamic range, but many older or low-fidelity sources lack the necessary data. AI upscaling uses deep learning models trained on pairs of low- and high-resolution video to infer missing details and enhance quality. Netflix has been investing in AI for content production and delivery, and GlowNet is one such tool aimed at automating the HDR conversion process.

<details><summary>References</summary>
<ul>
<li><a href="https://partnerhelp.netflixstudios.com/hc/en-us/articles/52223799452691-Content-Hub-Tool-Library-Glownet-User-Guide">Content Hub - Tool Library - Glownet User Guide – Netflix</a></li>
<li><a href="https://news.ycombinator.com/item?id=50704184">Netflix turns low-fidelity media into production-grade HDR with GlowNet</a></li>

</ul>
</details>

**Discussion**: Commenters discussed practical applications, such as upscaling old gaming footage and improving quality of older TV shows like Red Dwarf, and compared GlowNet to Runway's Ruby tool. Some raised concerns about accessibility, asking if GlowNet can be used outside Netflix productions, and others noted that such enhancement might become ubiquitous, altering artistic intent.

**Tags**: `#AI`, `#video-upscaling`, `#HDR`, `#Netflix`, `#deep-learning`

---

<a id="item-8"></a>
## [Cloudflare Releases Open-Weight Clairic Document Extraction Models](https://blog.cloudflare.com/open-clairic/) ⭐️ 7.0/10

Cloudflare has released open-weight versions of its Clairic document extraction models, which were originally previewed on Workers AI in October 2026. The open-weight release allows developers to download and run the models locally, rather than only through Cloudflare's API. This release gives the OCR and document AI community a locally deployable alternative to proprietary extraction services, potentially reducing costs and addressing data privacy concerns. It also intensifies competition among document extraction providers, as users can now benchmark Clairic against services like Scaledown without API lock-in. Clairic is a System One extraction model that reads text and up to four images and returns typed values (spans, numbers, dates, durations, lists, estimates, forecasts) with null probability and confidence scores in one pass. Community members note that while accuracy is now comparable to Scaledown, Clairic's flash and full versions are 2x and 5x more expensive, respectively.

hackernews · reddmachine · Dec 1, 03:08 · [Discussion](https://news.ycombinator.com/item?id=50710269)

**Background**: Open-weight models are AI models whose learned parameters (weights and biases) are publicly released, allowing anyone to download, run, study, and modify them. Clairic is Cloudflare's extraction model that answers a map of named typed fields about a document with typed values instead of prose, designed for structured data extraction from unstructured inputs. OCR pipelines typically involve preprocessing, layout detection, text recognition, and postprocessing steps to convert documents into structured data.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/clairic-extraction-model/">Introducing Clairic , a new System One class of extraction models</a></li>
<li><a href="https://en.wikipedia.org/wiki/Open_weights">Open weights - Wikipedia</a></li>
<li><a href="https://www.llamaindex.ai/blog/building-an-ocr-pipeline">A Guide to Building an OCR Pipeline - llamaindex.ai</a></li>

</ul>
</details>

**Discussion**: Community members shared custom OCR pipelines combining Paddle and Granite Docling Heron for layout detection, with smart merging algorithms and specialized models for tables and text. Some compared Clairic favorably to Scaledown in accuracy but noted higher costs, while others suggested alternative approaches like embedding QR codes on invoices or using MoE Qwen backbones for local deployment. There is general excitement about extraction models catching on as a focused alternative to agentic LLM calls.

**Tags**: `#OCR`, `#document-extraction`, `#open-weight-models`, `#Cloudflare`, `#AI/ML`

---

<a id="item-9"></a>
## [Hetzner launches EU-hosted LLM inference API](https://www.hetzner.com/ai/inference-api/) ⭐️ 7.0/10

Hetzner has launched an experimental Inference API that provides access to open-source large language models via an OpenAI-compatible REST API, hosted in the EU. The service offers models such as Qwen3.6-35B MoE and Kolibri 1, with a free tier and no upfront costs. This gives European companies a data-sovereign option for AI inference from a trusted local provider, addressing concerns about US cloud providers and regulations like the Cloud Act. It also intensifies competition among European inference providers such as Entrim and OpenRouter. The API is OpenAI-compatible, making integration easy, and includes models like Qwen3.6-35B MoE with 262K context and vision support. However, the model lineup is limited, and some community members note that pricing is not always cheaper than competitors like Entrim.

hackernews · PaoloBarbolini · Dec 1, 08:51 · [Discussion](https://news.ycombinator.com/item?id=50712416)

**Background**: Hetzner is a German hosting provider known for cost-effective cloud services. An inference API allows developers to run large language models without managing infrastructure. EU data sovereignty refers to keeping data within EU jurisdiction to avoid foreign access, a key concern for European businesses.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.hetzner.com/general/company-and-policy/experiments/inference/">Inference API - Hetzner Docs</a></li>
<li><a href="https://aitecharchive.com/articles/hetzner-free-ai-inference-api-2026-guide">Hetzner Free AI Inference API</a></li>
<li><a href="https://entrim.ai/">Entrim.ai | Unified LLM Inference API for Fast, Cost-Efficient AI</a></li>

</ul>
</details>

**Discussion**: Commenters generally welcome the service for EU data sovereignty, with some praising Hetzner's credibility and lack of upfront costs for Kolibri 1. However, others criticize the limited model selection and pricing, comparing it unfavorably to Entrim, and express desire for more general GPU offerings.

**Tags**: `#inference-api`, `#hetzner`, `#llm-hosting`, `#eu-data-sovereignty`, `#cloud-infrastructure`

---

<a id="item-10"></a>
## [Cloudflare: Post-Quantum Cryptography Still Safe Despite New Cryptanalysis](https://blog.cloudflare.com/pq-is-still-safe/) ⭐️ 7.0/10

Cloudflare published a blog post arguing that post-quantum cryptography algorithms ML-KEM and ML-DSA remain safe despite recent cryptanalytic results from Anthropic, which identified theoretical quantum attacks on the lattice problems underlying these standards. The post emphasizes that the attacks require quantum computers that do not yet exist and would take longer than the age of the universe to run. This analysis is significant because organizations are currently migrating to post-quantum cryptography standards finalized by NIST in 2024, and any doubt about their long-term security could derail those efforts. Cloudflare's stance aims to reassure the industry that ML-KEM and ML-DSA remain sound choices for protecting encrypted data against future quantum threats. The blog post, authored by known cryptographers including Bas Westerbaan and JP Aumasson, acknowledges that Anthropic's results do not indicate a fundamental flaw in ML-KEM or ML-DSA, but critics note that a quasipolynomial solver existing at all could be considered a fundamental flaw even if impractical. The discussion also questions whether ML-KEM is the right migration target given potential future cryptanalytic improvements.

hackernews · soheilpro · Dec 1, 01:34 · [Discussion](https://news.ycombinator.com/item?id=50709585)

**Background**: Post-quantum cryptography refers to algorithms designed to resist attacks from both classical and quantum computers. NIST finalized three standards in August 2024: ML-KEM (key encapsulation), ML-DSA (digital signatures), and SLH-DSA, all based on lattice problems. ML-KEM, derived from CRYSTALS-Kyber, and ML-DSA, derived from CRYSTALS-Dilithium, are expected to become the foundation for most deployments. Recent cryptanalytic work by Anthropic explored theoretical quantum attacks on the lattice problems underlying these schemes, prompting Cloudflare's response.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/pq-is-still-safe/">Post-quantum cryptography is still safe | Cloudflare Blog</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post - Quantum Cryptography | CSRC</a></li>
<li><a href="https://en.wikipedia.org/wiki/ML-DSA">ML-DSA - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters on Hacker News raised concerns that the post dodges the question of whether ML-KEM is still the right migration choice given possible future cryptanalytic techniques. Some questioned whether the existence of a quasipolynomial solver, even if impractical, constitutes a fundamental flaw, while others noted the credibility of the authors as well-known academic cryptographers.

**Tags**: `#post-quantum cryptography`, `#ML-KEM`, `#cryptanalysis`, `#security`, `#Cloudflare`

---

<a id="item-11"></a>
## [Best Buy Reverses Course, Will Sell 4K UHD Discs Again](https://www.mediaplaynews.com/the-odyssey-was-not-a-one-off-best-buy-putting-4k-uhd-discs-back-on-store-shelves/) ⭐️ 6.0/10

Best Buy has decided to resume selling 4K UHD Blu-ray discs in its stores, reversing its earlier decision to stop carrying physical media. The move comes as consumers show renewed interest in physical media due to frustrations with streaming quality and availability. This reversal signals a potential shift in the home entertainment market, where physical media is seeing a resurgence as consumers push back against streaming fragmentation and quality degradation. It could encourage other retailers to reconsider their physical media strategies and impact how studios distribute content. 4K UHD Blu-ray discs offer higher bitrates and lossless audio compared to streaming, with support for HDR10 and Dolby Vision. However, physical media sales have been declining overall, and Best Buy's move may be limited to select stores or titles.

hackernews · kartik147 · Nov 30, 22:58 · [Discussion](https://news.ycombinator.com/item?id=50707866)

**Background**: Ultra HD Blu-ray is a physical disc format that supports 4K resolution, high dynamic range (HDR), and object-based audio, offering superior picture and sound quality compared to most streaming services. In recent years, streaming has become dominant, but its quality can vary due to compression and bandwidth limitations, leading some enthusiasts to prefer physical media for the best home theater experience.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ultra_HD_Blu-ray">Ultra HD Blu-ray - Wikipedia</a></li>
<li><a href="https://www.itechguides.com/physical-media-vs-streaming-ownership-picture-quality-cost-and-access-compared/">Physical Media vs Streaming : Quality , Cost, Ownership and Access</a></li>

</ul>
</details>

**Discussion**: Commenters shared frustrations with streaming quality, citing examples of low bitrate causing visual artifacts during fast-action scenes. Many expressed a preference for physical media due to ownership, better quality, and cost-effectiveness for repeated viewings, drawing parallels to the vinyl record revival.

**Tags**: `#physical media`, `#streaming`, `#consumer tech`, `#4K UHD`, `#home entertainment`

---

<a id="item-12"></a>
## [Redheads' MC1R Mutation Linked to Higher Anesthesia Needs](https://health.clevelandclinic.org/why-do-redheads-need-more-anesthesia) ⭐️ 6.0/10

A Cleveland Clinic article explains that people with red hair often carry mutations in the MC1R gene, which may cause them to require up to 20% more anesthesia during surgery. The topic sparked a Hacker News discussion where redheads and anesthesiologists shared personal anecdotes about unexpected wakefulness during procedures. This highlights the growing recognition of pharmacogenomics—how genetic variations influence drug response—and could lead to more personalized anesthesia dosing, improving safety and comfort for patients with MC1R variants. It also raises awareness among medical professionals about potential differences in pain and anesthesia sensitivity. The connection is based on a small study showing that redheads with MC1R mutations needed as much as 20% more anesthesia, but the effect varies among individuals and does not mean anesthesia is unsafe for redheads. MC1R is a highly polymorphic gene involved in pigmentation, and its variants may also affect pain perception and response to opioids.

hackernews · illidan1000 · Dec 1, 00:50 · [Discussion](https://news.ycombinator.com/item?id=50709211)

**Background**: MC1R (melanocortin 1 receptor) is a gene that regulates skin and hair color by controlling melanin production. Variants in MC1R are responsible for red hair, fair skin, and freckles, and research has shown that these variants can also alter pain sensitivity and the body's response to certain drugs, including anesthetics. Anesthesia awareness—when a patient regains consciousness during surgery—is a rare but serious complication that anesthesiologists aim to prevent.

<details><summary>References</summary>
<ul>
<li><a href="https://health.clevelandclinic.org/why-do-redheads-need-more-anesthesia">Why Do Redheads Need More Anesthesia?</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC11204720/">Red-Haired People’s Altered Responsiveness to Pain ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Melanocortin_1_receptor">Melanocortin 1 receptor - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters shared personal stories and anecdotes: some redheads reported waking up during surgery and hearing anesthesiologists remark that redheads are difficult to sedate, while an anesthesiologist mentioned informing a patient about the link in 2005. The discussion was largely anecdotal, with humor and concern about the implications for patient care.

**Tags**: `#anesthesia`, `#genetics`, `#MC1R`, `#medical`, `#redheads`

---

<a id="item-13"></a>
## [CrowdGPT: Collaborative AI Training on Consumer GPUs Sparks Debate](https://www.crowdgpt.net/) ⭐️ 6.0/10

CrowdGPT is an open-source project that aims to train large language models collaboratively on volunteered consumer GPUs, positioning itself as a zero-cost, datacenterless, and 100% open AI. The project recently released version 3.1, which allows simultaneous training and uploading and includes an enhanced CLI client. If successful, CrowdGPT could democratize AI development by enabling individuals without access to expensive datacenter hardware to contribute to training large models. However, critics argue that the environmental benefits are overstated and that technical limitations, such as memory constraints, may prevent it from training models of meaningful size. The project claims to require no new datacenters or additional hardware manufacturing, but commenters note that optimization levels for datacenter hardware are impossible to achieve at home, and the same training effort would require hundreds of times more energy, CO2, and silicon. Additionally, the limiting factor for training is memory, and a cluster with 2TB of memory cannot be replicated by many small GPUs.

hackernews · Vxtzq · Nov 30, 19:48 · [Discussion](https://news.ycombinator.com/item?id=50705136)

**Background**: Distributed training across multiple GPUs is commonly used to train large AI models, but it typically relies on specialized hardware like NVIDIA A100s in datacenters with high-speed interconnects. Consumer GPUs, such as those in laptops, have less memory and are often connected via slower home networks, making efficient distributed training challenging. Projects like CrowdGPT attempt to overcome these hurdles by aggregating idle compute from volunteers, similar to how Linux and Wikipedia rely on community contributions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.crowdgpt.net/">CrowdGPT</a></li>
<li><a href="https://github.com/Vxtzq/CrowdGPT">GitHub - Vxtzq/ CrowdGPT : CrowdGPT is an opensource framework...</a></li>
<li><a href="https://techbytes.app/posts/distributed-training-consumer-gpus-petals-2026/">Distributed Training on Consumer GPUs : Petals [2026] | Tech Bytes</a></li>

</ul>
</details>

**Discussion**: Commenters are skeptical about the environmental claims, with one noting that using a GPU at home consumes as much energy as in a datacenter and that memory constraints limit model size. Others see potential but emphasize the need for model parallelism to make it useful, and some question the project's credibility and safeguards.

**Tags**: `#distributed-training`, `#AI`, `#consumer-GPUs`, `#environmental-impact`, `#crowdsourcing`

---

<a id="item-14"></a>
## [Advent of Puzzles launches 25 daily logic puzzles for December](https://adventofpuzzles.io/) ⭐️ 6.0/10

Advent of Puzzles (adventofpuzzles.io) is a new advent calendar website that offers 25 interactive logic puzzles, one for each day from December 1 to 25, playable directly in the browser without coding. The project was shared on Hacker News by user ruslan5t and received 237 points and 59 comments. This side project taps into the growing popularity of seasonal puzzle events like Advent of Code, offering a lighter, no-code alternative that appeals to a broader audience. It shows how independent creators can build engaging daily challenges that foster community discussion and feedback. The puzzles are classic logic puzzles that require no coding, and early feedback indicates that days 1-7 are relatively simple while days 8-10 are quite challenging. Some users found certain instructions confusing, such as 'connect every pair' on day 1, and one user noted the lack of a sharing feature after completing a puzzle.

hackernews · ruslan5t · Dec 1, 00:01 · [Discussion](https://news.ycombinator.com/item?id=50708657)

**Background**: Advent calendars traditionally count down the days of December until Christmas with small gifts or treats. In the tech community, Advent of Code has popularized the idea of daily programming puzzles throughout December, but it requires coding skills. Advent of Puzzles follows a similar daily format but focuses on logic puzzles that anyone can play in a web browser.

<details><summary>References</summary>
<ul>
<li><a href="https://adventofpuzzles.io/">Advent of Puzzles – 25 Daily Interactive Logic Puzzles</a></li>
<li><a href="https://news.ycombinator.com/item?id=50708657">Advent of Puzzles – An advent calendar with 25 logic puzzles ...</a></li>

</ul>
</details>

**Discussion**: Commenters on Hacker News generally enjoyed the puzzles, with several praising the fun and challenge, especially days 8-10. Some offered constructive feedback: one found the 'connect every pair' instruction confusing, another suggested adding a way to share scores after completion, and one compared the difficulty to The Witness.

**Tags**: `#puzzles`, `#side-project`, `#game-design`, `#hacker-news`, `#web-app`

---

<a id="item-15"></a>
## [Simon Willison builds Week Progress dashboard to track Claude Code usage](https://simonwillison.net/2026/Nov/30/week-progress/) ⭐️ 3.0/10

Simon Willison created a small web tool called Week Progress that shows the percentage of the week elapsed, so he can compare it with his Anthropic Claude Code usage allowance. The dashboard displays a progress bar from Wednesday to Wednesday and cards with time remaining, time elapsed, and exact start/end times. This micro-tool highlights how subscription-based AI coding assistants like Claude Code meter usage as percentages, which can be hard to interpret without a time reference. It reflects a growing trend of developers building personal utilities to manage AI resource consumption. The tool is extremely specific to Willison's own reset schedule (Wednesdays at 11am) and is not a general-purpose solution. It is a static dashboard with no backend or integration with Anthropic's API, so users must manually compare percentages.

rss · Simon Willison · Nov 30, 19:57

**Background**: Claude Code is Anthropic's AI coding assistant available via subscription plans such as Pro and Max. Usage is governed by a rolling five-hour session limit and a weekly limit, and both Claude Code and claude.ai draw from the same allowance. Anthropic reports remaining quota as a percentage, which resets on a fixed weekly schedule for some users.

<details><summary>References</summary>
<ul>
<li><a href="https://support.claude.com/en/articles/14552983-models-usage-and-limits-in-claude-code">Models, usage, and limits in Claude Code | Claude Help Center Anthropic Engineer Shares How to Avoid Hitting Claude Code ... Top Stories Anthropic removes Claude Code’s five-hour usage cap for Ultra ... Claude Code Usage Limits: Weekly Limit and Reset Times Claude Usage Limits 2026: Free, Pro, Max and Ultra Plans Usage limit best practices | Claude Help Center - Anthropic Claude Code Usage Limits and Quota (2026): 5-Hour and Weekly ...</a></li>
<li><a href="https://support.claude.com/en/articles/17007452-what-is-a-limit-reset">What is a limit reset ? | Claude Help Center</a></li>

</ul>
</details>

**Tags**: `#tools`, `#anthropic`, `#claude-code`, `#personal-utility`, `#dashboard`

---