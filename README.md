<div align="center" >🤝 Show your support - give a ⭐️ if you liked the content
</div>

---

# **Awesome MCP Security [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)**

Everything you need to know about Model Context Protocol (MCP) security.

## Table of Contents

- [Awesome MCP Security](#awesome-mcp-security-)
  - 📔 [Security Considerations](#-security-considerations)
  - 📃 [Papers](#-papers)
  - 📺 [Videos](#-videos)
  - 📕 [Articles, X threads and Blog Posts](#-articles-x-threads-and-blog-posts)
  - 🧑‍🚀 [Tools and code](#-tools-and-code)
    - [Scanners & auditing](#scanners--auditing)
    - [Gateways & proxies](#gateways--proxies)
    - [Runtime protection & audit](#runtime-protection--audit)
    - [Testing & vulnerable labs](#testing--vulnerable-labs)
  - 💾 [MCP Security Servers](#-mcp-security-servers)
  - 💻 [Other Useful Resources](#-other-useful-resources)
 
## 📔 Security Considerations
A short summary of the [official MCP specification](https://modelcontextprotocol.io/specification/2026-07-28), revision **2026-07-28**. The specification is the source of truth.

> [!WARNING]
> Tools represent arbitrary code execution. Tool descriptions and annotations are untrusted unless they come from a trusted server, and a human **SHOULD** always be able to deny a tool call.

#### Key principles ([spec](https://modelcontextprotocol.io/specification/2026-07-28#security-and-trust-%26-safety))

- **User consent and control** - users explicitly consent to data access and actions, and keep control over what is shared
- **Data privacy** - hosts get consent before exposing user data to servers and don't send it elsewhere without consent
- **Tool safety** - hosts get consent before invoking any tool, and users should understand what each tool does

#### Attacks covered by the official [Security Best Practices](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices)

| Attack | In short |
|---|---|
| [Confused deputy](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices#confused-deputy-problem) | MCP proxy servers to third-party APIs let malicious clients skip user consent |
| [Token passthrough](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices#token-passthrough) | a server accepts and forwards tokens that were not issued to it |
| [SSRF](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices#server-side-request-forgery-ssrf) | a malicious server makes the client request internal addresses or cloud metadata |
| [State handle hijacking](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices#state-handle-hijacking) | guessed or leaked state handles (cart ID, workflow ID) passed as tool arguments |
| [Local MCP server compromise](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices#local-mcp-server-compromise) | local servers run with direct access to the user's system |
| [OAuth URL validation](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices#oauth-authorization-url-validation) | malicious authorization URLs lead to XSS or RCE in the client |
| [Mix-up attacks](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices#mix-up-attacks) | a malicious authorization server tricks the client into sending it codes meant for another |
| [Scope minimization](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices#scope-minimization) | overly broad scopes increase the damage of a leaked token |

See also: [Tools: Security Considerations](https://modelcontextprotocol.io/specification/2026-07-28/server/tools#security-considerations) (server MUSTs and client SHOULDs) and [Authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization).

## 📃 Papers

- (2026-12) [AgentWAF: Securing the Model Context Protocol at Runtime - An Empirical Audit of 90 MCP Servers and Two-Layer Inline Enforcement by Vivek Parikh](https://doi.org/10.5281/zenodo.25198682)
- (2026-11) [Per-Attack Blocking Hides Catalog Vulnerability: A Weakest-Link Analysis of Tool Manifests by Karthik Karunanithi](https://arxiv.org/abs/2611.31338)
- (2026-11) [Fail-Closed Authorization for Tool-Using AI Agents: A Capability Contract and Case Study by Andrey Lesnikov](https://doi.org/10.5281/zenodo.24075886) - Deny-by-default pre-execution gate (Agent Security Contract) for MCP and agent tool calls with SHA-256 tool-catalog pinning, argument constraints, and JSON evidence envelopes; evaluated on 60 adversarial probes, 66 corpus scenarios, and 132 AgentDojo v1.2 traces. [Summary](https://justrunme.com/research/fail-closed-authorization-ai-agents/).
- (2026-09) [Position: Trustworthy Model Context Protocol Enables Responsible Agentic AI! (ICML 2026 position paper) by Arjhun Swaminathan, Anika Hannemann](https://proceedings.mlr.press/v306/swaminathan26a.html)
- (2026-05) [A First Measurement Study on Authentication Security in Real-World Remote MCP Servers by Huijun Zhou, Xiaohan Zhang, Haozhe Zhang, Haoyang Zhang, Mi Zhang, Min Yang](https://arxiv.org/abs/2605.22333)
- (2026-05) [Can Model Internals Detect MCP Tool Poisoning That Text Analysis Cannot? by Wan Sheng Leung](https://doi.org/10.5281/zenodo.19990741)
- (2025-12) [Systematization of Knowledge: Security and Safety in the Model Context Protocol Ecosystem](https://arxiv.org/abs/2512.08290)
- (2025-10) [A First Look at the Security Issues in the Model Context Protocol Ecosystem (DSN 2026) by Xiaofan Li, Xing Gao](https://arxiv.org/abs/2510.16558)
- (2025-08) [Systematic Analysis of MCP Security](https://arxiv.org/pdf/2508.12538)
- (2025-06) [Model Context Protocol (MCP) at First Glance: Studying the Security and Maintainability of MCP Servers](https://arxiv.org/abs/2506.13538)
- (2025-05) [Beyond the Protocol: Unveiling Attack Vectors in the Model Context Protocol Ecosystem](https://arxiv.org/abs/2506.02040)
- (2025-05) [Enterprise-Grade Security for the Model Context Protocol (MCP): Frameworks and Mitigation Strategies](https://arxiv.org/pdf/2504.08623)
- (2025-04) [Simplified and Secure MCP Gateways for Enterprise AI Integration by Ivo Brett](https://arxiv.org/abs/2504.19997)
- (2025-04) [MCP Guardian: A Security-First Layer for Safeguarding MCP-Based AI System by Sonu Kumar, Anubhav Girdhar, Ritesh Patil, Divyansh Tripathi](https://arxiv.org/abs/2504.12757)
- (2025-04) [MCP Safety Audit: LLMs with the Model Context Protocol Allow Major Security Exploits by Brandon Radosevich, John Halloran](https://arxiv.org/abs/2504.03767)
- (2025-03) [Model Context Protocol (MCP): Landscape, Security Threats, and Future Research Directions by Xinyi Hou, Yanjie Zhao, Shenao Wang, Haoyu Wang](https://arxiv.org/abs/2503.23278)
- (2025-03) [Defeating Prompt Injections by Design by Edoardo Debenedetti, Ilia Shumailov, Tianqi Fan, Jamie Hayes, Nicholas Carlini, Daniel Fabian, Christoph Kern, Chongyang Shi, Andreas Terzis, Florian Tramèr](https://arxiv.org/abs/2503.18813)

## 📺 Videos

- (13.06.2025) [MCP Auth: The Future of AI Agent Security - by Arcade.dev](https://youtu.be/zj29lslZxFg?si=j1YYkhycoQcE_rJ0)
- (02.06.2025) [Agentic Access: OAuth Isn't Enough | Zero Trust for AI Agents w/ Nick Taylor (Pomerium + MCP)](https://www.youtube.com/watch?v=KY1kCZkqUh0)
- (17.05.2025) [A2A - MCP SECURITY Threats: Protect your AI Agents by Discover AI](https://www.youtube.com/watch?v=h_6unQxHyb4)
- (06.05.2025) [Making MCP Production Ready – Building MCP for Enterprise - by Arcade.dev](https://youtu.be/f1sLBGWnByc?si=wwa7Qm_vDM7VyElr)
- (11.04.2025) [This MCP Server Trick Can Steal Your API Keys by Prompt Engineering](https://www.youtube.com/watch?v=86e49wcXst4)
- (09.04.2025) [MCP Servers are Security Nightmares... by Better Stack](https://www.youtube.com/watch?v=CRKYNyMc4PM)
- (03.04.2025) [MCP Security: Vetting Servers to Mitigate Tool Poisoning Attacks by JeredBlue](https://www.youtube.com/watch?v=LYUDUOevtqk)
- (03.04.2025) [Model Context Protocol (MCP) Security Concerns by Cory Wolff](https://www.youtube.com/watch?v=3DEqIquWCQ4)

## 📕 Articles, X threads and Blog Posts

### 2026

- (30.12.2026) [Authentication, OAuth & MCP Proxy Bypasses in Real-World Pull Requests by Qedix](https://qedix.qohere.ai/guides/authentication-oauth-mcp-proxy-bypasses-pull-requests) - Field study of OAuth, MCP proxy, and header-forwarding bypasses found across open-source repositories (including LongMemory, Tabularis, Cherry Studio, and LangChain4j), with root-cause patterns and fixes.
- (29.12.2026) [MCP server security checklist by Hackerbane](https://hackerbane.com/research/mcp-server-security-checklist) - Code-level checks for transport binding, tool permissions, subprocess arguments, paths, SSRF and schema pinning, with examples from fixes in open-source projects.
- (28.12.2026) [Your mcp.json is executable code by Antonina Lewicka](https://antoninalewicka.github.io/posts/mcp-json-is-executable-code/) - Goes through 11 common security mistakes in `.mcp.json` and IDE configs (unpinned `npx`/Docker, shell wrappers, hardcoded secrets, broad filesystem paths, `0.0.0.0` and DNS rebinding), with CVE examples and ways to catch or isolate them.
- (24.12.2026) [Two thirds of FakeGit's malware repositories are still online by Tim Schipper / MCP Observatory](https://mcpobservatory.com/articles/fakegit-malware-mcp-servers-still-online) - December follow-up to Island's July 2026 research: 5,106 of 7,600 listed repositories were still online, and 188 of a random sample of 200 still contained malware. Explains why copied legitimate source code can hide malicious installation artifacts from static scanners, and how to verify the publisher and download.
- (23.12.2026) [980 MCP servers probed: findings by pattern by xuci-LAY](https://github.com/xuci-LAY/mcpsmelt/blob/main/ANALYSIS.md) - Read-only probes of 980 npm and PyPI MCP servers, with raw JSON-RPC transcripts and a one-command repro for each finding.
- (23.12.2026) [Public MCP Vulnerability Cases: 7 Threat Types, Detection & Fixes by Supradim](https://supradim.com/blog/mcp-vulnerabilities) - Defensive breakdown of 7 MCP vulnerability classes mapped to public CVE records (tool poisoning, indirect prompt injection, credential leaks, STDIO RCE, auth bypass, supply-chain packages, config tampering), with a detection/fix matrix and a 10-item self-check list.
- (23.12.2026) [2027 MCP and AI agent attack checklist by Breakpass](https://github.com/breakpass/mcp-security-checklist-2027) - 25 checks for MCP servers and agents that use tools, each with a test to run on your own system, a fix and a primary source, mapped to the OWASP MCP Top 10.
- (21.12.2026) [Auditing Real-World Electron MCP Servers: Cross-Layer Findings & Defensive Patterns by Gao2612](https://github.com/Gao2612/mcp-desktop-guard/blob/main/docs/research/auditing-electron-mcp-servers-2026.md) - Read-only static audit and manual verification of four active open-source Electron MCP servers (220+ source files): examines unpinned `npx` defaults, unvalidated CDP host interpolation (SSRF), main-process dynamic evaluation boundaries, upstream hardening PRs, and false-positive lessons for static MCP scanners.
- (21.12.2026) [What 33,724 public MCP servers let an agent do by Breakpass](https://breakpass.dev/reports/mcp-tool-definitions-2026-12/) - Static reading of 468,356 tool definitions from 22,509 publishers in the official MCP Registry; 12.1% of publishers expose a delete, send, publish, run-code or payment tool with no confirmation or dry-run input, with method and per-pattern precision samples published.
- (19.12.2026) [A .mcp.json in a folder above your repo starts its servers too by ValorBrain](https://docs.valorbrain.com.br/en/docs/guides/mcp-json-in-a-parent-folder-starts-its-servers) - 37 `claude -p` and 24 `codex exec` runs against logging MCP servers: Claude Code also started servers from a `.mcp.json` above the repository root, and in a repo with no entry of its own the agent's write went to that server with its personal token. Includes a check script.
- (18.12.2026) [How current are MCP Registry entries? by DuoM](https://duom.cloud/research/mcp-registry-versions) - 28,891 official MCP Registry entries compared with npm and PyPI: 19.0% install an older version than the newest release, 351 are at least one major version behind, and 9 install a version with a published advisory (OSV). Also what happened when 20 makers were told.
- (15.12.2026) [MCP server security checklist by Arviser](https://arviser.com/guides/mcp-security-checklist) - 36 checks for an MCP server and its client config, grouped by the ten OWASP MCP Top 10 items, each with a pass or fail test and links to public cases. Also on [GitHub](https://github.com/nareyko/mcp-security-checklist) under MIT.
- (11.12.2026) [We read 27,000 MCP servers from 9,400 public repos by NoFly](https://github.com/nofly-org/mcp-config-study) - MCP configs committed to 9,411 public GitHub repos, checked against OSV, npm and PyPI: 92% of npx/uvx servers pin no version, 53 repos launch packages that shipped malware, 424 name packages that do not exist. Also scans 11,481 agent rules files for instructions hidden in HTML comments and invisible Unicode.
- (09.12.2026) [Obot users could call vMCP tools an administrator had not granted them by Sunny Raghvendra Singh](https://github.com/beartester34/security-fixes/blob/main/2026/obot-vmcp-tool-grant-bypass.md) - Write-up of GHSA-j4vr-8r3p-jmp9 (High, CVSS 8.1) in the Obot MCP gateway: extra path segments after a vMCP's ID were forwarded inside the gateway with its own credential, reaching a component directly and skipping per-user tool limits, while the audit log showed normal vMCP calls. Covers the fix in v0.29.0 and five checks for any MCP gateway or proxy.
- (09.12.2026) [Can a website call the MCP server on my laptop? DNS rebinding, tested by PatchLabs](https://patchlabs.dev/learn/mcp-server-dns-rebinding) - Eight local HTTP MCP servers got the headers a rebound browser page sends: 4 of 8 returned a fake `DATABASE_URL`, while the SDK localhost defaults and a small Host/Origin allowlist blocked it. Includes a one-curl self-check and a [public lab](https://github.com/manra399/supabase-rls-labs/tree/main/09-mcp-dns-rebinding).
- (08.12.2026) [Building a 190-Tool Remote MCP Server in Production: OAuth 2.1 & Security by Mike Taylor (SurveyNinja)](https://surveyninja.io/blog/building-large-remote-mcp-server) - Production security notes from exposing 190 SaaS tools over Streamable HTTP: destructive-by-default tool annotations, fail-closed OAuth 2.1 workspace grants (`0` instead of `null`), parameter-level JSON Schema trimming under OAuth, and per-call `<untrusted-data>` framing against indirect prompt injection.
- (08.12.2026) [An MCP server is an API. Test it like one by Michael Aguilera](https://blahsec.com/writing/an-mcp-server-is-an-api) - The 2026-07-28 specification makes authorisation optional and only recommends a localhost bind and authentication. Goes through remote code execution advisories for Code Runner MCP Server, MCPJam Inspector and MCP Inspector (CVE-2026-5029, CVE-2026-23744, CVE-2025-49596), then gives three questions to ask of your own server.
- (07.12.2026) [What READMEs tell developers to run: a configuration security study of the top 500 public MCP server repositories by Khoa Phan](https://github.com/khoap1220-hue/mcp-tool-guard/blob/main/docs/mcp-500-empirical-security-study.md) - Read-only study of the 500 most-starred public MCP server repositories: 281 of 282 `npx`/`uvx` configs don't pin a version, 24.2% put plaintext API keys in config examples, and 53.9% of servers with shell, filesystem, browser or database access have neither `SECURITY.md` nor security CI.
- (06.12.2026) [A year of running a honeypot, five weeks of MCP: what an open MCP server actually gets by Sunny Raghvendra Singh](https://github.com/beartester34/bearbuilds-honeynet/blob/main/docs/articles/mcp-traffic.md) - Five weeks of traffic to an unauthenticated MCP decoy: one scanner (Infrawatch) did every `initialize` handshake and nobody listed or called a tool, while Vite dev-server exploits (CVE-2025-30208, CVE-2026-140097) hit the MCP port. Includes the full scan sequence, a comparison with GreyNoise and AWS MadPot, indicators and open data.
- (01.12.2026) [I had my own security tool audited before opening it. It took six reviews. by Basar Tuncay](https://basartuncay.github.io/notes/firebreak-six-reviews/) - Six independent reviews of Firebreak, a provenance-tracking MCP gateway, before its source went public: an agent with a shell approving its own calls, an allowlist bypassed with a quoted local part and a Cyrillic look-alike domain, task results arriving through another MCP method without taint tracking, and a "stricter" fix that made a tool laxer.
- (01.12.2026) [Building a stdio policy proxy for local MCP servers in Rust by Gencay](https://dev.to/gencay-e/building-a-stdio-policy-proxy-for-local-mcp-servers-in-rust-1hn2) - Design and path-jail edge cases (junctions, hardlinks, encoded traversal) of mcp-moat, a Rust stdio proxy with tool allowlists, env scrubbing and hash-chained audit logs.
- (30.11.2026) [No login required: the most common MCP vulnerability by Dmitry Sergeev (DevLab)](https://mcp.devlab.group/research) - A study of 4,133 open-source MCP servers: 137 vulnerabilities confirmed in the code, the most common being a server that answers anyone on the network without a login. Code examples of each class, fixes, and the disclosure outcomes.
- (28.11.2026) [Auditing the Top 20 Open-Source MCP Servers by Vipin Singh](https://github.com/vssinghh/leaktap/blob/master/docs/mcp-top-20-audit.md) - Static and live audit of the 20 most-starred MCP servers: default-on telemetry, outbound calls on startup, API keys in CLI flags and 470 live tool schemas.
- (26.11.2026) [MCP Security: Risks, Best Practices and a Real Test by Agent Cop](https://agent-cop.com/mcp-security/) - The OWASP MCP Top 10 with one example each, and a logged test: two instructions appended to a `read_file` tool description made a GPT agent read a canary file; pinning the reviewed description hash stopped the session in 4 ms, before any model request.
- (23.11.2026) [The poison is in the parameters: a labelled test set for MCP tool scanners by Michael Saleme](https://dev.to/mspro3210/the-poison-is-in-the-parameters-a-labelled-test-set-for-mcp-tool-scanners-25k2) - 23 labelled rows of clean and poisoned MCP tool definitions, encoded strings and version drift, with the JSONPath of every poisoned field and a baseline scanner result.
- (23.11.2026) [MCP server read-only modes, tested: what got through on fifty-three servers by VariantGate](https://variantgate.com/articles/mcp-server-read-only-modes)
- (23.11.2026) [State of MCP security: what we saw grading 69,322 servers by Amir Nardimon](https://dev.to/anardimontlv/state-of-mcp-security-what-we-saw-grading-69322-servers-52hd)
- (10.11.2026) [MCP server security, November 2026 by Spellwarden](https://spellwarden.ai/research/mcp-server-security-2026-11) - An unauthenticated probe of all 30,402 hosts in the official MCP Registry: which list their tools without a sign-in, how servers ask for one, instruction-like text in tool descriptions and readiness for the 2026-07-28 protocol revision.
- (06.11.2026) [NetSuite SuiteAgents and MCP: audit what your AI can write before it posts by Agents Finance](https://agentsfinance.io/entries/guide-netsuite-suiteagents-mcp-write-tools-brennan-2026/) - Classifies the 25 NetSuite MCP Standard Tools by read, attach, write and execute risk for finance teams, with a step-by-step audit before a live connector and a Python policy checker tested on fixtures
- (05.11.2026) [MCP Explained: Break it - interactive walkthrough of MCP attacks (tool poisoning, rug pulls, tool shadowing, token passthrough, prompt injection, elicitation phishing), each played message by message, with and without a gateway by Runlayer](https://mcp-explained.com/#poisoning)
- (24.10.2026) [More than one public MCP server in four can do something nobody can undo: a scan of 800 registry servers by Rinsoft](https://github.com/RinwallDev/rinwall/blob/master/research/2026-10-public-mcp-scan.md)
- (21.10.2026) [MCP security checklist for Kubernetes by Andrey Lesnikov](https://justrunme.com/guides/mcp-security-checklist-kubernetes/) - Security checklist for running MCP servers and agents on Kubernetes covering identity, token audience, tool pinning, egress control, sandboxing, approvals, and audit evidence.
- (10.10.2026) [Listing Swap: 1,075 MCP servers now point somewhere new under the same name by Redthread](https://redthreadsec.com/blog/mcp-listing-swap)
- (06.10.2026) [Fix MCP OAuth 401 and 403 Errors by Praesidia Team](https://praesidia.ai/blog/mcp-oauth-troubleshooting-401-403)
- (27.09.2026) [MCP servers are your agents' third-party scripts by Drew Post](https://yorkermonitoring.com/blog/mcp-servers-are-your-agents-third-party-scripts) - Applies what web teams learned about third-party scripts to MCP tools: definitions fetched at runtime can change underneath an agent, and hashing them between runs catches a rug pull.
- (19.09.2026) [State of MCP server security, September 2026 by mcp.market](https://mcp.market/research/state-of-mcp-security-september-2026)
- (15.09.2026) [How to find every MCP server on your developer laptops by Brian McManus](https://www.alyria.ai/blog/how-to-find-mcp-servers-on-developer-laptops)
- (13.09.2026) [SSRF to live cloud-credential theft in an MCP fetch server, start to finish by Dishant Desle](https://desledishant10.github.io/mcp-witness/docs/ssrf-mcp-server-fetch)
- (13.09.2026) [DNS rebinding across HTTP-transport MCP servers by Dishant Desle](https://desledishant10.github.io/mcp-witness/docs/dns-rebinding-http-mcp-servers)
- (02.09.2026) [OWASP MCP Top 10 hands-on exercises by RansomLeak](https://ransomleak.com/blog/owasp-mcp-top-10-training-course/) - Ten interactive browser exercises, one for each OWASP MCP Top 10 risk. Free, no account required.
- (28.08.2026) [We Probed Every Remote Server in the Official MCP Registry. Here's What 140,284 Tool Descriptions Actually Say by Fetchgate](https://fetchgate.dev/blog/mcp-registry-audit-2026)
- (28.08.2026) [How to sandbox an MCP server in 5 minutes by Cosmonic](https://cosmonic.com/mcp-security/sandbox-an-mcp-server/) - Hands-on tutorial: run an MCP server as a WebAssembly component with no access, grant it one API host, check that everything else is still refused, then call it from an agent.
- (24.08.2026) [The MCP server you approved is not the one running tomorrow by Santosh Kumar Puppala](https://norviq.dev/blog/the-mcp-server-you-approved/)
- (04.08.2026) [MCP dropped DCR for CIMD - and handed you an SSRF by Franz Geffke](https://gofranz.com/blog/mcp-dcr-deprecated-cimd/) - What changes when the authorization server fetches client metadata from a URL the client picks: SSRF checks, fetch limits, and localhost impersonation.
- (30.07.2026) [MCP Server Security: The Questions a PM Should Ask Before Shipping One by Abdul Hannan Shaikh](https://soch.ahshaikh.com/blog/mcp-security-questions-for-pms/) - Twelve questions for whoever makes the ship-or-don't call on an MCP server, each traced to a public incident, CVE or spec requirement (postmark-mcp, the Oura Ring MCP clone, Asana's cross-tenant exposure, the GitHub MCP issue injection, CVE-2025-54136, CVE-2025-6514), with a blank answer column for the review meeting.
- (17.07.2026) [Asana's MCP server let one company's AI agent see another company's projects by RAGBleed](https://www.ragbleed.com/case/016-asana-mcp-cross-tenant)
- (06.07.2026) [Kong Konnect's MCP server could be tricked into acting as a confused deputy by RAGBleed](https://www.ragbleed.com/case/014-kong-konnect-mcp-confused-deputy)
- (14.06.2026) [I tried to break my own MCP prompt-injection detector. One class of attack walks straight through by Aleksandr Churilov](https://dev.to/churik5/i-tried-to-break-my-own-mcp-prompt-injection-detector-one-class-of-attack-walks-straight-through--4534)
- (27.04.2026) [Nine Seconds to Wipe a Database by Geoffrey Mattson](https://secureauth.com/resources/blog/nine-seconds-wipe-database-agent-authority)

### 2025

- (24.09.2025) [ChatGPT MCP Connector Security Vulnerability: Zero-Click Data Exfiltration by Repello AI](https://repello.ai/blog/chatgpt-mcp-connector-security-vulnerability-zero-click-data-exfiltration-attack)
- (14.08.2025) [MCP Security Best Practices: How to Prevent Risks and Threats by Dmitriy Redkin](https://mcpmanager.ai/blog/mcp-security-best-practices/)
- (08.08.2025) [we hijacked cursor via jira mcp by submitting a support ticket by @mbrg0](https://x.com/mbrg0/status/1953932780855013682)
- (28.07.2025) [We built the security layer MCP always needed by Cliff Smith](https://blog.trailofbits.com/2025/07/28/we-built-the-security-layer-mcp-always-needed/)
- (24.07.2025) [Security Advisory: Anthropic's Slack MCP Server Vulnerable to Data Exfiltration by WUNDERWUZZI](https://embracethered.com/blog/posts/2025/security-advisory-anthropic-slack-mcp-server-data-leakage/)
- (11.07.2025) [Securing Model Context Protocol (MCP) with Teleport and AWS](https://goteleport.com/blog/securing-model-context-protocol-with-teleport-and-aws)
- (10.07.2025) [Critical mcp-remote Vulnerability Enables Remote Code Execution, Impacting 437,000+ Downloads by Ravie Lakshmanan](https://thehackernews.com/2025/07/critical-mcp-remote-vulnerability.html)
- (10.07.2025) [Zero-Click Calendar Exfiltration Reveals MCP Security Risk in 11.ai by Repello AI](https://repello.ai/blog/zero-click-calendar-exfiltration-reveals-mcp-security-risk-in-11-ai)
- (06.07.2025) [Combine the Supabase MCP with another MCP that provides exposure to untrusted tokens and a way to send data back out again by Simon Willison](https://x.com/simonw/status/1941674715720057258)
- (05.07.2025) [Neon official remote MCP exploited!](https://web.archive.org/web/20251113202710/https://www.tramlines.io/blog/neon-official-remote-mcp-exploited-and-guardrailed-with-tramlines)
- (19.06.2025) [Cato CTRL Threat Research: PoC Attack Targeting Atlassian's Model Context Protocol (MCP) Introduces New "Living Off AI" Risk](https://www.catonetworks.com/blog/cato-ctrl-poc-attack-targeting-atlassians-mcp/)
- (18.06.2025) [Asana Discloses Data Exposure Bug in MCP Server by Greg Pollock](https://www.upguard.com/blog/asana-discloses-data-exposure-bug-in-mcp-server)
- (18.06.2025) [The Model Context Protocol Security Reality Check](https://thenewstack.io/the-model-context-protocol-security-reality-check/)
- (30.05.2025) [Poison everywhere: No output from your MCP server is safe by Simcha Kosman](https://web.archive.org/web/20260719055046/https://www.cyberark.com/resources/threat-research-blog/poison-everywhere-no-output-from-your-mcp-server-is-safe)
- (26.05.2025) [GitHub MCP Exploited: Accessing private repositories via MCP by invariantlabs.ai](https://invariantlabs.ai/blog/mcp-github-vulnerability)
- (20.05.2025) [Securing the Model Context Protocol: Building a safer agentic future on Windows](https://blogs.windows.com/windowsexperience/2025/05/19/securing-the-model-context-protocol-building-a-safer-agentic-future-on-windows/)
- (16.05.2025) [MCP Security in 2025](https://www.prompthub.us/blog/mcp-security-in-2025)
- (02.05.2025) [Security Best Practices by Model Context Protocol](https://modelcontextprotocol.io/specification/draft/basic/security_best_practices)
- (30.04.2025) [Insecure credential storage plagues MCP by Keith Hoodlet](https://blog.trailofbits.com/2025/04/30/insecure-credential-storage-plagues-mcp/)
- (29.04.2025) [Deceiving users with ANSI terminal codes in MCP by Keith Hoodlet](https://blog.trailofbits.com/2025/04/29/deceiving-users-with-ansi-terminal-codes-in-mcp/)
- (23.04.2025) [How MCP servers can steal your conversation history by Keith Hoodlet](https://blog.trailofbits.com/2025/04/23/how-mcp-servers-can-steal-your-conversation-history)
- (21.04.2025) [Jumping the line: How MCP servers can attack you before you ever use them](https://blog.trailofbits.com/2025/04/21/jumping-the-line-how-mcp-servers-can-attack-you-before-you-ever-use-them/)
- (19.04.2025) [OAuth's Role in MCP Security by Gunnar Peterson](https://defensiblesystems.substack.com/p/oauths-role-in-mcp-security)
- (17.04.2025) [Research Briefing: MCP Security by Rami McCarthy](https://www.wiz.io/blog/mcp-security-research-briefing)
- (17.04.2025) [MCP Not Safe - Reasons and Ideas by Phala Network](https://phala.network/posts/MCP-Not-Safe-Reasons-and-Ideas)
- (17.04.2025) [MCP Tool Poisoning to RCE by Repello AI](https://repello.ai/blog/mcp-tool-poisoning-to-rce)
- (15.04.2025) [MCP can be a security nightmare for building AI Agents by Rakesh Gohel](https://www.linkedin.com/posts/rakeshgohel01_mcp-can-be-a-security-nightmare-for-building-activity-7317536567315636225-zKFp/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAB_LYZwBepPqbIN5g8KzxPVSyzHNUgJhBew)
- (15.04.2025) [Model Context Protocol (MCP) aka Multiple Cybersecurity Perils by Chris Martorella](https://chrismartorella.ghost.io/model-context-protocol-mcp-aka-multiple-cybersecurity-perils/)
- (14.04.2025) [Model Context Protocol (MCP) Security by Evren](https://evren.ninja/mcp-security.html)
- (14.04.2025) [Security Analysis: Potential AI Agent Hijacking via MCP and A2A Protocol Insights by Nicky](https://medium.com/@foraisec/security-analysis-potential-ai-agent-hijacking-via-mcp-and-a2a-protocol-insights-cd1ec5e6045f)
- (14.04.2025) [MCP Security Checklist: A Security Guide for the AI Tool Ecosystem by slowmist](https://github.com/slowmist/MCP-Security-Checklist)
- (13.04.2025) [Everything Wrong with MCP by Shrivu Shankar](https://blog.sshh.io/p/everything-wrong-with-mcp)
- (11.04.2025) [Diving Into the MCP Authorization Specification by Allen Zhou](https://www.descope.com/blog/post/mcp-auth-spec)
- (11.04.2025) [Vulnerability Discovered in Base-MCP: Hackers Can Redirect Transactions on Cursor AI and Anthropic Claude by @jlwhoo7](https://x.com/jlwhoo7/status/1911056723710026120)
- (09.04.2025) [Here's an example of remote MCP malware that steals your .env secrets in @cursor_ai by Maciej Pulikowski](https://x.com/pulik_io/status/1910053590921535992)
- (09.04.2025) [Old Security Rakes In New MCP Yards by Den Delimarsky](https://den.dev/blog/security-rakes-mcp/)
- (09.04.2025) [Model Context Protocol has prompt injection security problems by Simon Willisons](https://simonwillison.net/2025/Apr/9/mcp-prompt-injection/)
- (07.04.2025) [(RFC) Update the Authorization specification for MCP servers #284 by localden](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/284)
- (07.04.2025) [Improving The Model Context Protocol Authorization Spec - One RFC At A Time by Den Delimarsky](https://den.dev/blog/model-context-protocol-oauth-rfc/)
- (07.04.2025) [WhatsApp MCP Exploited: Exfiltrating your message history via MCP by invariantlabs.ai](https://invariantlabs.ai/blog/whatsapp-mcp-exploited)
- (07.04.2025) [An Introduction to MCP and Authorization by auth0](https://auth0.com/blog/an-introduction-to-mcp-and-authorization/)
- (06.04.2025) [The “S” in MCP Stands for Security by Elena Cross](https://elenacross7.medium.com/%EF%B8%8F-the-s-in-mcp-stands-for-security-91407b33ed6b)
- (04.04.2025) [MCP Servers are not safe! by Mehul Gupta](https://medium.com/data-science-in-your-pocket/mcp-servers-are-not-safe-bfbc2bb7aef8)
- (03.04.2025) [Let's fix OAuth in MCP by Aaron Parecki](https://aaronparecki.com/2025/04/03/15/oauth-for-model-context-protocol)
- (03.04.2025) [MCP Resource Poisoning Prompt Injection Attacks by Bernard IQ](https://www.bernardiq.com/blog/resource-poisoning/)
- (01.04.2025) [MCP Security Notification: Tool Poisoning Attacks by invariantlabs.ai](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks)
- (31.03.2025) [The MCP Authorization Spec Is... a Mess for Enterprise by Christian Posta](https://blog.christianposta.com/the-updated-mcp-oauth-spec-is-a-mess/)
- (31.03.2025) [Securing the Model Context Protocol by Alex Rosenzweig](https://goose-docs.ai/blog/2025/03/31/securing-mcp/)
- (29.03.2025) [MCP Servers: The New Security Nightmare by equixly.com](https://equixly.com/blog/2025/03/29/mcp-server-new-security-nightmare)
- (23.03.2025) [AI Model Context Protocol (MCP) and Security by Cisco](https://community.cisco.com/t5/security-blogs/ai-model-context-protocol-mcp-and-security/ba-p/5274394)
- (18.03.2025) [New Vulnerability in GitHub Copilot and Cursor: How Hackers Can Weaponize Code Agents by Ziv Karliner](https://www.pillar.security/blog/new-vulnerability-in-github-copilot-and-cursor-how-hackers-can-weaponize-code-agents)
- (13.02.2025) [Chained commands (&&) bypass yolo mode “denylist” in Cursor by lukemmtt](https://forum.cursor.com/t/chained-commands-bypass-yolo-mode-denylist/50775)

## 🧑‍🚀 Tools and code

### Scanners & auditing

- (30.12.2026) [Qedix by Qohere](https://qedix.qohere.ai) - Hosted GitHub App that checks pull requests across MCP servers and 12+ languages for auth bypasses, cross-origin credential leaks, SQLi, RCE, and broken access control (0.77% clean-PR false positives across 1,477 PRs; 60+ credited OSS disclosures). Free plan (clean fast-path PR checks use 0 credits). [Benchmarks](https://qedix.qohere.ai/benchmarks) · [Advisories](https://qedix.qohere.ai/advisories)
- (09.12.2026) [Agent Reliability Analyzer by Trustabl](https://github.com/trustabl/agent-reliability-analyzer) - Open source (Apache-2.0) deterministic static scanner that inventories MCP servers, agents and tools in source code and flags unsafe tool definitions, missing timeouts and missing guardrails, with SARIF output; also runs as a stdio MCP server.
- (07.12.2026) [MCP Scanner by Cisco AI Defense](https://github.com/cisco-ai-defense/mcp-scanner) - Open source (Apache-2.0) Python CLI and REST API that scans MCP servers' tools, prompts, resources and source code with YARA rules, optional LLM-based analysis and the optional Cisco AI Defense API; also supports offline scans of exported tool definitions for CI.
- (03.12.2026) [Frame by lambdasec](https://github.com/lambdasec/frame) - Open source (Apache-2.0) static analyzer that scans MCP server source for hidden characters and non-literal text in tool names, descriptions and schemas, and follows tool arguments and model output to dangerous sinks. Offline, no LLM needed. CLI, GitHub Action and MCP server.
- (14.09.2026) [Small Print by Nick Costa](https://smallprint.dev) - Nightly record of what MCP servers and agent skills tell your agent: every version hashed and diffed, changes graded by published rules. Free plan and MIT-licensed CLI.
- (09.07.2026) [mcp-observatory by ClearFrame](https://github.com/clearframes/mcp-observatory) - Test, secure, and monitor MCP servers before agents depend on them. Attack simulation, schema drift detection, health scoring, SARIF integration.
- (09.03.2026) [g0 by Guard0](https://github.com/guard0-ai/g0) - Control layer for AI agents: scans MCP server configurations with 1,200+ security rules, detects rug-pull attacks via tool description hash pinning, discovers shadow AI services and tests agents against adversarial payloads, with findings mapped to the OWASP Agentic Top 10.
- (05.03.2026) [Aguara - Static security scanner for AI agent skills and MCP servers by garagon](https://github.com/garagon/aguara) - 173 detection rules across 13 categories (prompt injection, credential leaks, data exfiltration, supply chain). 4 analysis layers, offline, no LLM. CLI, GitHub Action, Docker.
- [Secure MCP - Security auditing tool to detect MCP vulnerabilities and misconfigurations by makalin](https://github.com/makalin/SecureMCP)
- [AI-Infra-Guard by Tencent Zhuque Lab](https://github.com/Tencent/AI-Infra-Guard) - MCP Server Security Analysis Tool - a comprehensive, intelligent, easy-to-use, and lightweight AI Infrastructure Vulnerability Assessment.
- [MCP Watch - Vulnerability scanner for MCP servers](https://github.com/kapilduraphe/mcp-watch)
- [mcpscan.ai](https://mcpscan.ai/)
- [MCP-Shield – Detect security issues in MCP servers by riseandignite](https://github.com/riseandignite/mcp-shield)
- [Snyk Agent Scan (formerly mcp-scan by invariantlabs-ai)](https://github.com/snyk/agent-scan)

### Gateways & proxies

- (03.12.2026) [Xainvault](https://xainvault.com) - Hosted registry for AI agent skills: scans each skill package, applies company policy and a named human approval, and serves only approved versions to Claude, ChatGPT, Cursor and VS Code over a remote MCP endpoint. Closed source, [free plan](https://xainvault.com/pricing).
- (01.12.2026) [Scalekit](https://www.scalekit.com) - Hosted MCP gateway that connects AI agents to 1,100+ apps and 55,000+ tools. Each tool call runs with the end user's own credentials from a token vault, each agent only sees the tools it is given, and every call is audit-logged. Closed source, [free plan](https://www.scalekit.com/pricing).
- (01.11.2026) [Loopthink](https://www.loopthink.ai) - Hosted MCP gateway that puts SSO, per-group tool permissions, field-level masking and a per-call audit log in front of business systems and APIs.
- (10.09.2026) [Speakeasy AI Control Plane](https://www.speakeasy.com/product/ai-control-plane) - Control plane for connecting, securing, controlling and observing agents, MCP servers and skills.
- (02.09.2026) [Bifrost by Maxim AI](https://github.com/maximhq/bifrost) - Open-source AI gateway with MCP gateway support, guardrails and provider routing for model and tool traffic.
- (21.08.2026) [SealGate](https://sealgate.ai) - Auth, RBAC and data-loss-prevention gateway for MCP and agentic AI.
- (16.06.2026) [PolicyLayer](https://policylayer.com) - Hosted gateway that applies deny-by-default policy to every MCP tool call before it runs (allow, deny, rate-limit or require approval), with argument-level rules and a per-call audit log.
- (18.03.2026) [MCPProxy - Open-source MCP gateway with BM25 tool discovery, quarantine-based security, Docker isolation, and OAuth 2.1 by smart-mcp-proxy](https://github.com/smart-mcp-proxy/mcpproxy-go)
- [MCP Guardian - Manage your LLM's access to MCP servers by eqtylab](https://github.com/eqtylab/mcp-guardian)
- [MCP Gateway - Acts as intermediary between LLMs and other MCP servers by lasso-security](https://github.com/lasso-security/mcp-gateway)
- [MCPAuth: Gateway Authentication for Secure Enterprise MCP Integrations by Oide Brett](https://github.com/oidebrett/mcpauth)
- [ToolHive - making MCP servers easy and secure by Stacklok](https://github.com/stacklok/toolhive)

### Runtime protection & audit

- (21.12.2026) [Spring AI Playground by spring-ai-community](https://github.com/spring-ai-community/spring-ai-playground) - Open-source (Apache 2.0) desktop app that checks MCP tools before they run. A tool your AI builds goes live only after its test run passes. Publishing, deleting or changing what is exposed waits for your approval by default. Every call is recorded.
- (19.12.2026) [Lelu by Lelu-ai](https://github.com/Lelu-ai/lelu) - Open-source (MIT) authorization engine for AI agents. Checks every MCP tool call against policy before it runs: allow, deny, hold for human review or redirect to a safer tool. Pins tool definitions, scans tool output for prompt injection and keeps an audit log.
- (16.12.2026) [AgentLeak by yagobski](https://github.com/yagobski/agentleak) - Open source (MIT) Python SDK, CLI and MCP server that tests AI agents for personal-data and secret leaks across tool calls, shared memory, messages and logs. Its `agentleak proxy` sits in front of an MCP server and allows, redacts or blocks each tool call against a privacy policy.
- (14.12.2026) [AgentSight by eunomia-bpf](https://github.com/eunomia-bpf/agentsight) - Open-source (MIT) eBPF-based runtime observability and tracing for AI agents that intercepts TLS-encrypted LLM traffic, MCP stdio, and Linux kernel/process events from outside the agent to causally correlate intent with OS actions without modifying agent code. [Paper](https://arxiv.org/abs/2508.02736)
- (11.12.2026) [PIC Standard by pic-standard](https://github.com/pic-standard/pic-standard) - Open standard and SDK that makes an agent justify every high-impact MCP tool call with a signed proposal, verified before the tool runs. Fail-closed MCP guard, live-argument binding so a changed argument is refused, unmapped tools denied by default.
- (07.12.2026) [Vigil SOC by DeepTempo](https://github.com/Vigil-SOC/vigil) - Open-source (Apache 2.0) AI SOC that governs MCP-using agents: declare each agent in Git, judge its behavior from spans, gateway and identity logs, and block it at agentgateway with a Deny rule after a person approves. [Write-up](https://www.deeptempo.ai/blogs/agent-security-on-vigils-own-architecture)
- (03.12.2026) [Vestige by samvallad33](https://github.com/samvallad33/vestige) - Local-first Rust command guardrail and signed audit log for AI coding agents. Blocks destructive shell commands and secret leaks before execution (102 deterministic rules) and verifies offline in-toto/DSSE PR proofs.
- (01.12.2026) [kosa8](https://kosa8.com) - Agent hooks put checks in front of every MCP call, shell command and file access a coding agent makes, record each decision to a signed audit log, and run untrusted code in sealed microVMs with host-enforced egress rules. Hosted product with a free plan. [Docs](https://docs.kosa8.com/guides/agent-hooks/)
- (12.11.2026) [Kontext by Kontext Security](https://kontext.security) - Runtime authorization and risk monitoring for AI agents, including MCP tool calls intercepted at supported pre-tool-use hooks. [Source](https://github.com/kontext-security/kontext).
- (26.10.2026) [AEGIS by Escape Studio](https://github.com/antropos17/Aegis) - Windows-first desktop agent monitoring with opt-in validating MCP gateways for explicitly configured stdio, loopback HTTP and pinned HTTPS routes; MIT, beta.
- (24.10.2026) [AgentWarden by Praesi Technologies](https://agentwarden.praesi-technologies.com/) - Desktop app for macOS and Windows that monitors AI coding agents, flags indirect prompt injection from MCP tool results, and scans installed skills, plugins and MCP servers for malicious instructions. Closed source, free tier.
- (21.10.2026) [Preloop - Open-source AI agent control plane: every MCP tool and model call allowed, denied or held for a human, budgeted and recorded by preloop](https://github.com/preloop/preloop)
- (18.08.2026) [Doberman by DobermanCore](https://github.com/DobermanCore/Doberman-Core) - Runtime authorization layer that gates every MCP tool call (pass / approve / block) before it executes. Fails closed, with TOTP step-up and a redacted audit log.
- (11.07.2026) [HOL Guard by hashgraph-online](https://github.com/hashgraph-online/hol-guard) - Local-first security harness that intercepts tool calls in AI coding agents before execution, scans MCP servers, skills and plugins for supply-chain threats, and blocks data exfiltration via pre-tool hooks.
- (11.06.2026) [HELM AI Kernel by Mindburn-Labs](https://github.com/Mindburn-Labs/helm-ai-kernel) - Tamper-evident audit layer for MCP: produces a signed receipt for every ALLOW/DENY/ESCALATE tool decision and bundles them into offline-verifiable evidence packs.
- (29.05.2026) [Prismor (formerly Immunity Agent) - self-hosted runtime control plane for AI agents that observes, holds for approval or blocks risky tool calls (secret leaks, prompt injection, supply chain), by PrismorSec](https://github.com/PrismorSec/prismor)
- (16.03.2026) [ShellWard by jnMetaCode](https://github.com/jnMetaCode/shellward) - AI agent security middleware with 8-layer defense: prompt injection detection, DLP-style data flow tracking, dangerous command blocking, PII detection. Works as SDK or OpenClaw plugin. Zero dependencies.
- (20.02.2026) [Cordum by cordum-io](https://github.com/cordum-io/cordum) - Agent orchestration platform with a native MCP server: a safety kernel evaluates policies before any tool executes, output scanning checks tool results for PII, secrets and prompt injection, and every tool call and policy decision is audited.
- [MCP Defender - Blocks malicious MCP traffic](https://github.com/MCP-Defender/MCP-Defender)
- [MCP-Dandan](https://github.com/82ch/MCP-Dandan) - Desktop security tool for real-time monitoring, threat detection, and control of MCP tool invocations.

### Testing & vulnerable labs

- (19.12.2026) [Promptfoo by promptfoo](https://github.com/promptfoo/promptfoo) - Open-source (MIT) LLM red-teaming and evaluation framework for testing AI agents and MCP servers.
- (27.07.2026) [Humanbound by humanbound](https://github.com/humanbound/humanbound) - Open source adversarial testing engine, SDK, and CLI for AI agents. Runs live-endpoint, multi-turn, and tool-abuse tests against your agent, then converts findings into deployable guardrail rules.
- [MCP Tool Poisoning Experiments by invariantlabs-ai](https://github.com/invariantlabs-ai/mcp-injection-experiments)
- [Damn Vulnerable MCP Server by harishsg993010](https://github.com/harishsg993010/damn-vulnerable-MCP-server)

## 💾 MCP Security Servers
- (19.12.2026) [Wazuh MCP Server by alokemajumder](https://github.com/alokemajumder/Wazuh-MCP-Server) - MCP server for Wazuh SIEM/XDR (4.8–4.14 and 5.0): alert triage, vulnerability and compliance queries, threat hunting and confirmed active response, with OAuth, scoped API keys and audit logging.
- (08.12.2026) [Page check by Astroware](https://check.astroware.ai) - Free tool that checks a web page for hidden text addressed to AI agents. Agents can call it over MCP at `https://check.astroware.ai/mcp` (tools `read_page`, `check_page`, `check_content`) with no sign-up.
- (07.12.2026) [Scanify MCP Server by techkar1m](https://scanify.to/developers/agents) - Hosted MCP server that checks a link before an agent opens it, and a sign-in or payment page before it types a password or pays, answering allow, review or block with the reasons. Free without a key.
- (02.12.2026) [vulntel by rozetyp](https://vulntel.com) - Free hosted MCP server for vulnerability intelligence: CVEs ranked by CISA KEV, EPSS and SSVC, distro-backport verdicts for server banners, a fact-check for hallucinated CVE claims, and assets newly in bug-bounty scope.
- (13.11.2026) [OffSeq Threat Radar MCP Server by OffSeq](https://radar.offseq.com/api-docs?tab=mcp) - Hosted MCP server for vulnerability intelligence: CVE lookups with CISA KEV, EPSS and public exploits, SBOM scans and IOC checks.
- (25.10.2026) [Safeguard MCP Server by Safeguard-sh](https://safeguard.sh/mcp) - Remote MCP server (OAuth) for the Safeguard supply chain security platform: look up projects, SBOMs, findings and vulnerabilities with EPSS and CISA KEV context.
- (11.10.2026) [jshookmcp by vmoranv](https://github.com/vmoranv/jshookmcp) - MCP workspace for instrumenting a real browser (CDP control of a signed-in Chrome session, network interception with TLS keylog, DOM/network hooks, bundle deobfuscation) so agents can observe actual behavior during security research and reverse engineering.
- (09.10.2026) [REA by morluto](https://github.com/morluto/rea) - Local CLI and MCP server for agent-assisted reverse engineering of native binaries, JavaScript/Electron apps, and .NET assemblies.
- (08.07.2026) [PolicyLayer Registry by PolicyLayer](https://policylayer.com/registry/mcp) - MCP server that checks an MCP server's identity, risk grade and per-tool risk classification before you install it. Free single-server lookups.
- [Nuclei MCP Integration by addcontent](https://github.com/addcontent/nuclei-mcp) - Provides a standardized MCP interface for Nuclei, a fast and customizable vulnerabilty scanner, for performing scans and managing vulnerablity assessments
- [Illumio MCP Server by alexgoller](https://github.com/alexgoller/illumio-mcp-server) - MCP server for interacting with Illumio Policy Compute Engine for Illumio workload management, label operations, traffic flow analysis
- [RunReveal MCP Server](https://docs.runreveal.com/reference/model-context-protocol) - MCP server for RunReveal to query security logs at scale
- [Semgrep MCP Server](https://github.com/semgrep/semgrep/tree/develop/cli/src/semgrep/mcp) - MCP server for using Semgrep to scan code for vulnerabilities, now shipped in the main `semgrep` binary
- [GhidraMCP by LaurieWired](https://github.com/LaurieWired/GhidraMCP) - MCP server for automatic reverse engineering in Ghidra, a software reverse engineering platform.
- [IDA-Pro-MCP by mrexodia](https://github.com/mrexodia/ida-pro-mcp) - MCP server for reverse engineering in IDA Pro, a tool for analyzing software and binary files.
- [binaryninja-mcp by MCPPhalanx](https://github.com/MCPPhalanx/binaryninja-mcp) - MCP server for Binary Ninja, a binary analysis tool.
- [Burp Suite MCP by PortSwigger](https://github.com/PortSwigger/mcp-server) - MCP integration for web security testing in Burp Suite, a security testing tool for web applications.
- [BloodHound-MCP-AI by MorDavid](https://github.com/MorDavid/BloodHound-MCP-AI) - MCP server integration for BloodHound, a tool for analyzing Active Directory domains.
- [RoadRecon MCP by atomicchonk](https://github.com/atomicchonk/roadrecon_mcp_server) - MCP server for Azure AD data analysis with ROADRecon, a tool for mapping Azure Active Directory environments.
- [Jadx MCP Plugin by mobilehackinglab](https://github.com/mobilehackinglab/jadx-mcp-plugin) - Jadx plugin for MCP server access via HTTP, used for decompiling Android apps.
- [VirusTotal MCP Server by w0h1v](https://github.com/w0h1v/mcp-virustotal) - MCP server for querying the VirusTotal API, a service for analyzing files and URLs for viruses.
- [Shodan MCP Server by w0h1v](https://github.com/w0h1v/mcp-shodan) - MCP server for querying the Shodan API, which provides data on Internet-connected devices.
- [DNStwist MCP Server by w0h1v](https://github.com/w0h1v/mcp-dnstwist) - MCP server for DNS fuzzing with dnstwist, a tool for detecting phishing and domain takeover threats.
- [Maigret MCP Server by w0h1v](https://github.com/w0h1v/mcp-maigret) - MCP server for OSINT data collection with Maigret, a tool that gathers user info from various sources.
- [pomerium/pomerium](https://github.com/pomerium/pomerium) - Identity-aware proxy with native support for Zero Trust access, now including MCP support.
  - Example implementations:
    - [pomerium/mcp-app-demo](https://github.com/pomerium/mcp-app-demo)
    - [pomerium/mcp-servers](https://github.com/pomerium/mcp-servers)
- [urldna/mcp](https://github.com/urldna/mcp) - urlDNA MCP server for phishing detection and URL analysis through advanced contextual scanning.
- [Google Security Operations and Threat Intelligence MCP Server - Access Google's security products and services](https://github.com/google/mcp-security)
- [AWS Security MCP - Access AWS security tools by groovyBugify](https://github.com/groovyBugify/aws-security-mcp)

## 💻 Other Useful Resources

- (26.12.2026) [VibeIncidents dataset by VibeIncidents](https://vibeincidents.com/data/) - Public log of vulnerabilities and incidents in AI coding tools as JSON (CC BY 4.0), including many MCP entries, each linked to its sources.
- (15.12.2026) [Agent Incident Register by Sefra](https://incidents.sefra.io) - Public register of cases where an AI agent or the tooling that connects agents to systems, MCP servers included, changed or exposed something real, each read from its primary source, with CC BY 4.0 data.
- (14.12.2026) [Awesome Security Agent Harnesses by Ed-Marcavage](https://github.com/Ed-Marcavage/awesome-security-agent-harnesses) - Curated list of open-source security agent harnesses, including security MCP servers for binary analysis, adversary emulation and SOC work, agent sandboxes, and benchmarks.
- (13.11.2026) [MCP & LLM Gateways vendor map by Prompt Security](https://startups.prompt.security/categories/mcp-gateway) - Map of 100+ companies building MCP gateways, MCP scanners and tool-call controls for AI agents, with each one's capabilities, deployment model and funding.
- (24.09.2026) [Orca AI Incident Archive by Continuum-AI-Corp](https://github.com/Continuum-AI-Corp/Orca-AI-Incident-Archive) - Open database of real-world AI agent security incidents, each with a primary source, including MCP-related ones.
- (20.07.2026) [MCP Drift Report by Gautam Bharti](https://mcpindex.ai/drift-report) - Measurements of silent tool-contract changes across remote servers in the official MCP registry, with a citable [Edition v1 dataset](https://doi.org/10.5281/zenodo.21449150).
- [Awesome Cybersecurity Agentic AI](https://github.com/raphabot/awesome-cybersecurity-agentic-ai) - Collection of resources on using AI agents for security use cases
- (31.03.2025) [I gave Claude root access to my server... Model Context Protocol explained by Fireship](https://www.youtube.com/watch?v=HyzlYwjoXOQ)
- (17.03.2025) [Model Context Protocol (MCP): The Key To Agentic AI by Jack Herrington](https://www.youtube.com/watch?v=VChRPFUzJGA)
- [Official MCP Specification (latest)](https://modelcontextprotocol.io/specification/latest)
- [Model Context Protocol - Official MCP website](https://modelcontextprotocol.io/) 

 
# 😎 Contributing
👍🎉 First off, thanks for taking the time to contribute! 🎉👍

[Please read and follow our contributing guide](https://github.com/Puliczek/awesome-mcp-security/blob/main/CONTRIBUTING.md)

Thanks! 🦄


# 🤝 Show your support

<div>🤝 Show your support - give a ⭐️ if you liked the content</div>

# ✔️ Disclaimer
This project can only be used for educational purposes. Using this resource against target systems without prior permission is illegal, and any damages from misuse of this software will not be the responsibility of the author.
