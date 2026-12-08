# AIKDNA — KDNA Open Protocol & Toolchain

> **Repository Home:** All 8 active open-source repositories and releases live under [`github.com/aikdna`](https://github.com/aikdna) (`github.com/ai-kdna` serves as the organization storefront page only).

[Website (`aikdna.com`)](https://aikdna.com) · [中文官网 (`aikdna.cn`)](https://aikdna.cn) · [KDNA Work (`kdnawork.com`)](https://kdnawork.com) · [KDNA Hub (`kdnahub.com`)](https://kdnahub.com/) · [Case Studies & Benchmarks](https://aikdna.com/en/explore/systems) · [KDNA Reader (macOS)](https://aikdna.com/en/downloads) · [Organization Storefront (`ai-kdna`)](https://github.com/ai-kdna)

**KDNA (`.kdna`) is an open, portable, permanently account-free file format for human thinking, judgment, and taste.**

Each `.kdna` work packages structured judgments—question, core claim, reasoning, trade-offs, stop boundaries, and common misuses—into a versioned file that humans can read directly in **KDNA Reader** and AI Agents can load selectively (`catalog` → `exact_selection`) with supporting premises and constraints kept intact.

---

## Active Public Repositories (8-Repo Allowlist · Container `0.6.0`)

| Repository | Current Release / Package | Role |
| :--- | :--- | :--- |
| [`aikdna/kdna`](https://github.com/aikdna/kdna) | [`@aikdna/kdna-core@0.37.16`](https://www.npmjs.com/package/@aikdna/kdna-core) · [`@aikdna/kdna-read@0.13.10`](https://www.npmjs.com/package/@aikdna/kdna-read) | Open Container `0.6.0` specification, schemas, conformance suites, Core admission/crypto SDK, and Selective Read SDK ([中文 README](https://github.com/aikdna/kdna/blob/main/README.zh.md)) |
| [`aikdna/kdna-cli`](https://github.com/aikdna/kdna-cli) | [`@aikdna/kdna-cli@0.47.7`](https://www.npmjs.com/package/@aikdna/kdna-cli) | Official Native `0.6.0` CLI (Node.js `>=22`, offline & account-free): `init`, `validate-input`, `lint`, `create`, `review`, `doctor`, `explain`, `protect`, `unprotect`, `inspect`, `validate`, `read`, `diff`, `export-draft`, `draft-patch`, `source-open`, `source-pack`, `convert` |
| [`aikdna/kdna-skills`](https://github.com/aikdna/kdna-skills) | [`@aikdna/kdna-mcp-server@0.8.11`](https://www.npmjs.com/package/@aikdna/kdna-mcp-server) | Agent Skills (`kdna-creator`, `kdna-loader`) for Claude Code / Cursor / Codex / Antigravity and optional local stdio MCP adapter ([Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers/io.github.aikdna%2Fkdna-mcp-server/versions/0.8.11) · [Glama Grade A](https://glama.ai/mcp/servers/aikdna/kdna-skills)) |
| [`aikdna/kdna-assets`](https://github.com/aikdna/kdna-assets) | [`kdna-whitepaper-2.1.0`](https://github.com/aikdna/kdna-assets/releases/tag/kdna-whitepaper-2.1.0) · [All Releases](https://github.com/aikdna/kdna-assets/releases) | Official public `.kdna` works: bilingual *KDNA Whitepaper* `v2.1.0` (`CC BY 4.0`, 40 judgments · [Zenodo DOI `10.5281/zenodo.24942589`](https://zenodo.org/records/24942589) · Concept DOI `10.5281/zenodo.24942588`) plus 4 bilingual exemplars (`human-writing-system` `v1.0.1`, `code-review-system` `v1.0.2`, `fde-enterprise-ai-delivery` `v1.0.0`, `production-release-gate` `v1.0.0`, `Apache-2.0`) |
| [`aikdna/kdna-work`](https://github.com/aikdna/kdna-work) | [`v0.2.0`](https://github.com/aikdna/kdna-work/releases/tag/v0.2.0) (Public preview · [kdnawork.com](https://kdnawork.com)) | Open-source (`Apache-2.0`) local-first desktop AI workstation for distilling and applying `.kdna` files (`151.2 MB` notarized Apple silicon DMG). Skip-login local use, BYO-LLM / Ollama, zero cloud heartbeat; optional `AIKDNA ID` cross-device sharing gated by default. |
| [`aikdna/kdna-reader-releases`](https://github.com/aikdna/kdna-reader-releases) | [`v0.3.8-build34`](https://github.com/aikdna/kdna-reader-releases/releases/tag/v0.3.8-build34) | Signed & Apple-notarized macOS Apple silicon **KDNA Reader** binary releases (`6.38 MB`, zero cloud heartbeat) and SHA-256 checksums, bundling bilingual *KDNA Whitepaper* `v2.1.0` offline (optional free `AIKDNA ID` for multi-tab comparison) |
| [`aikdna/kdna-hub`](https://github.com/aikdna/kdna-hub) | [KDNA Hub (`kdnahub.com`)](https://kdnahub.com/) | Public `.kdna` judgment asset directory index and zero-secret community PR submission repository |
| [`aikdna/homebrew-tap`](https://github.com/aikdna/homebrew-tap) | `brew tap aikdna/tap` | Official macOS Homebrew Cask distribution tap for KDNA desktop releases |

---

## Try One Command (Node.js `>=22`, Account-Free)

```sh
# Download an official bilingual exemplar and browse its 22-judgment catalog
curl -fsSLo kdna-code-review-system-1.0.2.en.kdna \
  https://dl.aikdna.com/exemplars/code-review/kdna-code-review-system-1.0.2.en.kdna
npx -y @aikdna/kdna-cli@0.47.7 read kdna-code-review-system-1.0.2.en.kdna \
  --mode catalog --allow-read --format human
```

> **China npm mirror:** place `--registry` before `-y`:
> `npx --registry=https://registry.npmmirror.com -y @aikdna/kdna-cli@0.47.7 read kdna-code-review-system-1.0.2.en.kdna --mode catalog --allow-read --format human`

---

## Observed 192-Run Benchmark Summary & Honest Trade-Offs

Across two public bilingual exemplars ([Overview & Full Artifact Table](https://aikdna.com/en/explore/systems) · [中文总览](https://aikdna.com/zh/explore/systems) — `2` models × `4` arms × `12` leak-free cases per domain, `192` total runs archived Nov 24, 2026; Arms C/D ran on `@aikdna/kdna-cli@0.45.2`):

- **Human-Sounding Writing (`v1.0.1`, 96 runs · [Case Study](https://aikdna.com/en/explore/human-writing)):** Selective Read achieved **`23/24` (`95.8%`)**, matching equal-length full Markdown (`23/24`, vs `11/24` no-system / `12/24` short prompt), cutting Step-3 context **`-85.2%`** and total input tokens **`-39.7%` to `-45.2%`**.
- **Code Review (`v1.0.2`, 96 runs · [Case Study](https://aikdna.com/en/explore/code-review)):** Defect & P0 strict accuracy reached **`17/18` (`94.4%`)** (overall literal-strict **`20/24`** vs full Markdown **`22/24`**), cutting Step-3 context **`-84.0%`** and total input tokens **`-52.6%` to `-54.5%`**.
- **Trade-offs & Counterexample:** Selective Read adds **1 selection round-trip (`+8–38s`)**, and on Group 3 good-PR counterexamples `GPT-6-Luna` produced false blocks where the graph lacked a `conflicts_with` edge between `#19` and `#01`.

---

## Links & Security

- **Start Here:** [`aikdna/kdna` Documentation (EN)](https://github.com/aikdna/kdna/blob/main/docs/start-here.md) · [中文文档](https://github.com/aikdna/kdna/blob/main/docs/start-here.zh.md) · [Public Status](https://aikdna.com/en/docs/status)
- **Community Discussions:** [`aikdna/kdna/discussions`](https://github.com/aikdna/kdna/discussions)
- **Security Reporting:** [`aikdna/kdna/SECURITY.md`](https://github.com/aikdna/kdna/blob/main/SECURITY.md)
