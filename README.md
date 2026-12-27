<div align="center">
  <a href="https://pubbias.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark-1280x360.png" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light-1280x360.png" />
      <img alt="PubBias (pubbias.com) — Auditing the Unpublished NIH Clinical Trial Denominator" src="./assets/banner-dark-1280x360.png" width="100%" />
    </picture>
  </a>

  <br />

  <p>
    <a href="https://pubbias.com"><img src="./assets/stat-trials.svg" alt="NIH CT.gov Corpus: 5,355 Trials" /></a>
    <a href="https://pubbias.com"><img src="./assets/stat-participants.svg" alt="Completed Cohort: 586,662 Participants" /></a>
    <a href="https://pubbias.com/methodology"><img src="./assets/stat-unreported.svg" alt="Overdue >24m Unreported: 25.0% (Median 31.5%)" /></a>
    <a href="https://pubbias.com/trial/NCT04664361"><img src="./assets/stat-gate.svg" alt="5-Tier Primary Gate: 732 Mirages Filtered" /></a>
    <a href="https://pubbias.com/.well-known/mcp.json"><img src="./assets/stat-mcp.svg" alt="Streamable HTTP /mcp: Keyless & <120 Tokens" /></a>
    <a href="https://doi.org/10.5281/zenodo.25664438"><img src="./assets/stat-doi.svg" alt="CERN Zenodo DOI: 10.5281/zenodo.25664438" /></a>
    <a href="https://osf.io/e3wcb"><img src="./assets/stat-osf.svg" alt="Center for Open Science OSF DOI: 10.17605/OSF.IO/E3WCB" /></a>
    <a href="https://colab.research.google.com/github/pubbias/pubbias-agent-starter/blob/main/notebooks/pubbias_doi_audit_and_dehype_demo.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Google Colab" /></a>
    <a href="https://x.com/pubbias_com"><img src="./assets/stat-x.svg" alt="X: @pubbias_com" /></a>
  </p>

  <p>
    <strong>"PubMed indexes the published numerator. PubBias audits the unpublished denominator."</strong><br />
    <sub>Independent Non-Commercial Statutory Registry &amp; Bibliometric Audit Protocol · Snapshot <code>2026-12-25</code> · Zero Medical Advice · Zero Supplement Affiliates</sub>
  </p>

  <p>
    <a href="https://pubbias.com/intervention/creatine"><img src="https://pubbias.com/badge/intervention/creatine.svg" alt="Creatine Monohydrate Live Denominator Badge" /></a>
    <a href="https://pubbias.com/intervention/vitamin-d3"><img src="https://pubbias.com/badge/intervention/vitamin-d3.svg" alt="Vitamin D3 Live Denominator Badge" /></a>
    <a href="https://pubbias.com/intervention/nicotinamide-riboside"><img src="https://pubbias.com/badge/intervention/nicotinamide-riboside.svg" alt="Nicotinamide Riboside Live Denominator Badge" /></a>
    <a href="https://pubbias.com/intervention/urolithin-a"><img src="https://pubbias.com/badge/intervention/urolithin-a.svg" alt="Urolithin A Live Denominator Badge" /></a>
    <a href="https://pubbias.com/intervention/nmn"><img src="https://pubbias.com/badge/intervention/nmn.svg" alt="NMN Live Denominator Badge" /></a>
    <a href="https://pubbias.com/intervention/resveratrol"><img src="https://pubbias.com/badge/intervention/resveratrol.svg" alt="Resveratrol Live Denominator Badge" /></a>
    <a href="https://pubbias.com/trial/NCT04664361"><img src="https://pubbias.com/badge/nct/NCT04664361.svg" alt="NCT04664361 5-Tier Gate Live Verdict Badge" /></a>
  </p>
</div>

---

## Four Core Audit &amp; Protocol Entrypoints

| Audit Surface | Live Canonical Endpoint | Statutory &amp; Algorithmic Capability |
| :--- | :--- | :--- |
| **1. Global Denominator Matrix** | [**`pubbias.com`**](https://pubbias.com) | Audits **36 benchmark supplements, peptides, longevity molecules &amp; devices** across **5,355 NIH `ClinicalTrials.gov` interventional studies** (**586,662** deduplicated completed participants; **2,042/3,989** completed trials disclosed), plus **8** outcome-domain leaderboards and **150** trial sponsors. |
| **2. 5-Tier Primary Result Gate** | [**`pubbias.com/methodology`**](https://pubbias.com/methodology)<br />[**`doi:10.5281/zenodo.25664438`**](https://zenodo.org/records/25664438)<br />[**`OSF:10.17605/OSF.IO/E3WCB`**](https://osf.io/e3wcb)<br />[**`Kaggle Dataset (CC BY 4.0)`**](https://www.kaggle.com/datasets/pubbiasresearch/nih-clinical-trial-publication-bias-benchmark) | Filters review-table mirages (`CITED_IN_REVIEWS_ONLY`) and recruitment protocols (`PROTOCOL_ONLY_MIRAGE`), weights peer-review lag `w(Δt)` (`<24m` window exempt), and runs **L5 Orphan Rescue** (`PROBABLE_UNLINKED_PUBLICATION`) for unlinked PI papers. |
| **3. `#stack=` Hype Tax Sandbox** | [**`pubbias.com/#stack=...`**](https://pubbias.com/#stack=urolithin-a:115,nmn:68,resveratrol:45,creatine:18) | **100% browser-local** RFC 3986 URL-hash calculator (zero cookies, zero PII), interactive 60fps Bayesian selection-pressure (`ρ_sel ∈ [0, 1]`) stress slider, and `1600×900` clinical audit report PNG export. |
| **4. Machine-First AI Protocol** | [**`pubbias.com/mcp`**](https://pubbias.com/.well-known/mcp.json) · [**`/llms-full.txt`**](https://pubbias.com/llms-full.txt) · [**`/openapi.json`**](https://pubbias.com/openapi.json)<br />[**`GitHub Pages Docs`**](https://pubbias.github.io/pubbias-agent-starter/) · [**`Read the Docs`**](https://pubbias.readthedocs.io/en/latest/) · [**`HF Static Space`**](https://huggingface.co/spaces/pubbias/clinical-denominator-verifier) · [**`Postman Workspace`**](https://www.postman.com/pubbias-protocol/pubbias-clinical-denominator-and-doi-audit/overview) | Keyless Streamable HTTP MCP (**6 read-only tools**, `<120 tokens` compact responses, reverse DOI/PMID audit across **6,594+** indexed papers), A2A `0.3.0`, Agent Skills RFC `0.2.0`, `/*.md` mirrors, and RSS [**`/feed.xml`**](https://pubbias.com/feed.xml). |

---

## 30-Second Multi-Host AI &amp; CLI Quickstart (100% Free · Zero API Key)

> **Open-Source Python/TS SDKs, Multi-Arch OCI Containers &amp; 8-Host Starter Kit (MIT)**: [**`pubbias/pubbias-agent-starter`**](https://github.com/pubbias/pubbias-agent-starter) — registered on the [**Official MCP Registry (`com.pubbias/mcp`)**](https://registry.modelcontextprotocol.io/v0.1/servers/com.pubbias%2Fmcp/versions/latest); includes zero-dependency Python SDK &amp; CLI ([**`pypi.org/project/pubbias`**](https://pypi.org/project/pubbias/) · `pip install pubbias` · `uvx pubbias`), TypeScript Bayesian &amp; Kaplan-Meier math kernel ([**`jsr.io/@pubbias/math`**](https://jsr.io/@pubbias/math) · `100%` JSR score · `npx jsr add @pubbias/math`), multi-arch (`linux/amd64` + `linux/arm64`) non-root OCI containers ([**`hub.docker.com/r/pubbias/mcp`**](https://hub.docker.com/r/pubbias/mcp) · `docker run -i --rm docker.io/pubbias/mcp:1.2.0` &amp; `ghcr.io/pubbias/pubbias-mcp:1.2.0`), `server.json`, `bin/pubbias-mcp.mjs` stdio bridge, `skills/pubbias/SKILL.md` ([**`skills.sh/pubbias/pubbias-agent-starter`**](https://www.skills.sh/pubbias/pubbias-agent-starter)), Claude Code `.claude-plugin/`, Gemini CLI `gemini-extension.json`, Cursor, Cline, Glama, and systematic-review DOI mirage screeners.
>
> **DeepSeek Harness (`dsh`) Native Plugin (MIT)**: [**`pubbias/dsh-pubbias`**](https://github.com/pubbias/dsh-pubbias) — zero-dependency `dsh.bundle` plugin registering all 6 tools natively on `ctx.tools` (`dsh plugin --profile web add https://github.com/pubbias/dsh-pubbias/releases/download/v1.2.0/dsh-pubbias-1.2.0.tgz`).
>
> **PubMed, PMC, EuropePMC &amp; NIH ClinicalTrials.gov Companion (MIT Userscript &amp; MV3 Extension)**: [**Greasy Fork Userscript (`v1.2.0`)**](https://greasyfork.org/en/scripts/613166-pubbias-clinical-denominator-companion-pubmed-clinicaltrials-gov) · [**Edge / Firefox MV3 Packages**](https://github.com/pubbias/pubbias-agent-starter/releases/tag/v1.2.0) — overlays 5-Level Primary Result Gate verdicts, lag maturity weight `w(Δt)`, and parent molecule unpublished denominators directly on biomedical study pages (`permissions: []`, zero browsing history, zero cookies).

### 1. Python SDK &amp; CLI (`pip install pubbias` · `uvx pubbias`), Claude Code, Agent Skills &amp; Gemini CLI

```bash
# Official Zero-Dependency Python SDK, CLI & MCP Stdio Server (PyPI)
pip install pubbias
pubbias doi 10.1007/s11357-022-00705-1 10.3390/ijms25105503
# (or zero-install MCP stdio bridge via uv: uvx pubbias)

# Claude Code Plugin Marketplace (1-step MCP + Agent Skill install on Claude Code 2.1.275+)
/plugin install pubbias --marketplace pubbias/pubbias-agent-starter
# (or direct Streamable HTTP MCP: claude mcp add --transport http pubbias https://pubbias.com/mcp)

# Agent Skills (agentskills.io / Vercel skills.sh / Codex / Antigravity)
npx skills add pubbias/pubbias-agent-starter

# Google Gemini CLI Official Extension
gemini extensions install https://github.com/pubbias/pubbias-agent-starter
```

### 2. Claude Desktop / Cursor / Windsurf / VS Code Copilot / Cline (`mcp.json`)

```json
{
  "mcpServers": {
    "pubbias": {
      "type": "http",
      "url": "https://pubbias.com/mcp"
    }
  }
}
```

### 3. Direct Terminal `curl` (MCP JSON-RPC · Markdown Mirror · Reverse DOI/PMID Audit)

```bash
# A. Streamable HTTP MCP tool call (<120 tokens, deterministic statutory funnel + survival score)
curl -sS -X POST https://pubbias.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_intervention_audit","arguments":{"intervention":"urolithin-a"}}}'

# B. Reverse-verify any PubMed PMID or paper DOI against the 5-Tier Primary Result Gate
curl -sS "https://pubbias.com/api/search?q=10.1007/s11357-022-00705-1"

# C. Content-negotiated Markdown mirror for zero-plugin LLM / RAG agents
curl -sS -H "Accept: text/markdown" https://pubbias.com/trial/NCT04664361
```

<details>
<summary><strong>View All 6 Read-Only MCP Tools &amp; Auto-Discovery Endpoints</strong></summary>

<br />

| MCP Tool Name | Deterministic Audit Function |
| :--- | :--- |
| `search_interventions` | Resolve molecules, commercial brand synonyms (`Mitopure → urolithin-a`, `Tru Niagen → nicotinamide-riboside`, `Uthever → nmn`), or `A vs B` comparisons. |
| `get_intervention_audit` | Statutory NIH trial funnel, `>24m` unreported participant share, 7 clinical audit redlines, and Bayesian survival score (`0–100`). |
| `audit_nct_trial` | `O(log N)` bucket audit of any 8-digit `NCT` trial: 5-Tier Primary Result Gate verdict, mirage/retraction flags, and `PB-SEAL-V1` fingerprint. |
| `audit_publication` | Reverse-lookup any paper `DOI`, `PMID`, or PubMed URL across 6,594+ indexed papers to verify primary trial results vs. review/protocol mirages. |
| `get_category_leaderboard` | Rank entities across `all`, `high_attrition`, `anchors`, 6 tracks, or 8 domain-specific health outcome subsets. |
| `audit_supplement_stack_lite` | Compute Monthly Hype Tax exposure across a multi-supplement stack and return a pre-filled `#stack=` local privacy sandbox deep link. |

**Standard Auto-Discovery Manifests (`HTTP 200`, Keyless):**
- Official MCP Server Card: [`https://pubbias.com/.well-known/mcp/server-card.json`](https://pubbias.com/.well-known/mcp/server-card.json)
- MCP Discovery &amp; Ed25519 Domain Auth: [`https://pubbias.com/.well-known/mcp.json`](https://pubbias.com/.well-known/mcp.json) · [`/.well-known/mcp-registry-auth`](https://pubbias.com/.well-known/mcp-registry-auth)
- Agent Skills Discovery RFC `0.2.0`: [`https://pubbias.com/.well-known/agent-skills/index.json`](https://pubbias.com/.well-known/agent-skills/index.json) · [`SKILL.md`](https://pubbias.com/.well-known/agent-skills/pubbias/SKILL.md)
- A2A Agent Card `0.3.0` &amp; OpenAPI `3.1.0`: [`https://pubbias.com/.well-known/agent-card.json`](https://pubbias.com/.well-known/agent-card.json) · [`/openapi.json`](https://pubbias.com/openapi.json)
- LLM Full Reference &amp; Live RSS Watch: [`https://pubbias.com/llms.txt`](https://pubbias.com/llms.txt) · [`/llms-full.txt`](https://pubbias.com/llms-full.txt) · [`/feed.xml`](https://pubbias.com/feed.xml)

</details>

---

## Independence Charter &amp; Missing DOI Researcher Rescue

- **100% Conflict-Free Bibliometric Audit**: PubBias provides **zero medical advice**, **zero dosage prescriptions**, and **zero supplement affiliate links, sponsorships, or paid rankings**. All figures represent objective statutory registry and open bibliometric statistics linking directly to official [NIH ClinicalTrials.gov](https://clinicaltrials.gov) and [PubMed](https://pubmed.ncbi.nlm.nih.gov) records.
- **Report an Unlinked Primary Trial DOI**: Know a peer-reviewed primary outcome paper whose metadata omitted its NIH `NCT` number? Submit it via any trial card on [**pubbias.com**](https://pubbias.com), email **`audit@pubbias.com`**, or tag [**`@pubbias_com`**](https://x.com/pubbias_com) on X.
