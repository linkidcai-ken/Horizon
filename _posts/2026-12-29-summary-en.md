---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 11 items, 11 important content pieces were selected

---

1. [Ansible Galaxy Registry Breached via Zero-Day Supply Chain Attack](#item-1) ⭐️ 8.0/10
2. [Linux man-pages project ends maintenance due to lack of funding](#item-2) ⭐️ 8.0/10
3. [OpenSSH 10.7: Massive Security Fixes, Post-Quantum Push, Compression Dropped](#item-3) ⭐️ 8.0/10
4. [Claymation: A Three.js Tool for Stop-Motion Animation](#item-4) ⭐️ 7.0/10
5. [Hacker News Debates 'DeClaude' Boycott and Cloud AI Privacy](#item-5) ⭐️ 7.0/10
6. [Morris Worm source code recovered after 38 years](#item-6) ⭐️ 7.0/10
7. [DeepSeek Engineer's Essay on China's AI Wartime Mindset](#item-7) ⭐️ 7.0/10
8. [Tool checks if Claude Desktop's hidden device check ran](#item-8) ⭐️ 7.0/10
9. [Works Entering the Public Domain in 2027](#item-9) ⭐️ 6.0/10
10. [Developer Adapts Old cRPGs for Miyoo Flip Handheld](#item-10) ⭐️ 6.0/10
11. [PLOS Study Probes Mosquito Biting Preferences at Music Festival](#item-11) ⭐️ 5.0/10

---

<a id="item-1"></a>
## [Ansible Galaxy Registry Breached via Zero-Day Supply Chain Attack](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Security firm Lava discovered that an attacker exploited a zero-day vulnerability to compromise Ansible Galaxy's production infrastructure starting December 7, and the Ansible community has since confirmed the security incident. StepSecurity recovered the attacker's own uploads, which targeted Galaxy credentials and users' GitHub OAuth tokens, and verified 1,026 collection versions published during the exposure window. Ansible Galaxy is the official distribution hub for Ansible collections and roles used by countless DevOps teams, so a compromise there creates a software supply-chain risk of malicious updates flowing through trusted packages to organizations worldwide. Any organization that pulled collections from Galaxy, directly or via a mirror or cache, since December 7 should verify the integrity of what it installed. Users can check installed content with the `ansible-galaxy collection verify` command, and the community has circulated guidance on how to list which collections and roles are installed, their versions, paths, sources, and install dates. A related caveat is that the attack also touched Galaxy's own credentials and users' GitHub OAuth tokens, so token revocation may be warranted in addition to content verification.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**Background**: Ansible is an open-source IT automation tool whose reusable content is packaged as collections (bundles of playbooks, roles, modules, and plugins) and standalone roles. Ansible Galaxy is the official public registry where users download this content, making it a high-value target for supply-chain attacks; organizations can reduce exposure by using private repositories such as a self-hosted Pulp 3 Galaxy server or Red Hat's Private Automation Hub. Package registries like Galaxy, npm, and Docker Hub are increasingly seen as the weakest link in software supply chains because a single compromised account or server can push malicious code to many downstream users.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure">Ansible Galaxy Compromise: What We Verified Across 1,026 ...</a></li>
<li><a href="https://docs.ansible.com/projects/ansible/latest/collections_guide/index.html">Using Ansible collections — Ansible Community Documentation</a></li>

</ul>
</details>

**Discussion**: Commenters broadly agreed that package manager repositories are currently the highest-risk attack surface, with one noting that cheap NAS and mini-PC hardware had encouraged self-hosting but that exposed services should now be moved behind a VPN. Others drew a parallel to how AI may let attackers bypass protections built for a pre-AI threat model, and one commenter cross-posted a guide on checking which collections and roles are installed, their versions, paths, sources, and dates to the Ansible forum after the original comment was lost.

**Tags**: `#security`, `#supply-chain`, `#ansible`, `#devops`, `#open-source`

---

<a id="item-2"></a>
## [Linux man-pages project ends maintenance due to lack of funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

The Linux man-pages project, which provides the official manual pages for the Linux kernel and C library, is no longer being maintained due to a lack of funding. The announcement was made on a public mailing list, prompting widespread discussion about the sustainability of open-source documentation. Man pages are a primary reference for developers and system administrators, and their abandonment could degrade the quality and accuracy of Linux documentation. This highlights a broader crisis in funding critical open-source infrastructure and the vulnerability of projects dependent on a single maintainer. The project was maintained by Michael Kerrisk from 2004 to 2021, and his successor has now also stepped down. The lack of funding means no one is paid to review patches, update pages for new kernel features, or ensure consistency across the documentation set.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**Background**: Man pages are the traditional form of software documentation on Unix and Unix-like systems, accessed via the `man` command. The Linux man-pages project, hosted at man7.org, is the canonical source for documentation of Linux system calls, library functions, and file formats. Open-source maintainership often relies on volunteering or inconsistent funding, which can lead to burnout and project abandonment.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Man_page">man page - Wikipedia</a></li>
<li><a href="https://man7.org/linux/man-pages/">Linux man pages online</a></li>
<li><a href="https://dev.to/opensauced/maintainer-month-enhancing-support-for-open-source-maintainers-36km">Maintainer Month: Enhancing Support for Open Source Maintainers</a></li>

</ul>
</details>

**Discussion**: Commenters expressed alarm at the loss, with some noting that technical writing roles have been heavily impacted by AI, leading to layoffs and difficulty finding work. Others shared experiences that AI-generated documentation is often poorly organized and requires significant human guidance, questioning whether AI can replace expert maintainers.

**Tags**: `#Linux`, `#open-source`, `#documentation`, `#maintenance`, `#funding`

---

<a id="item-3"></a>
## [OpenSSH 10.7: Massive Security Fixes, Post-Quantum Push, Compression Dropped](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 has been released with an unprecedented number of bug fixes, including several with security impact, and represents the project's initial response to growing uncertainty about classical cryptography such as finite-field and elliptic-curve cryptography in 256-bit prime fields. The release also drops transport-layer compression and includes post-quantum cryptography enhancements. The unusually large batch of fixes—more changes in 2.5 months than in all of 2025—and the project's stated intent to release more often mean administrators should expect faster patch cadence for a ubiquitous remote-access tool. The post-quantum work and compression removal signal a broader shift toward hardening SSH against both future quantum threats and side-channel risks. The release notes state that more changes were committed between openssh-10.6 and 10.7 than in the entirety of 2025, and the project says it will release more often to get fixes out faster after a surge of AI-assisted vulnerability reports. Transport-layer compression is removed, following 10.6's disabling of the LZ77 dictionary coder to address a cross-channel side channel.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**Background**: OpenSSH is the most widely deployed implementation of the SSH protocol, used for secure remote login and file transfer across servers, cloud instances, and network devices. Post-quantum cryptography refers to algorithms designed to resist attacks from future quantum computers; OpenSSH has been adding hybrid key exchange such as mlkem768x25519-sha256, which combines the NIST-standardized ML-KEM with classical X25519. Transport-layer compression in SSH (RFC 4253) has long been questioned for violating separation of concerns and, more recently, for enabling compression side-channel attacks.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openssh.org/pq.html">OpenSSH: Post-Quantum Cryptography</a></li>
<li><a href="https://runtimewire.com/article/openssh-10-6-compression-side-channel-fixes">OpenSSH 10.6 disables LZ77 in SSH compression after side ...</a></li>
<li><a href="https://fosswire.org/news/openssh-107-ships-security-fixes-as-ai-assisted-bug-reports">OpenSSH 10.7 ships security fixes as AI-assisted bug reports ...</a></li>

</ul>
</details>

**Discussion**: Commenters welcomed the removal of transport-layer compression as a long-overdue fix for separation-of-concerns and cryptographic concerns, and shared related post-quantum SSH preview packages for Ubuntu. Others raised practical questions about ECDSA nonce reuse and whether operational guidance such as ensuring VMs use virtio-rng is still needed, while one asked whether a minimal modern OpenSSH subset exists for reducing attack surface.

**Tags**: `#openssh`, `#security`, `#cryptography`, `#post-quantum`, `#release`

---

<a id="item-4"></a>
## [Claymation: A Three.js Tool for Stop-Motion Animation](https://github.com/fournarin/claymation) ⭐️ 7.0/10

A developer released Claymation, an open-source web tool built with Three.js that lets users create claymation-style stop-motion animations directly in the browser. The project gained strong community attention, earning 699 points and 118 comments on Hacker News. The tool demonstrates how Three.js can make creative animation accessible to non-experts, with particular appeal for education and children's creative play. Its warm reception highlights continued interest in browser-based creative coding tools that lower the barrier to 3D animation. The project is a creative-coding experiment rather than a major technical breakthrough, and commenters noted that its output looks more like polished stop-motion with a claymation style than authentic claymation, lacking the material imperfections of real clay. It is hosted on GitHub as an open-source repository.

hackernews · _doctor_love · Dec 28, 16:52 · [Discussion](https://news.ycombinator.com/item?id=51090336)

**Background**: Three.js is an open-source JavaScript library for building 3D scenes in the browser using WebGL and WebGPU, widely used for creative coding and interactive graphics. Stop-motion animation is a filmmaking technique in which physical objects are moved in small increments and photographed frame by frame, and claymation is a form of stop-motion using sculpted modeling clay characters and sets. Traditionally, claymation is a meticulous process that can take months or years for feature-length films, so a browser tool that simulates the style offers a much faster way to experiment.

<details><summary>References</summary>
<ul>
<li><a href="https://threejs.org/">Three . js – JavaScript 3 D Library</a></li>
<li><a href="https://en.wikipedia.org/wiki/Stop_motion">Stop motion - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Claymation">Claymation - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were overwhelmingly positive, with one parent reporting that their kids enjoyed the tool and then played with real clay afterward, and another praising the clay drawing interface as delightful. A notable critique was that the animations feel uncanny because they are too perfect and lack the material variation a human animator would introduce, while others shared nostalgia for 1990s frame-capture experiments and classic claymation TV series.

**Tags**: `#Three.js`, `#creative-coding`, `#animation`, `#web-development`, `#stop-motion`

---

<a id="item-5"></a>
## [Hacker News Debates 'DeClaude' Boycott and Cloud AI Privacy](https://de-claude.net/) ⭐️ 7.0/10

A Hacker News discussion around the 'DeClaude' site drew 1,388 points and 308 comments, with users debating Anthropic's recent controversies, the privacy risks of cloud AI, and the fragility of LLM vendor loyalty. The thread was sparked by reports that Anthropic's next Opus model will block LLM pretraining research for all users except itself, prompting calls for a boycott. The backlash highlights how quickly developer trust in an AI vendor can erode, and it raises broader questions about data retention and privacy when prompts are sent to cloud-based LLM providers. It also underscores that, despite vendor lock-in concerns, many users perceive switching costs between LLM providers as low enough to abandon a platform overnight. The discussion references a reported trojan pushed to certain Claude Desktop installs and an Anthropic employee's public comment that Claude should be able to kill people under certain circumstances, though these claims are community assertions rather than verified facts. Anthropic's privacy documentation states that Incognito chats are not used for model training, while other reporting notes that prompts to its most capable models are retained for 30 days.

hackernews · hdjY28 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093837)

**Background**: Anthropic is the AI company behind the Claude family of large language models, offered both as a consumer chat product and via API. The 'DeClaude' movement emerged after Anthropic announced that its next Opus model would block LLM pretraining research for all users except itself, a policy that developers and researchers viewed as anti-competitive. Cloud AI providers typically retain user prompts for a period to improve models or meet compliance needs, which is why privacy-conscious users increasingly seek local or provider-neutral alternatives.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomsguide.com/ai/claude/anthropic-facing-declaude-boycott-over-claude-opus-5-6-limits-and-secret-downgrades-to-older-ai-models">Anthropic facing ' deClaude ' boycott over Claude Opus... | Tom's G...</a></li>
<li><a href="https://officechai.com/ai/declaude-anthropic/">Many X Users " Declaude " After Anthropic Blocks Access To AI...</a></li>
<li><a href="https://privacy.claude.com/en/articles/10023580-is-my-data-used-for-model-training">Is my data used for model training? | Anthropic Privacy Center</a></li>

</ul>
</details>

**Discussion**: Commenters were largely critical of Anthropic, with one noting the company went from 'the best' to a 'fall from grace' in months, and another arguing that LLMs have 'no moat' and 'virtually zero switching cost,' making vendor loyalty fragile. Others shared concerns about cloud LLM providers leaking user ideas, and one developer promoted an agent-agnostic document layer as an alternative to Claude Docs.

**Tags**: `#AI`, `#Anthropic`, `#privacy`, `#LLM`, `#Hacker News`

---

<a id="item-6"></a>
## [Morris Worm source code recovered after 38 years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

An investigator tracked down and recovered the original source code of the 1988 Morris Worm after 38 years, publishing the findings in a Stratosphere IPS blog post dated December 26, 2026. The recovery was made by contacting more than 30 people involved in the worm's original analysis, and the code has been posted to the Internet Archive. The Morris Worm is widely regarded as the first major internet worm and a founding event in modern cybersecurity, so recovering its original source code provides a primary artifact for malware history research and archival practice. The case also highlights unresolved questions about provenance and custody of historical security artifacts. The worm was a self-replicating program that affected VAX computers and SUN-3 workstations running 4.2 and 4.3 Berkeley UNIX, spreading via fingerd, sendmail, and trusted hosts and hitting roughly 10% of the then-internet. The investigator's account notes that Robert Morris, the worm's author, is conspicuously absent from the list of people contacted, and the article has been criticized as AI-bloated.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**Background**: The Morris Worm of November 2, 1988 was a self-replicating program that spread across VAX and SUN-3 machines running Berkeley UNIX, causing about 6,000 machines to halt within roughly 24 hours. It led to the first conviction under the Computer Fraud and Abuse Act and prompted the creation of CERT. In archival science, provenance refers to the origin, custody, and ownership of an item, which is why questions about who held the recovered code matter.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://breachroad.com/en/blog/morris-worm-1988/">Morris Worm ( 1988 ): How It Worked and What It Broke</a></li>
<li><a href="https://en.wikipedia.org/wiki/Archival_science">Archival science - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters noted that Robert T. Morris later co-founded ViaWeb and Y Combinator with Paul Graham, and one linked directly to the archived source code on archive.org. Several raised concerns about provenance, asking whether the author attempted FOIA requests to three-letter agencies and questioning how the author is "not authorized" to say who held the archives.

**Tags**: `#security`, `#malware-history`, `#morris-worm`, `#source-code-recovery`, `#cybersecurity`

---

<a id="item-7"></a>
## [DeepSeek Engineer's Essay on China's AI Wartime Mindset](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

A translated essay by an engineer at DeepSeek, the Hangzhou-based AI company behind the open-weight DeepSeek-R1 model, reflects on the intense, almost wartime atmosphere of Chinese AI development and the feeling of living in an illusory 'golden age of humanity.' The piece was posted on fredgao.com and drew 357 points and 197 comments on Hacker News. The essay offers a rare insider view of the cultural and geopolitical pressures shaping Chinese AI labs, fueling debate over whether such rhetoric reflects genuine belief, national mobilization, or propaganda. It also highlights the growing role of open-weight models in the global AI competition and how engineers on different sides frame their work. Commenters noted that the translation is somewhat opinionated: the original Chinese phrase '有种人类黄金时代的错觉' explicitly calls the golden age an illusion, a nuance softened in the published English. One reader also shared a more literal Gemini translation for comparison, and the essay is commentary rather than a technical announcement.

hackernews · airhangerf15 · Dec 28, 19:51 · [Discussion](https://news.ycombinator.com/item?id=51093131)

**Background**: DeepSeek is a Chinese AI company founded in July 2023 by Liang Wenfeng and funded by the hedge fund High-Flyer; it is known for releasing open-weight large language models such as DeepSeek-R1 in January 2025. China's AI community operates amid intense competition with U.S. labs and a broader national push toward technological self-reliance, which shapes the 'wartime' framing described in the essay. Open-weight models are models whose parameters are publicly released, allowing anyone to run or fine-tune them locally.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/DeepSeek_(Company)">DeepSeek (Company)</a></li>
<li><a href="https://carnegieendowment.org/research/2026/11/what-does-china-think-about-an-ai-slowdown">What Does China Think About an AI Slowdown? | Carnegie ...</a></li>

</ul>
</details>

**Discussion**: Commenters were divided: some found the essay surreal and questioned whether it reflects brainwashing, a country-wide belief, or propaganda, while others saw it as a breath of fresh air compared with statements from some Anthropic engineers. Several readers argued that open models are essential for reducing reliance on big data centers, and others focused on correcting translation nuances in the original Chinese.

**Tags**: `#AI`, `#DeepSeek`, `#open-source`, `#geopolitics`, `#translation`

---

<a id="item-8"></a>
## [Tool checks if Claude Desktop's hidden device check ran](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

A GitHub project called Umber-Finch-check lets users verify whether an encrypted module named Umber Finch, discovered inside Claude Desktop by LiteLoaderCC, executed on their machine. The tool gained 778 points and 272 comments on Hacker News, prompting discussion about undisclosed telemetry and privacy policy compliance. This controversy highlights growing scrutiny of AI desktop applications that bundle hidden telemetry, and it gives users a practical way to audit vendor behavior. It also raises questions about whether such device checks violate privacy policies and trust expectations. According to reports, the Umber Finch module could generate a 136-field report covering hardware identifiers, TPM and Secure Boot status, proxy and port data, and keyboard and mouse input counts, and Anthropic's servers could unlock it after sign-in. Anthropic has since disabled the component, but has not clarified what data was actually collected or how it was used.

hackernews · prototo3 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093851)

**Background**: Claude Desktop is Anthropic's desktop client for its Claude AI assistant. Telemetry generally refers to operational data such as crash reports and product analytics that an application sends back to its vendor; Anthropic's documentation says its default telemetry contains no prompt or response content. The Umber Finch module was an encrypted executable that could be remotely unlocked, which is why users wanted to check whether it had run on their systems.

<details><summary>References</summary>
<ul>
<li><a href="https://tech.yahoo.com/ai/claude/articles/anthropic-disables-hidden-claude-desktop-150500060.html">Anthropic disables hidden Claude Desktop device-inspection ...</a></li>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">GitHub - LayoutXML/Umber-Finch-check: Check whether Claude ...</a></li>
<li><a href="https://claude.com/docs/third-party/claude-desktop/telemetry">Telemetry and connections to Anthropic - Claude.ai Documentation</a></li>

</ul>
</details>

**Discussion**: Commenters debated whether the hidden check is illegal given the privacy policy, how it differs from ordinary call-home telemetry, and why an encrypted executable is more concerning than standard OS-level data collection. Some criticized Anthropic's paternalistic attitude toward users, while others suggested tools should show affected locations and steps rather than require users to review code.

**Tags**: `#privacy`, `#telemetry`, `#anthropic`, `#claude-desktop`, `#security`

---

<a id="item-9"></a>
## [Works Entering the Public Domain in 2027](https://publicdomainreview.org/features/entering-the-public-domain/2027/) ⭐️ 6.0/10

The Public Domain Review has published its annual overview of works whose copyright expires on January 1, 2027, including the Futura typeface, the Japanese silent film The 26 Martyrs of Japan (1931), Histoire de Babar, and chess classics by Tarrasch and Znosko-Borovsky. The list was widely discussed on Hacker News, drawing 345 points and 111 comments. The annual list highlights how copyright expiration unlocks cultural works for free reuse, digitization, and preservation, and it fuels ongoing debate over whether current copyright terms are too long. It affects creators, archivists, educators, and anyone who wants to legally access or build upon older works. Under U.S. law, works published before 1978 with a 95-year term enter the public domain on January 1 of the year after expiration, so 1931 publications become free in 2027; in most other countries the term is life of the author plus 50 or 70 years. Commenters noted that many newly public works, such as The 26 Martyrs of Japan, still lack high-quality digitizations with English subtitles.

hackernews · ChrisArchitect · Dec 28, 19:39 · [Discussion](https://news.ycombinator.com/item?id=51092981)

**Background**: Copyright term is the length of time a work remains protected before passing into the public domain, where it can be freely used without permission. In the United States, the 1998 Copyright Term Extension Act extended terms for older works to 95 years, effectively freezing the public domain's advancement for two decades until 2019. Since then, a new batch of works has entered the public domain each January 1, making the annual list a recurring cultural event.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Copyright_term">Copyright term - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Public_domain_in_the_United_States">Public domain in the United States - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Copyright_Term_Extension_Act">Copyright Term Extension Act - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters expressed enthusiasm for specific entries such as the Futura typeface, The 26 Martyrs of Japan, Histoire de Babar, and classic chess books, while one widely echoed view called the current system "absolute insanity" and proposed a tiered renewal scheme where copyright holders pay exponentially increasing fees to extend protection. Others hoped that newly public films would receive high-quality digitizations with English subtitles.

**Tags**: `#public-domain`, `#copyright`, `#intellectual-property`, `#culture`, `#hacker-news`

---

<a id="item-10"></a>
## [Developer Adapts Old cRPGs for Miyoo Flip Handheld](https://max.engineer/miyoo-flip-crpgs) ⭐️ 6.0/10

A developer published a project adapting classic computer role-playing games (cRPGs) to run on the Miyoo Flip, a budget clamshell retro handheld, with custom work on small-screen UI and gamepad controls. The write-up highlights solutions for tiny text and mouse-driven interfaces, including d-pad character control in games like Baldur's Gate. This project addresses the two main barriers to playing desktop cRPGs on handhelds—unreadable small text and mouse-based controls—and shows how community-driven ports can extend the life of classic PC games on inexpensive hardware. It is a niche but instructive example of UI and input adaptation for retro gaming devices. The Miyoo Flip is a clamshell handheld powered by a RockChip RK3566 chipset with a 3.5-inch IPS display and 1GB RAM, and the project leverages PortMaster, a tool for running native PC game ports on Linux-based retro handheld firmwares. The author notes that combat with a six-person party may be slower due to the gamepad-driven controls, and the small screen remains a readability challenge.

hackernews · hakunin · Dec 28, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51093092)

**Background**: cRPGs (computer role-playing games) are a genre defined by deep character customization, party management, branching narratives, and stat-driven systems, often adapted from tabletop RPGs; classics like Baldur's Gate and Fallout were designed for desktop monitors with mouse and keyboard. The Miyoo Flip is a budget clamshell retro handheld with a 3.5-inch screen, and PortMaster is a community tool embedded in custom firmwares such as ArkOS and JELOS that lets users install native PC game ports without emulation.

<details><summary>References</summary>
<ul>
<li><a href="https://handhelds.oldmanhub.com/en/handheld/miyoo-355-flip">Miyoo Flip : A Clamshell Retro Handheld with RK3566 Power</a></li>
<li><a href="https://zyperos.com/blog/zyperos-portmaster/">PortMaster on Your Retro Handheld : Setup and Ports</a></li>
<li><a href="https://en.wikipedia.org/wiki/Role-playing_video_game">Role-playing video game - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters praised the effort to overcome the small-text and mouse-control hurdles, with one noting that d-pad character control in Baldur's Gate looks great but party combat may be slow. Others raised readability concerns on a 3.5-inch screen, pointed out that PortMaster already officially supports Fallout 1 and 2, and suggested additional ports such as Descent, Gabriel Knight, and Star Trek adventure games.

**Tags**: `#retro-gaming`, `#handhelds`, `#cRPG`, `#UI-design`, `#PortMaster`

---

<a id="item-11"></a>
## [PLOS Study Probes Mosquito Biting Preferences at Music Festival](https://journals.plos.org/plosntds/article?id=10.1371/journal.pntd.0014875) ⭐️ 5.0/10

A PLOS Neglected Tropical Diseases study, described as the largest of its kind, investigated mosquito attraction among festivalgoers at the Lowlands Festival in the Netherlands using a pop-up laboratory called the Mosquito Magnet Trial. The cross-sectional study examined how factors such as noise and intoxication relate to differences in mosquito biting among attendees. The study offers rare large-scale empirical data on why some people attract more mosquito bites than others, a question that remains largely mysterious despite its relevance to public health and vector-borne disease risk. Its festival setting also tests how real-world behaviors like alcohol consumption and noise exposure might influence biting rates. The research was conducted as a cross-sectional study in a pop-up laboratory at the Lowlands Festival in the Netherlands, and the manuscript was provisionally accepted for publication in PLOS Neglected Tropical Diseases. The study's title references blood, sweat, and beers, highlighting its focus on noise and intoxication as potential factors.

hackernews · bookofjoe · Dec 28, 19:36 · [Discussion](https://news.ycombinator.com/item?id=51092939)

**Background**: Mosquitoes are known to respond strongly to carbon dioxide, which is why CO2-based traps such as dry ice or cylinder-fed traps are widely used in surveillance and control programs. Human landing catches are a standard method for measuring mosquito biting rates, but individual susceptibility to bites varies widely and is not fully understood. The PLOS study applies these entomological concepts to a large public event to examine real-world biting preferences.

<details><summary>References</summary>
<ul>
<li><a href="https://journals.plos.org/plosntds/article?id=10.1371/journal.pntd.0014875">Blood, sweat, and beers: Investigating mosquito biting ...</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC13854900/">Blood, sweat, and beers: Investigating mosquito biting ...</a></li>
<li><a href="https://pubmed.ncbi.nlm.nih.gov/43165524/">Blood, sweat, and beers: Investigating mosquito biting ...</a></li>

</ul>
</details>

**Discussion**: Commenters shared personal anecdotes about being mosquito magnets versus being immune to bites, with some noting that reactions vary even among people living together. Others discussed practical trapping methods, noting that carbon dioxide-based one-way siphon traps are highly effective but clunky and expensive, and one commenter suggested gene drive as a way to eradicate human-biting mosquitoes.

**Tags**: `#entomology`, `#public health`, `#empirical study`, `#mosquitoes`, `#hackernews`

---