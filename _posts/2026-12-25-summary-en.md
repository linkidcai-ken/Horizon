---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

> From 9 items, 9 important content pieces were selected

---

1. [Backdoor Found in Upstream Anacron Versions 2.3-46 to 2.3-53](#item-1) ⭐️ 9.0/10
2. [Zero-click AirDrop exploit chain built from TLS bug and PDF flaw](#item-2) ⭐️ 8.0/10
3. [Arm Hackintosh Runs macOS with Custom Metal Driver for AMD RDNA3 GPUs](#item-3) ⭐️ 8.0/10
4. [Dutch court orders Meta to halt smart glasses sales](#item-4) ⭐️ 8.0/10
5. [Essay Praises Header Files for Explicit Interface Separation](#item-5) ⭐️ 7.0/10
6. [IBM Mainframes: Architecture, Longevity, and Why They Endure](#item-6) ⭐️ 6.0/10
7. [Amazon Sued for Violating Pregnant Workers Fairness Act](#item-7) ⭐️ 6.0/10
8. [dbshare.town Publishes SQLite Databases via AT Protocol](#item-8) ⭐️ 6.0/10
9. [National Security Archive Releases CIA Mexico City Station JFK Records](#item-9) ⭐️ 4.0/10

---

<a id="item-1"></a>
## [Backdoor Found in Upstream Anacron Versions 2.3-46 to 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

A local code-execution backdoor, tracked as CVE-2026-159651 with a CVSS 3.1 score of 7.0, was discovered in upstream anacron versions 2.3-46 through 2.3-53, introduced since December 2025. The affected code reached Debian testing and sid, Ubuntu 26.10 (Stonking), and Kali Linux, while Debian stable remains unaffected. This is a confirmed supply-chain backdoor in a widely packaged system utility, meaning any user able to create matching content in /tmp could potentially escalate to root on affected systems. Because anacron is installed by default on many desktop and laptop configurations, the incident raises serious questions about review processes for upstream changes to stable packages. The backdoor is triggered by a payload read from /tmp, requiring an attacker to be able to write files there, and it involves several moving parts that must be placed correctly. Debian trixie ships only anacron 2.3-43, so users not on testing or sid are unaffected, but Ubuntu 26.10 desktop, 27.04 dailies, and Debian testing live images include the vulnerable package.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**Background**: Anacron is a cron-like job scheduler designed for machines that are not running continuously, such as desktops and laptops; it runs daily, weekly, or monthly jobs that were missed while the system was offline. Supply-chain backdoors in open-source projects, such as the 2024 xz/liblzma incident, involve malicious code inserted into upstream source that then propagates into downstream distributions. This case follows that pattern, with a backdoor merged into an old, stable utility and subsequently packaged by multiple distributions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.geeksforgeeks.org/linux-unix/anacron-command-in-linux-with-examples/">anacron command in linux with examples - GeeksforGeeks</a></li>
<li><a href="https://www.bugcrowd.com/blog/supply-chain-backdoors-xz-liblzma-cve-2024-3094-and-what-we-currently-know/">Supply Chain Backdoors , xz/liblzma, CVE-2024-3094... | @Bugcrowd</a></li>
<li><a href="https://socket.dev/glossary/backdoor">Glossary: Backdoor | Socket</a></li>

</ul>
</details>

**Discussion**: Commenters mapped the affected versions across distributions, noting that Debian stable is safe while Ubuntu 26.10 and Kali shipped the vulnerable package. Several questioned how such a large, low-value change was merged into a stable package, suspecting rubber-stamping, and one provided a practical detection command using grep on /tmp/anacron-* files. Others debated the attacker's likely target and why a social-engineering effort would be limited to local privilege escalation.

**Tags**: `#security`, `#supply-chain`, `#linux`, `#open-source`, `#backdoor`

---

<a id="item-2"></a>
## [Zero-click AirDrop exploit chain built from TLS bug and PDF flaw](https://calif.io/research/airdrop) ⭐️ 8.0/10

Researchers at calif.io published a demonstration of a complete five-stage, zero-click AirDrop exploit chain on iOS that begins with a TLS bug allowing a laptop to impersonate the phone's owner, then delivers a malicious PDF that is automatically opened and leads to kernel code execution. The write-up also references a second attack and notes that the researchers are holding three additional critical iOS exploits, including a sandbox escape. A fully zero-click chain that requires no user interaction on iOS is among the most dangerous classes of mobile vulnerability, and combining AirDrop's proximity-based trust model with a PDF viewer flaw shows how individually moderate bugs can be chained into a complete compromise. The disclosure also raises uncomfortable questions about how long such exploits are held before being reported to Apple. The chain is described as five links long, starting with AirDrop impersonation via the TLS bug and ending in kernel code execution; Lockdown Mode mitigates the automatic file acceptance by prompting the user first, but the forged identity still works and the request can appear to come from the victim's own device or a trusted contact. The researchers state they are withholding three critical iOS exploits, including a sandbox escape, and it is unclear whether these were disclosed to Apple.

hackernews · tech234a · Dec 24, 21:42 · [Discussion](https://news.ycombinator.com/item?id=51043148)

**Background**: AirDrop is Apple's proximity-based file transfer feature, which relies on TLS-based identity and authentication to decide whether a nearby device should be trusted to send files. Zero-click exploits are attacks that succeed without any action from the victim, making them especially valuable to attackers and difficult to defend against. PDF viewers are a recurring target on iOS because they parse complex, attacker-controlled files, and Apple's CoreGraphics framework has been patched multiple times for PDF-related memory safety bugs.

<details><summary>References</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug, plus a second attack...</a></li>
<li><a href="https://arxiv.org/pdf/2606.26967">Protocol Prying: Systematic Vulnerability Research in the Apple...</a></li>
<li><a href="https://decalage.info/CVE-2026-86950/">How to detect PDFs exploiting CVE-2026-86950 | >> Decalage</a></li>

</ul>
</details>

**Discussion**: Commenters were struck by how frequently iOS PDF viewers fall to this class of exploit, with one asking why the viewer or its library isn't placed in a sandbox, and another noting that the combination of the AirDrop and PDF bugs is 'absolutely fatal.' A third commenter pressed on the ethics of the disclosure, asking whether the three withheld critical exploits, including a sandbox escape, were reported to Apple or are being held until a nation state acquires them, while noting that Lockdown Mode blocks automatic file acceptance but not the forged identity.

**Tags**: `#security`, `#iOS`, `#AirDrop`, `#exploit-chain`, `#TLS`

---

<a id="item-3"></a>
## [Arm Hackintosh Runs macOS with Custom Metal Driver for AMD RDNA3 GPUs](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling documented building an Arm-based Hackintosh that boots macOS 27 natively on a System76 Thelio Astra with an Ampere Altra Max 128-core CPU, using a custom Metal driver for discrete AMD RDNA3 GPUs. He also demonstrated a Raspberry Pi 5 booting macOS with custom Metal drivers for AMD GPUs and for the Pi's own VideoCore VII GPU. The project shows that Hackintosh efforts can extend beyond Intel Macs to Arm hardware, a path many assumed was closed after Apple's M-series transition and the eventual drop of Intel support. Working Metal drivers for AMD RDNA3 GPUs also open the door to running macOS workloads, including local LLMs, on non-Apple GPUs. The demonstration includes an AMD RX 580 on a Raspberry Pi 5 beating a base-model M4 Mac mini in token generation on smaller LLMs like Llama 3.2 3B, and the community pointed to the metal2vulkan conformance suite as a way to validate the driver. Metal lacks public specifications for GPU driver authors, making such drivers a substantial reverse-engineering effort.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**Background**: A Hackintosh is a non-Apple PC configured to run macOS, traditionally on Intel hardware via bootloaders like OpenCore. Apple's shift to Arm-based M-series chips and the phasing out of Intel support led many to believe Hackintoshing was dead, since Apple does not sell its M-series chips separately. Metal is Apple's low-level graphics API, and writing a Metal driver for a GPU Apple never shipped requires reverse engineering undocumented behavior. AMD's RDNA3 architecture, first released in December 2022, powers the Radeon RX 7000 and Radeon Pro W7000 series.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs</a></li>
<li><a href="https://en.wikipedia.org/wiki/RDNA_3">RDNA 3 - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Metal_(API)">Metal (API) - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters praised the engineering feat, with one noting that Metal lacks specs for driver authors and recommending the metal2vulkan conformance suite for validation. Others reflected that the end of Intel support was widely expected to kill Hackintoshing, and one argued Apple's hardware is best-in-class while its OS is what holds it back.

**Tags**: `#hackintosh`, `#arm`, `#gpu-drivers`, `#metal`, `#macos`

---

<a id="item-4"></a>
## [Dutch court orders Meta to halt smart glasses sales](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 8.0/10

A Dutch court has ordered Meta to immediately halt sales of its Ray-Ban smart glasses in the Netherlands, citing privacy concerns that bystanders cannot distinguish them from ordinary glasses. The ruling was issued in summary proceedings (kort geding) brought by a consumer group. This is a significant legal precedent that could influence how wearable cameras are regulated across Europe, forcing manufacturers to design devices that make recording obvious to bystanders. It affects Meta, its eyewear partner Luxottica, and the broader consumer tech industry. The court's reasoning focuses on the burden placed on bystanders, who must determine whether someone is wearing normal glasses or Meta glasses and check for an LED indicator light to know if they are being filmed. The injunction was granted in kort geding, a Dutch summary procedure for urgent provisional relief.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**Background**: Meta's Ray-Ban smart glasses include a camera and an LED indicator light that turns on when recording, intended to alert people nearby. However, reports have shown that the light can be tampered with or covered, allowing covert recording. In the Netherlands, secretly filming strangers in public with concealed cameras or recording audio is a criminal act under Articles 139a–b and 441b of the Dutch Penal Code, and civil liability can also apply for posting such footage without consent.

<details><summary>References</summary>
<ul>
<li><a href="https://www.atlanticcouncil.org/dispatches/smart-glasses-are-the-blind-spot-in-us-privacy-law/">Smart glasses are the blind spot in US privacy law</a></li>
<li><a href="https://www.legal500.com/intelligence/united-states/media-telecoms-it-entertainment/smart-glasses-and-privacy-wearable-surveillance-and-disclosure-issues">Smart Glasses And Privacy: Wearable Surveillance And ...</a></li>
<li><a href="https://kalasuara.com/en/news/instagram-pulls-videos-secretly-filmed-with-ray-ban-meta-glasses.html">Instagram pulls videos secretly filmed with Ray - Ban Meta glasses</a></li>

</ul>
</details>

**Discussion**: Commenters largely supported the ruling, with one citing the judge's reasoning about the burden on bystanders. Others debated whether smart glasses are unfairly singled out compared to smartphones and store CCTV, while one noted that Dutch criminal law already prohibits covert filming in public. A commenter also pointed out that Luxottica, the eyewear giant behind Ray-Ban, was sued alongside Meta but received little attention.

**Tags**: `#privacy`, `#smart-glasses`, `#meta`, `#legal`, `#wearable-tech`

---

<a id="item-5"></a>
## [Essay Praises Header Files for Explicit Interface Separation](https://blog.reverberate.org/2025/01/27/an-ode-to-header-files.html) ⭐️ 7.0/10

A blog post titled "An Ode to Header Files" argues that C/C++ header files provide a valuable explicit separation between interface and implementation, a feature often missing in modern languages. The essay sparked a Hacker News discussion with 109 points and 74 comments debating alternatives such as Java interfaces, Rust traits, IDL, and Ada spec files. The discussion highlights a fundamental software engineering trade-off: explicit interface boundaries can improve modularity and reduce recompilation, but modern languages often achieve similar goals through language-level constructs. It is relevant to language designers and developers evaluating how to structure large codebases. The author acknowledges that C++ still leaks implementation details because private member variables and functions must be declared in the class body, which appears in the header. Commenters noted that Ada's package specification files and IDL-based approaches like COM also enforce interface/implementation separation.

hackernews · faresahmed · Dec 24, 18:33 · [Discussion](https://news.ycombinator.com/item?id=51041097)

**Background**: In C and C++, header files (.h) typically contain function prototypes and class declarations, while implementation files (.cpp) contain the actual code. This separation allows the compiler to check interfaces and can avoid recompiling dependent code when only the implementation changes. Other languages use different mechanisms: Java has interfaces, Rust has traits, and Ada uses package specification files.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ada_(programming_language)">Ada (programming language) - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed with the principle but debated whether header files are the right mechanism. Some argued that Java interfaces, Rust traits, IDL, and Ada spec files already provide the desired separation, while others pointed out that C++ headers still leak private implementation details.

**Tags**: `#C++`, `#software-engineering`, `#programming-languages`, `#interfaces`, `#header-files`

---

<a id="item-6"></a>
## [IBM Mainframes: Architecture, Longevity, and Why They Endure](https://arstechnica.com/information-technology/2023/07/the-ibm-mainframe-how-it-runs-and-why-it-survives/) ⭐️ 6.0/10

Ars Technica published an in-depth 2023 feature examining how IBM mainframes are architected and why they remain critical in banking and enterprise computing despite decades of predictions of their demise. The article is being re-discussed on Hacker News with 123 points and 50 comments, adding perspectives on Power/AIX reliability, cloud parallels, and certification barriers. Mainframes still process a large share of the world's financial transactions, so understanding their reliability, availability, and serviceability (RAS) design helps explain why banks and enterprises are reluctant to migrate off them. The discussion highlights how cloud-native technologies like Kubernetes are effectively reinventing mainframe concepts on commodity rackmount hardware, raising questions about the long-term value of specialized platforms. IBM mainframes run the 64-bit z/Architecture CISC instruction set and the z/OS operating system, which together provide RAS features such as storage protection, controlled maintenance, and fault tolerance. The article notes that mainframe hardware can lose a clock, a service processor, or even a whole CPU core and keep running, a level of resilience that Power servers also partially offer.

hackernews · abixb · Dec 24, 03:58 · [Discussion](https://news.ycombinator.com/item?id=51032936)

**Background**: IBM mainframes are large computer systems produced by IBM since 1952, with the System/360 and System/370 dominating the market in the 1960s and 1970s. The current IBM Z family implements the 64-bit z/Architecture, and z/OS is its flagship operating system, introduced in October 2000 as the successor to OS/390 and MVS. Reliability, availability, and serviceability (RAS) is a hardware engineering term covering reliability engineering, high availability, and serviceability design, and it is central to why mainframes remain trusted for banking and fintech workloads.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/IBM_Z">IBM Z - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Z/OS">z/OS - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Reliability,_availability_and_serviceability">Reliability, availability and serviceability - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters noted that higher-end IBM Power servers running AIX share some mainframe-like resilience, and that Kubernetes is substantially trying to reinvent mainframe computing on rackmount hardware. Others asked whether mainframes are used outside banking for scientific or engineering calculations, while one commenter raised concerns that mainframe certification courses are expensive, company-oriented, and offer no job guarantee.

**Tags**: `#IBM mainframe`, `#enterprise computing`, `#systems architecture`, `#reliability`, `#cloud computing`

---

<a id="item-7"></a>
## [Amazon Sued for Violating Pregnant Workers Fairness Act](https://rewirenewsgroup.com/2026/12/23/amazon-pregnant-workers-lawsuit/) ⭐️ 6.0/10

A lawsuit filed against Amazon alleges the company violates the Pregnant Workers Fairness Act by forcing pregnant employees to perform physically demanding tasks such as heavy lifting and prolonged standing without reasonable accommodations. The case highlights ongoing complaints from warehouse workers about being denied requests for lighter duties, chairs, or additional breaks. The lawsuit tests the enforcement of the Pregnant Workers Fairness Act, a federal law that requires employers to provide reasonable accommodations to pregnant workers, and could set precedents for how tech and logistics companies handle workplace safety for pregnant employees. It also fuels broader scrutiny of Amazon's labor practices and workplace culture. The Pregnant Workers Fairness Act, enforced by the EEOC, requires covered employers to treat workers affected by pregnancy, childbirth, or related medical conditions the same as others similar in their ability or inability to work, and to provide reasonable accommodations absent undue hardship. Reports indicate that pregnant Amazon warehouse workers have been denied requests for chairs, limits on lifting over 15–20 pounds, and regular breaks, sometimes facing disciplinary action instead.

hackernews · DeepLogin · Dec 24, 21:58 · [Discussion](https://news.ycombinator.com/item?id=51043296)

**Background**: The Pregnant Workers Fairness Act (PWFA) is a federal law that requires employers with 15 or more employees to provide reasonable accommodations to workers affected by pregnancy, childbirth, or related medical conditions, unless doing so would impose an undue hardship. It builds on the Americans with Disabilities Act (ADA) framework and is enforced by the Equal Employment Opportunity Commission (EEOC). Amazon has faced repeated allegations and media reports of pregnant warehouse workers being denied accommodations, including requests for chairs and lifting restrictions, leading to lawsuits and public campaigns.

<details><summary>References</summary>
<ul>
<li><a href="https://www.eeoc.gov/wysk/what-you-should-know-about-pregnant-workers-fairness-act">What You Should Know About the Pregnant Workers Fairness Act</a></li>
<li><a href="https://hrpro.com/blog/pregnant-workers-fairness-act/">Pregnant Workers Fairness Act | HRPro</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters largely expressed skepticism about Amazon's workplace culture, with one former employee sharing a firsthand account of a pregnant colleague being pressured and criticized. Others debated whether employers should be involved in pregnancy and disability accommodations at all, suggesting government transfer payments or insurance-based systems might reduce incentives for covert discrimination, while some questioned the legal requirements for accommodating pregnant workers.

**Tags**: `#workplace-safety`, `#labor-law`, `#amazon`, `#pregnancy-discrimination`, `#tech-industry-culture`

---

<a id="item-8"></a>
## [dbshare.town Publishes SQLite Databases via AT Protocol](https://simonwillison.net/2026/Dec/24/dbshare-town/) ⭐️ 6.0/10

Alex Garcia's dbshare.town project, featured in the Datasette Advent Day 24 video, lets users publish SQLite databases through the AT Protocol that backs Bluesky. The service integrates with Datasette Lite, and because databases live in users' own AT Protocol accounts, the operator does not host any shared files. This demonstrates a novel pattern for decentralized data publishing, where identity and file storage are delegated to the AT Protocol's Personal Data Servers instead of a central host. It could lower the hosting burden for sharing datasets and offer a reusable model for tools in the Datasette and SQLite ecosystem. Databases are stored under the user's existing AT Protocol handle on their own Personal Data Server, and Datasette Lite runs the full Datasette Python application in the browser using WebAssembly and Pyodide to query them. The approach relies on the AT Protocol's PDS architecture, which can store files of any type, though it remains a niche tool rather than a mainstream platform.

rss · Simon Willison · Dec 24, 22:58

**Background**: The AT Protocol is the decentralized social networking protocol behind Bluesky; its Personal Data Server (PDS) is the core component that manages a user's repository, cryptographic keys, and stored files. Datasette is Simon Willison's open-source tool for exploring and publishing SQLite databases, and Datasette Lite is a port that runs the full Python application directly in the browser via WebAssembly and Pyodide. dbshare.town combines these pieces so that a SQLite file published to a user's AT Protocol account can be opened and queried in the browser without the service operator hosting the data.

<details><summary>References</summary>
<ul>
<li><a href="https://dbshare.town/">dbshare.town</a></li>
<li><a href="https://atproto.wiki/en/wiki/reference/core-architecture/pds">Personal Data Server ( PDS ) | AT Protocol Community Wiki</a></li>

</ul>
</details>

**Tags**: `#sqlite`, `#datasette`, `#at-protocol`, `#decentralized-hosting`, `#datasette-lite`

---

<a id="item-9"></a>
## [National Security Archive Releases CIA Mexico City Station JFK Records](https://nsarchive.gwu.edu/briefing-book/intelligence-mexico/2026-10-01/cia-station-mexico-last-jfk-assassination-records) ⭐️ 4.0/10

On October 1, 2026, the National Security Archive published a briefing book on newly released CIA records concerning its Mexico City station and the JFK assassination, described as the last major tranche of such documents. The release centers on the station's official history, which the Archive calls an essential document in the JFK Assassination Records Collection. The documents offer a rare window into U.S.-Mexico relations and what the CIA regarded as its most important Cold War operations in a capital of espionage, and they confirm the unusually close collaboration between the agency and the Mexican government. For historians and the public, the release marks a late milestone in the decades-long effort to complete the declassified record of the 1963 assassination. The briefing book is part of the Archive's Electronic Briefing Books series, which typically pairs an introductory essay and document descriptions with the underlying records. The records were released under the John F. Kennedy Assassination Records Collection Act of 1992, which requires all government records relating to the assassination to be identified and transferred to the National Archives.

hackernews · Jimmc414 · Dec 24, 17:05 · [Discussion](https://news.ycombinator.com/item?id=51040075)

**Background**: The National Security Archive is a non-governmental research institute at George Washington University that publishes declassified documents on U.S. foreign policy and intelligence through its Electronic Briefing Books. The 1992 JFK Assassination Records Collection Act mandated that all U.S. government records relating to the 1963 assassination be gathered into a single collection housed at the National Archives. Mexico City was a major Cold War espionage hub, and the CIA station there tracked figures including Lee Harvey Oswald before the assassination.

<details><summary>References</summary>
<ul>
<li><a href="https://nsarchive.gwu.edu/briefing-book/intelligence-mexico/2026-10-01/cia-station-mexico-last-jfk-assassination-records">The CIA Station in Mexico: The Last JFK Assassination Records ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/President_John_F._Kennedy_Assassination_Records_Collection_Act_of_1992">President John F. Kennedy Assassination Records Collection ...</a></li>
<li><a href="https://nsarchive2.gwu.edu/NSAEBB/index.html">Electronic Briefing Books: compilations of declassified documents</a></li>

</ul>
</details>

**Discussion**: Commenters largely treated the item as a reading list rather than a technical debate, recommending books such as Jefferson Morley's Our Man in Mexico on station chief Winston Scott and John Ross's El Monstruo on Mexico-U.S. relations. One commenter noted the claim that four consecutive Mexican presidents were CIA assets, while another pointed to recent New York Times reporting on CIA officers killed in Mexico as a contemporary parallel.

**Tags**: `#history`, `#intelligence`, `#declassified-documents`, `#politics`, `#jfk-assassination`

---