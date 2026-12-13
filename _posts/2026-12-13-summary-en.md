---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 13 items, 12 important content pieces were selected

---

1. [OpenAI releases preprint claiming proof of abc conjecture with Lean formalization](#item-1) ⭐️ 10.0/10
2. [MediaTek Wi-Fi driver flaws allow WPA2/WPA3 bypass and key recovery](#item-2) ⭐️ 9.0/10
3. [Casey Handmer uses GPU and under $100 to detect re-used images in Alzheimer's papers](#item-3) ⭐️ 8.0/10
4. [Safe C/C++ project brings compile-time memory safety to legacy code](#item-4) ⭐️ 7.0/10
5. [Hacker News Debates AI-Generated Math Proofs and the Extended Riemann Hypothesis](#item-5) ⭐️ 7.0/10
6. [Microsoft Edge simplifies PWA installation, sparking debate on Apple's stance](#item-6) ⭐️ 7.0/10
7. [Open-source TableTop-Beamer projects atmospheric visuals onto board games](#item-7) ⭐️ 7.0/10
8. [ZINC: OCaml Bytecode CPU Implemented on FPGA](#item-8) ⭐️ 7.0/10
9. [Ask HN: Favorite Niche Book Recommendations](#item-9) ⭐️ 6.0/10
10. [Datasette adds 'Sign in with Bluesky' via new AT Protocol plugin](#item-10) ⭐️ 6.0/10
11. [uv 0.13.15 adds CPython 3.14.11/3.15.3 and fixes caching bugs](#item-11) ⭐️ 4.0/10
12. [Browser Cat Petting Simulator Draws Playful HN Discussion](#item-12) ⭐️ 4.0/10

---

<a id="item-1"></a>
## [OpenAI releases preprint claiming proof of abc conjecture with Lean formalization](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI has published a preprint on GitHub claiming a proof of the abc conjecture, accompanied by a large Lean formalization (about 100k lines of code, excluding mathlib). The release also includes proofs of the Extended Riemann Hypothesis and Schanuel's conjecture, and follows a separate announcement by Levent Alpöge of related results obtained using Claude. If verified, this would be a major breakthrough in number theory, settling one of the most important open problems and demonstrating the growing power of AI in mathematics. The formal Lean proof provides a high level of rigor and could accelerate the adoption of formal verification in mathematical research. The Lean formalization is roughly 100k lines total, with about 27k lines for the abc conjecture and 70k lines for transcendence results, excluding mathlib. The preprint also claims proofs of the Extended Riemann Hypothesis and Schanuel's conjecture, and notes that Levent Alpöge announced related results using Claude on December 7, 2026.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**Background**: The abc conjecture, proposed by Oesterlé and Masser in 1985, states that for any positive integers a, b, c that are relatively prime and satisfy a+b=c, the product of the distinct prime factors of abc cannot be much smaller than c. It is a central open problem in number theory with far-reaching consequences. Lean is a proof assistant and functional programming language used for formal verification of mathematical proofs, ensuring correctness by checking every logical step. AI for mathematics, particularly using large language models and automated theorem proving, has recently gained prominence, with systems like Claude being used to assist in mathematical discoveries.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Automated_theorem_proving">Automated theorem proving - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters highlighted that this release includes a proof of the Extended Riemann Hypothesis, independent of Levent Alpöge's earlier GRH proof, resulting in two distinct proofs of RH within three weeks. Some questioned why Alpöge pre-announced his results without releasing them, speculating that it prompted competing labs to accelerate their work. Others noted the scale of the Lean formalization and the inclusion of Schanuel's conjecture, expressing excitement about the rapid progress in AI-assisted mathematics.

**Tags**: `#abc conjecture`, `#number theory`, `#Lean`, `#formal verification`, `#AI for math`

---

<a id="item-2"></a>
## [MediaTek Wi-Fi driver flaws allow WPA2/WPA3 bypass and key recovery](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 9.0/10

A security researcher published details of at least eight classes of vulnerabilities in MediaTek's proprietary mt_wifi access point driver, including WPA2/WPA3 authentication bypass, passive recovery of WPA3 session keys, and pre-authentication denial-of-service. The flaws were demonstrated over the air on a GL.iNet Flint 2 (GL-MT6000) router running firmware 4.11.4 with mt_wifi 7.6.7.1, allowing an attacker within range to join WPA3-only and WPA2 networks without knowing the password. MediaTek's mt_wifi driver ships in routers and access points from GL.iNet, ASUS, Xiaomi, TP-Link and many other vendors, so these flaws could expose a vast installed base of home and small-business networks to unauthorized access. The fact that the WPA2 fix in MediaTek's 7.6.7.3 source was absent from all examined 7.6.x firmware images suggests many devices remain unpatched in practice. The WPA2 authentication bypass is tracked as CVE-2025-20674 (credited to DEVCORE), and the WPA3 session key recovery exploits a 32-bit LFSR named RandomByte that is seeded once from jiffies, with the AP's SAE rand and mask being 64 consecutive output bytes whose sum is sent in the clear as the commit scalar. The researcher also found that disabling WPS does not prevent the attack, and the write-up notes the flaws affect the closed-source driver rather than the open-source mac80211 stack.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**Background**: WPA2 and WPA3 are the security protocols used to protect Wi-Fi networks; WPA3-Personal uses SAE (Simultaneous Authentication of Equals), a password-authenticated key exchange designed to resist offline dictionary attacks. MediaTek's mt_wifi is a closed-source driver implementing the access point side of Wi-Fi, and because it is widely licensed to router manufacturers, flaws in it propagate across many brands. Authentication bypass means an attacker can join a network without the password, while SAE key recovery means session keys can be derived passively from observed handshakes.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt_wifi AP driver: WPA2/WPA3 ...</a></li>
<li><a href="https://forum.gl-inet.com/t/wifi-auth-bypass-and-other-vulnerabilities-in-the-mediatek-wifi-driver/73842">Wifi auth bypass and other vulnerabilities in the Mediatek ...</a></li>
<li><a href="https://seclists.org/oss-sec/2026/q4/1132">oss-sec: MediaTek mt_wifi AP driver: WPA2/WPA3 authentication ...</a></li>

</ul>
</details>

**Discussion**: Commenters expressed alarm that MediaTek is effectively the standard supplier for AP/router SoCs worldwide, including for OpenWrt-friendly devices, and noted a similar Broadcom Wi-Fi stack flaw that allowed unauthenticated remote code execution and received no CVE because Broadcom deemed it unnecessary. Others shared that WPS vulnerabilities have historically worked even when WPS was disabled, and one user reported that SSH on their GL.iNet MT-6000 was exposed to the internet by default with password authentication enabled.

**Tags**: `#security`, `#wifi`, `#mediatek`, `#vulnerability`, `#networking`

---

<a id="item-3"></a>
## [Casey Handmer uses GPU and under $100 to detect re-used images in Alzheimer's papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

Casey Handmer developed a GPU-based method costing under $100 to detect re-used images across Alzheimer's research papers, matching image regions from the same researcher across different papers while accounting for cropping, rescaling, rotation, mirroring, recolouring, and contrast inversion. This work demonstrates a low-cost, reproducible approach to image forensics that could be adopted by journals to screen submissions, potentially improving research integrity and catching image duplication before publication. The method matches every image region against every other image region from the same researcher, looking for identical pixels across papers, and the author notes that retracted papers often lose their figure files and many NIH author manuscripts never had them, which complicates comprehensive screening.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**Background**: Image duplication in scientific papers is a known problem in research integrity, and Alzheimer's research has faced high-profile scandals involving manipulated images, such as the case of Sylvain Lesné. Tools for detecting such duplication have traditionally been manual or semi-automated, but recent advances in computer vision and GPU acceleration enable automated, large-scale screening.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/1802.06515">[1802.06515] Image Forensics : Detecting duplication of scientific ...</a></li>
<li><a href="https://www.science.org/content/article/potential-fabrication-research-images-threatens-key-theory-alzheimers-disease">Potential fabrication in research images threatens ... - Science</a></li>
<li><a href="https://www.science.org/content/article/alzheimer-s-scientist-resigns-after-university-finds-data-integrity-concerns-papers">Alzheimer’s scientist resigns after university finds ‘data ...</a></li>

</ul>
</details>

**Discussion**: Commenters questioned why journals don't run such cheap checks on every submission, suggested expanding the search to all images regardless of authorship, and criticized the author for using AI to write the piece; others found a sentence about care for the old disturbing and linked to previous related incidents.

**Tags**: `#research-integrity`, `#image-forensics`, `#alzheimers`, `#scientific-publishing`, `#AI-assisted-writing`

---

<a id="item-4"></a>
## [Safe C/C++ project brings compile-time memory safety to legacy code](https://safe-c-project.github.io/) ⭐️ 7.0/10

The Safe C and Safe C++ project (safe-c-project) has released an alpha version of a static analyzer and compiler that enforces memory safety at compile time for a subset of ISO C and C++. It uses modern C++ features like std::vector, views (borrows), and checked pointers to allow gradual migration from unsafe legacy code. This matters because it offers a path to memory safety for existing C/C++ codebases without requiring a full rewrite in Rust, which is particularly valuable for large legacy systems where interoperability with unchecked code is essential. It could reduce memory safety vulnerabilities while preserving decades of investment in C and C++. The project is currently in alpha and works as a static analyzer alongside existing compilers or as a standalone compiler; it aims to make code as safe as Rust if it compiles with safecc or safec++. The approach relies on C++23 features and checked views, but details on how borrow checking is enforced are not yet clear.

hackernews · rurban · Dec 13, 05:21 · [Discussion](https://news.ycombinator.com/item?id=50873078)

**Background**: Memory safety bugs like buffer overruns and use-after-free are a major source of security vulnerabilities in C and C++. Rust achieves memory safety through compile-time checks like the borrow checker, but migrating large C/C++ codebases to Rust is costly. Projects like Checked C and Fil-C aim to add safety to C/C++ incrementally, and Safe C/C++ builds on these ideas using modern C++ features.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/safe-c-project/safe-c">Memory safe C and C++, checked at compile time - GitHub</a></li>
<li><a href="https://www.microsoft.com/en-us/research/wp-content/uploads/2019/05/checkedc-post2019.pdf">Achieving Safety Incrementally with Checked C</a></li>

</ul>
</details>

**Discussion**: Commenters generally find the project promising, especially for enabling easy mixing of unsafe legacy code with checked new code, which avoids the burden of maintaining bindings between C++ and Rust. Some note prior art like GCC's access attribute and underused variable-length arrays, and question how borrow checking works and whether the tool could be integrated into static analyzers like clang-tidy. Others mention alternative approaches like Fil-C.

**Tags**: `#memory-safety`, `#c++`, `#c`, `#static-analysis`, `#rust`

---

<a id="item-5"></a>
## [Hacker News Debates AI-Generated Math Proofs and the Extended Riemann Hypothesis](https://math.mit.edu/~drew/erh/) ⭐️ 7.0/10

A Hacker News discussion around a page on the extended Riemann hypothesis (ERH) drew 363 points and 187 comments, focusing on AI-generated math proofs, their validity, and the role of automated theorem proving. Commenters debated 'vibe-mathing,' the presence of 'sorry' placeholders in Lean proofs, and whether machine-generated proofs hold the same value as traditional ones. This discussion highlights growing interest in using AI and proof assistants like Lean to tackle deep mathematical problems, and raises important questions about trust, verification, and the nature of mathematical understanding. It reflects broader ecosystem trends where automated theorem proving is becoming a dominant paradigm in mathematical research. Commenters noted that the proof summary includes five 'sorry' placeholders, which are typically disallowed in complete proofs, and discussed how verification across multiple kernels could raise confidence to near 100%. The thread also compared AI math to 'vibe coding,' suggesting that machine-generated proofs may become more polished and human-readable over time.

hackernews · pelican0 · Dec 12, 22:48 · [Discussion](https://news.ycombinator.com/item?id=50870672)

**Background**: The extended Riemann hypothesis (ERH) generalizes the Riemann hypothesis to Dedekind zeta-functions of number fields, and is a central open problem in number theory. Automated theorem proving (ATP) uses computer programs to generate formal proofs, and recent advances in large language models have made ATP a dominant paradigm, with proofs checked by systems like Lean and Isabelle. However, AI-generated proofs often require careful verification for correctness, faithfulness, and originality.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Automated_theorem_proving">Automated theorem proving</a></li>
<li><a href="https://www.cloudspress.com/can-ai-generated-mathematical-proofs-be-trusted-a-practical-verification-guide/">Can You Trust AI - Generated Math Proofs ? How to Verify Them</a></li>

</ul>
</details>

**Discussion**: Commenters expressed diverse views: some see AI math following a 'vibe coding' trajectory toward more polished proofs, others question whether machine-generated proofs provide the same layers of understanding as human proofs, and some raised concerns about 'sorry' placeholders and the need for multi-kernel verification. Overall sentiment was cautiously optimistic but emphasized rigorous validation.

**Tags**: `#mathematics`, `#AI`, `#theorem-proving`, `#Riemann-hypothesis`, `#Hacker-News`

---

<a id="item-6"></a>
## [Microsoft Edge simplifies PWA installation, sparking debate on Apple's stance](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/) ⭐️ 7.0/10

Microsoft Edge announced a new, easier way to discover and install Progressive Web Apps (PWAs) directly from the browser, as detailed in a December 2026 blog post. The update aims to streamline the installation flow, making web apps behave more like native applications on Windows. This move strengthens the PWA ecosystem by reducing friction for users and developers, potentially increasing adoption of web apps as alternatives to native software. It also highlights the growing divide between Microsoft's open-web approach and Apple's restrictive policies on iOS. The blog post links to an open-source demo app (yap.town) that no longer implements the showcased functionality, and an HTML comment suggests an origin trial for an <install> element expired in October 2026. Apple has closed the standards position issue for this feature without implementing it, citing app store revenue concerns.

hackernews · sandromaglione · Dec 13, 00:21 · [Discussion](https://news.ycombinator.com/item?id=50871407)

**Background**: Progressive Web Apps (PWAs) are web applications that use modern web technologies to deliver an app-like experience, including offline support and push notifications, and can be installed on a device's home screen or start menu. Microsoft Edge has been a strong proponent of PWAs on Windows, integrating them with the operating system. Apple's Safari on iOS has historically lagged in PWA support, offering only limited features like web push since iOS 16.4, which critics attribute to protecting its App Store business.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Progressive_web_app">Progressive web app - Wikipedia</a></li>
<li><a href="https://learn.microsoft.com/en-us/microsoft-edge/progressive-web-apps/ux">Use Progressive Web Apps (PWAs) in Microsoft Edge</a></li>
<li><a href="https://firt.dev/notes/pwa-ios/">iOS PWA Compatibility － firt.dev</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters expressed frustration with Apple's refusal to support the standard, pointing to closed WebKit issues and accusing Apple of prioritizing App Store revenue. Some also criticized the linked demo app for not actually implementing the advertised functionality, while others shared positive use cases for PWAs on privacy-focused Android distributions like GrapheneOS.

**Tags**: `#PWA`, `#web-standards`, `#Microsoft Edge`, `#Apple`, `#browser-platforms`

---

<a id="item-7"></a>
## [Open-source TableTop-Beamer projects atmospheric visuals onto board games](https://github.com/McFredward/TableTop-Beamer) ⭐️ 7.0/10

A new open-source project called TableTop-Beamer uses a short-throw ceiling projector to beam animations—such as alarms, lights, intruders, and space backdrops—onto tabletop board games, triggered in real time from a phone. It gained attention on Hacker News with 337 points and 70 comments. This project demonstrates a practical, low-cost approach to enhancing physical board games with dynamic visuals, potentially opening new possibilities for immersive tabletop experiences. It also sparks debate about whether such technology adds value or burdens players and game masters. The system uses a short-throw ceiling projector and is controlled via a phone, allowing room-by-room triggering of effects in real time. It is specifically designed for board games rather than tabletop role-playing games, and the projection mapping enhances the existing board without requiring a game master.

hackernews · coconutrandom · Dec 12, 17:02 · [Discussion](https://news.ycombinator.com/item?id=50867196)

**Background**: Projection mapping is a technique that uses projectors to overlay digital visuals onto physical surfaces, often used in art installations and live events. Interactive tabletop systems combine projectors with sensors like cameras or LiDAR to create responsive surfaces, but consumer adoption has been limited. TableTop-Beamer is an open-source DIY project that brings this technology to board gaming, where players typically use physical components like cards and miniatures.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/McFredward/TableTop-Beamer">McFredward/ TableTop -Beamer: Atmospheric projection mapping for...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50867196">TableTop -Beamer: Atmospheric projection mapping ... | Hacker News</a></li>

</ul>
</details>

**Discussion**: Commenters compared the project to DynamicLand/Realtalk and Tilt Five, noting that similar ideas have struggled commercially but may now be more viable with cheaper, brighter projectors. Some argued that such tech detracts from the 'theatre of the mind' and burdens game masters with asset creation, while others questioned why not simply use a large flatscreen TV as a table.

**Tags**: `#projection-mapping`, `#board-games`, `#computer-vision`, `#interactive-displays`, `#open-source`

---

<a id="item-8"></a>
## [ZINC: OCaml Bytecode CPU Implemented on FPGA](https://www.tunbury.org/2026/12/02/zinc-fpga/) ⭐️ 7.0/10

Mark Elvers built ZINC, a 32-bit CPU whose instruction set is OCaml bytecode, on a Digilent Nexys A7-100T FPGA using the Hardcaml library. The design achieves lockstep compatibility with ocamlrun and can boot the unmodified OCaml 5.5.2 toplevel from DDR2 memory. This project demonstrates that a high-level language's bytecode can be directly executed in hardware, opening possibilities for using such a machine as a hardware root of trust for bootstrapping compilers and secure systems. It also provides a concrete example for discussions about reducing the trusted computing base in language runtimes. The core uses 32-bit values, with 31-bit tagged integers and pointers as byte addresses, matching 32-bit OCaml semantics. The implementation is written in Hardcaml, an OCaml-based hardware description language, and runs on the Nexys A7-100T board.

hackernews · UncleOxidant · Dec 12, 21:13 · [Discussion](https://news.ycombinator.com/item?id=50869674)

**Background**: OCaml's bytecode compiler targets the ZINC abstract machine, a stack-based virtual machine introduced with Caml Light and still implemented by ocamlrun today. FPGA (Field-Programmable Gate Array) devices allow custom digital circuits to be configured in hardware, making it possible to implement a CPU tailored to a specific instruction set. Hardcaml is an OCaml library for designing hardware circuits, enabling hardware description within the OCaml ecosystem.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tunbury.org/2026/12/02/zinc-fpga/">ZINC: an OCaml bytecode CPU on a Nexys A7 | Tunbury.ORG</a></li>
<li><a href="https://github.com/ujamjar/hardcaml-zinc">ujamjar/hardcaml- zinc : HardCaml implementation of the OCaml ZINC ...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50869674">Zinc : An OCaml Bytecode CPU on FPGA | Hacker News</a></li>

</ul>
</details>

**Discussion**: Commenters discussed using minimal Haskell or OCaml via ZINC as a bootstrap for GCC, and one shared a similar past project implementing the Warren Abstract Machine on an FPGA with Prolog. Others drew parallels to .NET IL and the JavaStation, highlighting interest in hardware-level language bootstrapping and root-of-trust systems.

**Tags**: `#FPGA`, `#OCaml`, `#bytecode`, `#compilers`, `#hardware`

---

<a id="item-9"></a>
## [Ask HN: Favorite Niche Book Recommendations](https://news.ycombinator.com/item?id=50865757) ⭐️ 6.0/10

An Ask HN thread titled 'What are your favorite niche books?' gathered 387 points and 440 comments, with users sharing overlooked but fascinating book recommendations across domains like science, design, and philosophy. This thread provides a community-curated list of high-quality, lesser-known books that can offer deep insights beyond mainstream reading lists, benefiting lifelong learners and professionals seeking interdisciplinary knowledge. Recommendations include Harold McGee's 'On Food and Cooking' for kitchen science, the 'Oxford Handbook of <TOPIC>' series for academic overviews, Christopher Alexander's 'A Pattern Language' for design, and Vannevar Bush's 'Pieces of the Action' for life lessons.

hackernews · Rocka24 · Dec 12, 14:19

**Background**: Ask HN is a recurring Hacker News feature where the community answers open-ended questions. Niche books are those that are less widely known but highly valuable within specific fields, often recommended by practitioners for their unique perspectives.

**Discussion**: Commenters enthusiastically shared personal anecdotes about how specific books impacted their careers and thinking, with a focus on practical wisdom and interdisciplinary insights. The overall sentiment is positive and appreciative of the diverse recommendations.

**Tags**: `#books`, `#recommendations`, `#hacker-news`, `#community-discussion`, `#learning`

---

<a id="item-10"></a>
## [Datasette adds 'Sign in with Bluesky' via new AT Protocol plugin](https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/) ⭐️ 6.0/10

Simon Willison released datasette-auth-atproto 0.1, a new plugin that lets users sign in to any Datasette instance using a Bluesky account or other AT Protocol identity. Unlike datasette-auth-github, it requires no prior OAuth provider configuration and works immediately after installation. This offers a passwordless, zero-setup authentication option for Datasette, lowering the barrier for adding login to data applications. It also demonstrates a novel pattern for using decentralized AT Protocol identities as OAuth-like credentials without third-party dashboards. The plugin uses a URL-like handle (e.g., simonwillison.net) as the identity to initiate sign-in, similar to OpenAI's approach. It is released as version 0.1 and is accompanied by an Advent Day 12 video that also introduces Datasette's authentication and permissions model.

rss · Simon Willison · Dec 12, 23:54

**Background**: Datasette is an open-source tool for exploring and publishing data, with a built-in permissions system that plugins can extend. The AT Protocol (ATproto) is the decentralized protocol behind Bluesky, providing self-authenticating identities that can be used across services. Traditional OAuth with providers like GitHub or Google requires registering an app and configuring secrets in provider dashboards, which the AT Protocol approach avoids.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AT_Protocol">AT Protocol</a></li>
<li><a href="https://docs.datasette.io/en/stable/authentication.html">Authentication and permissions - Datasette documentation</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#authentication`, `#bluesky`, `#at-protocol`, `#oauth`

---

<a id="item-11"></a>
## [uv 0.13.15 adds CPython 3.14.11/3.15.3 and fixes caching bugs](https://github.com/astral-sh/uv/releases/tag/0.13.15) ⭐️ 4.0/10

Astral released uv 0.13.15 on 2026-12-12, a patch update that adds managed CPython 3.14.11 and 3.15.3 builds, updates PyPy 3.12.15 to build 8.1.1, and refreshes managed CPython 3.11–3.16 builds to bundle pip 26.3.1 with a single OpenSSL copy on Linux and macOS. It also fixes several bugs in uv publish's --allow-insecure-host handling, weak ETag cache revalidation, and restarting interrupted wheel downloads. This release keeps uv's managed Python toolchain current with the latest CPython patch versions and improves the reliability of publishing, caching, and downloading, which matters for teams relying on uv in CI and production workflows. The caching fix in particular reduces unnecessary re-downloads, saving bandwidth and time for users with large dependency sets. The --allow-insecure-host fix ensures the flag only applies to matching hosts during trusted publishing and attestation signing in uv publish, tightening security. The caching change uses weak ETags to revalidate cached responses without re-downloading unchanged content, and restarts interrupted wheel downloads from the beginning when the original ETag is weak, missing, or changed.

github · astral-releases-bot[bot] · Dec 12, 10:36

**Background**: uv is an extremely fast Python package and project manager written in Rust by Astral, designed as a drop-in replacement for pip, pip-tools, and virtualenv. It can manage its own Python installations, downloading prebuilt CPython and PyPy builds so users don't need a system Python. ETags are HTTP headers used for cache validation, and weak ETags allow semantically equivalent but not byte-identical responses to be reused, which is relevant to uv's package download caching.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/astral-sh/uv">GitHub - astral-sh/uv: An extremely fast Python package and ... Installation | uv - Astral astral/uv - Docker Image uv: Python packaging in Rust - Astral Astral: High-performance Python tooling uv · PyPI</a></li>
<li><a href="https://docs.astral.sh/uv/">uv - Astral</a></li>
<li><a href="https://http.dev/etag">ETag - Expert Guide to HTTP headers</a></li>

</ul>
</details>

**Tags**: `#python`, `#package-management`, `#uv`, `#release-notes`, `#tooling`

---

<a id="item-12"></a>
## [Browser Cat Petting Simulator Draws Playful HN Discussion](https://pet-the-cat.pages.dev/) ⭐️ 4.0/10

A browser-based cat petting simulator was shared on Hacker News, where users noted that gently petting the cat makes its tail wag, but the cat does not react to other actions such as petting too fast or in the wrong spot. This lighthearted toy project sparked amusing discussion on Hacker News, with commenters comparing its limited interactivity to the capabilities of modern coding agents and suggesting improvements for realism. The simulator only responds to gentle petting with a tail wag, and users found no way to trigger other reactions like biting; the author also created a horse riding simulator at ride-the-horse.pages.dev.

hackernews · cainxinth · Dec 12, 20:19 · [Discussion](https://news.ycombinator.com/item?id=50869171)

**Background**: Browser-based interactive toys are small web projects, often built with HTML, CSS, and JavaScript, that provide simple playful experiences. They are commonly shared on Hacker News, where the community discusses their technical merit and entertainment value.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/">Hacker News</a></li>
<li><a href="https://reporank.net/en/repo/estherliu-lab-momo-soft-play.html">MOMO: Interactive Soft Character Web Experience - Open Source...</a></li>

</ul>
</details>

**Discussion**: Commenters found the simulator amusing but criticized its lack of reactivity: one noted the cat never bites no matter what, another said it is worse than expected given modern coding agents, and a third joked that realism would require half-healed scratch marks.

**Tags**: `#interactive-web`, `#toy-project`, `#hacker-news`, `#web-demo`, `#casual`

---