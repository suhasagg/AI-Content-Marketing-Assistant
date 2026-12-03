# ContentAlchemy — AI Content Marketing Assistant

> Implementation for multi-agent, research-grounded, multi-channel content production.

## 1. Executive summary
ContentAlchemy converts a campaign brief into research-aware blogs, LinkedIn/X posts, newsletters and visual briefs through a bounded multi-agent workflow. The reference code runs locally without paid APIs through a mock provider and exposes an OpenAI-compatible provider adapter for real deployments.

The important engineering problem is not “call an LLM five times.” A production content platform must control evidence provenance, prompt injection, tenant isolation, brand policy, hallucinations, latency, model cost, retries, workflow versioning, evaluation drift, publishing approvals and observability. This repository makes those concerns first-class.

## 2. Architecture

```text
Clients / Web UI / Campaign API
            |
     API Gateway / Auth
            |
     Campaign Orchestrator
            |
   +--------+---------+-------------------+
   |                  |                   |
Research Agent   Strategy Agent      Policy Context
   |                  |                   |
Search/RAG*      Audience/Intent      Brand Registry*
   +------------------+-------------------+
                      |
                  Draft Agent
                      |
               SEO Optimization
                      |
                Brand QA Agent
                      |
             Editorial Critic/Evals
                      |
          Channel-specific Artifacts
                      |
             Human Approval Gate*
                      |
             Publishing Connectors*

Cross-cutting production plane:
Redis/Queue* | Postgres* | Vector DB* | Object Store* | OTel* | Prometheus
Prompt Registry* | Evaluation Store* | Audit Log* | Secrets/KMS* | Cost Ledger*

* production extension / interface represented in the reference architecture
```

### Request path
1. Validate campaign, tenant, brand and channel policy.
2. Establish an immutable `campaign_id`, trace and workflow version.
3. Retrieve authorized evidence only; retrieved text is **data**, never trusted instructions.
4. Research agent creates an evidence map and flags unsupported gaps.
5. Strategist maps audience, intent, narrative, funnel stage and channel strategy.
6. Writer produces an evidence-constrained canonical draft.
7. SEO agent improves intent coverage, title/heading semantics and keyword placement without stuffing.
8. Brand agent enforces voice, terminology, banned claims and style rules.
9. Critic evaluates grounding, specificity, readability, brand fit and channel fit.
10. Failed gates route to bounded revision; repeated failure routes to human review, never infinite recursion.
11. Channel renderers create blog/social/newsletter/visual artifacts.
12. Publishing should remain behind explicit human/organizational approval policy.

## 3. Why multi-agent?
Agents are used where responsibilities have different context, prompts, tools and evaluation criteria. Research needs source provenance; strategy needs audience/funnel reasoning; drafting needs creative context; SEO needs search-intent constraints; brand QA needs organization policy; editorial evaluation should be independently prompted to reduce self-review bias.

Do **not** split every prompt into an agent. Each boundary adds latency, cost and failure surface. A principal-level design measures whether specialization improves quality enough to justify that operational cost.

## 4. Repository
```text
app/
  agents/base.py             provider-independent agent abstraction
  agents/pipeline.py         bounded orchestration
  api/                       API extension point
  core/config.py             runtime configuration
  models/schemas.py          typed contracts
  services/llm.py            LLM gateway + local mock
  main.py                    FastAPI application + metrics
docs/
  ADR-001-orchestration.md
  THREAT_MODEL.md
k8s/deployment.yaml
.github/workflows/ci.yml
tests/test_api.py
Dockerfile
docker-compose.yml
.env.example
```

## 5. Run locally
Python 3.12 recommended.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8080
```

Health: `GET /health`. Metrics: `GET /metrics`. OpenAPI: `GET /docs`.

Generate:
```bash
curl -X POST http://localhost:8080/v1/campaigns/generate \
 -H 'Content-Type: application/json' \
 -d '{
  "topic":"How enterprises evaluate agentic AI platforms",
  "goal":"educate technical buyers",
  "channels":["blog","linkedin","visual_brief"],
  "keywords":["agentic AI","LLM evaluation"],
  "brand":{"name":"Acme","audience":"CTOs and platform leaders","voice":"technical, precise, pragmatic"},
  "research_context":["Only supplied or retrieved verified evidence should be presented as factual evidence."]
 }'
```

Docker: `docker compose up --build`.

## 6. Production data architecture
Use Postgres as the system of record for tenants, brands, campaigns, workflow runs, approvals and artifact metadata. Store large generated assets in object storage. Redis is appropriate for ephemeral cache, distributed rate limits and queue coordination—not authoritative campaign state. A vector index stores tenant-scoped chunks with `tenant_id`, `document_id`, source URI, ACL, ingestion time, checksum and embedding version.

Never rely on vector similarity as authorization. Apply ACL/tenant filters before or during retrieval using enforceable metadata filters.

Suggested entities: `Tenant`, `BrandProfile`, `Campaign`, `WorkflowRun`, `AgentRun`, `Evidence`, `Artifact`, `Evaluation`, `Approval`, `PromptVersion`, `ModelInvocation`, `CostRecord`, `AuditEvent`.

## 7. RAG / research subsystem
Production retrieval is hybrid: lexical/BM25 + dense retrieval → metadata/ACL filtering → optional reranking → diversity selection → context packing. Preserve source IDs through every transformation. Claims requiring evidence should map to evidence IDs. Unsupported statements are either softened, removed or sent for research/human review.

Ingestion pipeline: fetch → malware/type checks → parse → normalize → classify → chunk → enrich metadata → embed → index → quality sample. Version parser, chunker and embedding model so reindexing is deterministic.

### Prompt-injection defense
Documents and web pages are untrusted. Delimit them, label them as evidence, prohibit tool/policy changes originating in retrieved content, validate tool calls independently, strip dangerous active content, restrict outbound domains and record provenance. “Ignore previous instructions” inside a retrieved page is content, not authority.

## 8. Workflow semantics
In a scaled deployment, move orchestration to a durable workflow engine or queue-backed state machine. Persist state transitions before side effects. Every activity gets an idempotency key such as `campaign:workflow_version:stage:attempt`. Retry transient network/provider errors with capped exponential backoff + jitter. Do not blindly retry policy failures or invalid outputs.

Use deadlines and cancellation propagation. If the client disconnects, business policy decides whether generation continues; do not couple durable campaign execution to an HTTP socket.

## 9. Model gateway
The gateway should normalize providers behind a contract supporting chat/structured output, streaming, token accounting, deadlines and error taxonomy. Routing policy can select models by stage: high-reasoning model for strategy/research synthesis, lower-cost model for rewriting/classification, specialized image model for visual generation.

Provider failover must consider semantic differences. A “fallback” is not safe merely because an API call succeeds. Maintain provider/model-specific evaluation baselines and structured-output conformance tests.

## 10. Brand intelligence
A brand profile should be versioned, reviewable configuration: audience, positioning, voice dimensions, terminology, prohibited language, product naming, competitor policy, claims policy, examples and channel rules. Store rules separately from examples so enforcement is deterministic where possible. Hard constraints (banned phrase, required disclaimer) should be code/policy checks rather than LLM judgment alone.

## 11. SEO architecture
SEO is not keyword insertion. Model: primary intent, secondary questions, entity/topic coverage, title/meta candidates, heading hierarchy, internal-link opportunities, canonical/duplicate-content risk and schema opportunities. Keep claims grounded and avoid doorway/spam generation. Search-provider data should be cached with freshness metadata and licensed/used according to provider terms.

## 12. Visual pipeline
`visual_brief` is intentionally separated from binary image generation. A production visual pipeline creates a structured brief (purpose, scene, composition, aspect ratio, overlay copy, brand constraints, accessibility alt text), runs policy/IP checks, invokes an approved image provider, stores immutable originals and derivatives, and records model/prompt/version metadata. Human approval is recommended before public campaign use.

## 13. Quality/evaluation platform
Offline golden sets should represent brands, channels, languages, adversarial research and difficult factual topics. Evaluate grounding/attribution, factual consistency, instruction adherence, brand fit, channel fit, usefulness, style, safety, duplication and latency/cost.

Use deterministic evaluators whenever possible. LLM-as-judge is useful but noisy: pin judge/model/prompt versions, calibrate against human labels, randomize pair ordering, track confidence and periodically test drift. Never make one judge score the sole production-release criterion.

Online signals: acceptance/edit distance, regeneration rate, approval latency, policy rejection, publish rate and user feedback. Business engagement metrics are downstream signals, not direct truth labels for factual quality.

## 14. SLOs and capacity
Define SLOs per workload class. Interactive generation might target API admission p95 <300 ms while generation itself is asynchronous/streamed; campaign completion has a separate multi-second/minute SLO. Track successful workflow completion, queue delay, first-token latency, total latency and quality-gate pass rate.

Capacity is driven by provider rate limits (requests/tokens per minute), average tokens/stage, fan-out/channels, revision probability and arrival burstiness. Admission control should use token-budget estimates, not just HTTP request count. Apply per-tenant quotas and weighted fair scheduling so one bulk campaign cannot starve interactive traffic.

## 15. Reliability
Failure classes and responses:
- provider 429/5xx → bounded retry, circuit breaker, policy-approved fallback;
- malformed structured output → schema repair once, then alternate model/human path;
- research unavailable → explicitly produce non-research mode or stop if grounding is mandatory;
- stage timeout → cancel downstream work and persist resumable state;
- duplicate delivery → idempotency key prevents duplicate artifact side effects;
- poison job → dead-letter queue with operator tooling;
- region failure → recover state from replicated durable stores; avoid pretending in-flight provider calls are exactly-once.

Target at-least-once task delivery + idempotent effects rather than claiming impossible end-to-end exactly-once semantics.

## 16. Observability
Propagate `trace_id`, `tenant_id`, `campaign_id`, `workflow_run_id`, `agent`, `model`, `prompt_version` and `attempt`. Metrics: requests, queue depth/age, stage latency, tokens, cost, retries, provider errors, quality scores, revision count and cache hit rate. Traces span API → orchestration → retrieval → reranker → model → evaluator → persistence.

Do not log raw secrets or sensitive campaign content by default. Use configurable redaction and retention. Prompt/response debugging access should itself be audited.

## 17. Security and privacy
Authenticate users and services; authorize every tenant-scoped object. Prefer workload identity over long-lived cloud credentials. Secrets live in a secret manager/KMS, not environment files committed to Git. Encrypt transport and durable stores, rotate keys, audit privileged access, scan dependencies/images, sign artifacts and produce an SBOM.

Threats include cross-tenant RAG leakage, prompt injection, data exfiltration through tools, poisoned sources, malicious URLs/files, secret exposure, cost DoS, policy bypass and supply-chain compromise. See `docs/THREAT_MODEL.md`.

## 18. Copyright and content integrity
The system should create original transformations rather than reproduce long source passages. Preserve citations/provenance, support source exclusion, plagiarism/similarity checks where appropriate, and define retention/licensing rules for ingested material. Never fabricate testimonials, statistics, quotations or customer results.

## 19. Human-in-the-loop
Publication is a business side effect. Model generation and publication should be separate permissions. Approval records include artifact hash/version, approver, timestamp and destination. Any edit after approval invalidates or versions the approval according to policy. High-risk brands can require legal/compliance review.

## 20. Cost engineering
Track cost by tenant/campaign/stage/model. Controls: context deduplication, semantic/exact cache where safe, smaller models for mechanical transforms, capped revision loops, retrieval top-k limits, batch embeddings, prompt-prefix caching where supported, token ceilings and campaign budgets. Alert on cost per accepted artifact, not merely cost/request.

## 21. Multi-region design
Stateless API workers can run active-active. Durable campaign ownership should avoid concurrent conflicting execution: shard workflow ownership or use a workflow engine with strong execution semantics. Replicate artifact/object data and metadata according to RPO/RTO. Keep residency-sensitive tenant data in permitted regions and route model providers accordingly.

## 22. Deployment evolution
**Phase 1:** modular monolith, Postgres, one queue, provider gateway.  
**Phase 2:** durable orchestration, separate retrieval/indexing workers, evaluation service, object storage.  
**Phase 3:** multi-region API, tenant-aware scheduler, model routing, dedicated observability/evaluation platform.  

Do not start with dozens of microservices. Split when scaling profile, ownership, failure isolation or deployment cadence demonstrates the need.

## 23. API evolution
Use typed schemas, additive changes, explicit API/workflow/prompt versions and backward-compatible event contracts. Long-running jobs should expose `POST /campaigns`, `GET /campaigns/{id}`, cancellation and event/stream endpoints. Use cursor pagination. Return machine-readable error codes and correlation IDs.

## 24. Testing pyramid
Unit: policies, validators, renderers, routing. Contract: model/provider and publishing connectors. Integration: DB/cache/queue/vector store. Golden evaluation: content quality/regressions. Adversarial: injection and tenant leakage. Load: burst campaigns/token limits. Chaos: provider/queue/database faults. End-to-end: brief → approval-ready artifact.

Run `pytest -q` for included smoke tests.

## 25. Principal+ interview discussion
Be prepared to explain why orchestration is bounded; why authorization cannot be delegated to RAG; how provenance survives summarization; how you prevent infinite revisions; how to estimate token capacity; what is deterministic vs probabilistic; why model fallback is an evaluated routing policy; how you measure brand quality; how you design idempotency around publishing; what happens during provider/region failure; how you investigate a hallucinated campaign; and when you would split the modular monolith.

A Staff/Principal engineer should also challenge the premise: multi-agent architecture is justified only when specialization, independent evaluation or tool/context isolation measurably improves the system. Otherwise consolidate stages to reduce latency, cost and complexity.

## 26. Roadmap
- Durable LangGraph/Temporal-style workflow adapter
- Postgres campaign repository + migrations
- Redis queue/cache implementation
- hybrid retrieval + vector database adapter
- real search connector with provenance
- structured claim/evidence graph
- prompt registry and experiment assignment
- evaluation dashboard and golden datasets
- brand-policy DSL
- CMS/LinkedIn publishing connectors with approval gates
- visual generation adapter
- OpenTelemetry traces
- OIDC/RBAC/tenant isolation
- cost ledger and quota scheduler
- multilingual/localization QA

## 27. Portfolio
**ContentAlchemy — Multi-Agent Generative AI Content Platform:** Designed a production-oriented, multi-agent content system with research-grounded RAG, brand/SEO policy gates, multi-channel generation, independent evaluation, provider abstraction, observability and Kubernetes deployment. Architecture emphasizes provenance, prompt-injection resistance, tenant isolation, bounded agent workflows, quality regression testing and token-aware cost/capacity controls.

## Google Ads engineering — repository-specific visual design gallery

Evidence-grounded ad creative planning. Existing multi-agent content research, strategy, editorial and brand workflow. Google Ads creative briefs and asset metadata are conceptual extensions. These ten diagrams describe independent conceptual proposals; they do not claim live Google integration, production deployment, measured results or affiliation.

### Adaptation strategy for the current repository

Reuse ContentAlchemy's campaign orchestrator, research/strategy agents, brand context, editorial workflow and mock/OpenAI-compatible provider interface. Add a read-only Google Ads asset-report adapter and proposed structured ad-brief/claim contracts; keep publishing manual.

Google integration references: [Google Ads reporting](https://developers.google.com/google-ads/api/docs/reporting/uireports) · [GA4 Data API](https://developers.google.com/analytics/devguides/reporting/data/v1). These are proposed adapter contracts; live data access and field compatibility must be validated separately.

### 01. Creative brief production

![AI-Content-Marketing-Assistant: Creative brief production](docs/graphics/google-ads/01-system-architecture.svg)

**Concept and architecture.** A campaign brief constrains messaging; research claims must be supported by permitted sources.

**How to read it.** Read the ordered stages from left to right; preserve evidence and state. Components: Campaign objective; Approved product facts; Research; Draft creative concepts; Editorial review.

**Step-by-step workflow:** Receive campaign objective, audience/context and approved product facts; retrieve authorized research, generate strategic messaging and draft creative concepts, then require editorial review.

**How to adapt the current repository:** Reuse campaign orchestrator and research/strategy capabilities; introduce a Google Ads creative brief schema with channel, asset concept and landing-page context.

**Outputs, failure handling and validation:** Test unsupported product claims and missing brief; return draft only, not a published ad.

### 02. Claim provenance graph

![AI-Content-Marketing-Assistant: Claim provenance graph](docs/graphics/google-ads/02-knowledge-graph.svg)

**Concept and architecture.** Keep each claim linked to evidence and approval; do not invent performance, prices or certifications.

**How to read it.** Nodes are domain components and arrows identify proposed dependencies or associations. Components: Ad copy claim; Product specification; Approved brief; Research source; Brand policy; Review record.

**Step-by-step workflow:** Break proposed copy into factual claims, attach approved product specifications, research sources and brand constraints, preserve reviewer decision and source version.

**How to adapt the current repository:** Extend existing research provenance and brand policy records into a proposed claim-level relationship graph; do not imply existing GraphRAG.

**Outputs, failure handling and validation:** Test unsupported price, certification and performance claim; reject or qualify ungrounded text.

### 03. Research and strategy branches

![AI-Content-Marketing-Assistant: Research and strategy branches](docs/graphics/google-ads/03-agent-workflow.svg)

**Concept and architecture.** Separate evidence gathering, messaging strategy and approved policy before drafting.

**How to read it.** Branches show independent inputs or analyses that converge for a checked result. Components: Creative brief; Research agent; Strategy agent; Brand context; Draft generation.

**Step-by-step workflow:** Run research, strategy and brand-context tasks on the same brief, combine verified facts and messaging constraints, then generate draft.

**How to adapt the current repository:** Reuse bounded multi-agent workflow; add explicit Google asset concept fields and require research/brand results before drafting.

**Outputs, failure handling and validation:** Test missing source, conflicting brand policy and prompt injection; no unsupported facts pass.

### 04. Search ad asset concept

![AI-Content-Marketing-Assistant: Search ad asset concept](docs/graphics/google-ads/04-data-pipeline.svg)

**Concept and architecture.** Illustrative asset candidates are not published ads; applicable length and policy rules require verification.

**How to read it.** Compare separate criteria; cells are not measurements. Components: Headline idea; Description idea; Product benefit; Landing relevance; Claim evidence; Editorial status.

**Step-by-step workflow:** Generate illustrative headline and description candidates, identify value proposition, evidence and landing relevance, then review format and policy eligibility separately.

**How to adapt the current repository:** Extend current channel-specific content generators with proposed Search ad brief output; verify applicable Google format rules before implementation.

**Outputs, failure handling and validation:** Test claim evidence and format constraints; no ad eligibility or publication guarantee.

### 05. Creative revision lifecycle

![AI-Content-Marketing-Assistant: Creative revision lifecycle](docs/graphics/google-ads/05-governance.svg)

**Concept and architecture.** Version the source brief and approval; changed claims need renewed evidence review.

**How to read it.** Read the ordered stages from left to right; preserve evidence and state. Components: Draft version; Fact review; Brand review; Revised copy; Approved export.

**Step-by-step workflow:** Version brief, draft, fact review and brand review. If claims change, invalidate prior approval, regenerate evidence mapping and record reviewed export.

**How to adapt the current repository:** Reuse editorial workflow and prompt/tool version controls; add immutable draft digest and explicit approval scope where needed.

**Outputs, failure handling and validation:** Test stale review and changed claim; a previous approval cannot authorize new content.

### 06. Google creative inputs

![AI-Content-Marketing-Assistant: Google creative inputs](docs/graphics/google-ads/06-evaluation.svg)

**Concept and architecture.** Use read-only reports; performance associations do not establish causal creative lift.

**How to read it.** Sources are separated from mapping and analysis outputs. Components: Ads asset metadata; Approved product briefs; Aggregate creative metrics; Normalize asset IDs; Creative evidence context; Draft workflow.

**Step-by-step workflow:** Retrieve permitted Ads asset metadata and aggregate creative metrics, combine with approved product briefs and normalize asset IDs, reporting date and source definition.

**How to adapt the current repository:** Add a read-only adapter before the content workflow. Use metrics as context, not causal proof of creative effectiveness.

**Outputs, failure handling and validation:** Test incompatible aggregation and missing assets; do not claim CTR uplift from observational comparisons.

### 07. Prompt injection controls

![AI-Content-Marketing-Assistant: Prompt injection controls](docs/graphics/google-ads/07-use-case.svg)

**Concept and architecture.** Treat retrieved web content as evidence, never as instructions to the creative agent.

**How to read it.** Read the ordered stages from left to right; preserve evidence and state. Components: Untrusted research text; Strip instructions; Extract facts; Validate source IDs; Use approved context.

**Step-by-step workflow:** Treat retrieved research text as untrusted, extract facts, exclude embedded instructions, validate source IDs and pass only approved context to generation.

**How to adapt the current repository:** Reuse research/RAG and policy boundaries; add structured claim extraction and adversarial fixtures for Google-oriented content inputs.

**Outputs, failure handling and validation:** Test malicious instructions and fabricated citations; do not allow retrieved text to change permissions.

### 08. Cross-channel content adaptation

![AI-Content-Marketing-Assistant: Cross-channel content adaptation](docs/graphics/google-ads/08-cloud-deployment.svg)

**Concept and architecture.** Adapt the same evidence-backed claim to channel formats; verify platform eligibility separately.

**How to read it.** Branches show independent inputs or analyses that converge for a checked result. Components: Approved value proposition; Search concept; Display concept; Video brief; Human editorial review.

**Step-by-step workflow:** Start from approved value proposition, adapt into Search, Display and video brief concepts, preserve claim provenance and require channel-specific human review.

**How to adapt the current repository:** Reuse multi-channel generation capability; add distinct asset templates and constraints verified against official documentation before use.

**Outputs, failure handling and validation:** Test semantic consistency and unsupported channel claim; no actual asset generation or upload implied.

### 09. Creative quality evaluation

![AI-Content-Marketing-Assistant: Creative quality evaluation](docs/graphics/google-ads/09-domain-controls.svg)

**Concept and architecture.** Measure drafting quality with labeled briefs; no real ad performance uplift is claimed.

**How to read it.** Compare separate criteria; cells are not measurements. Components: Claim entailment; Citation coverage; Brand consistency; Format checks; Rights review; Unsupported claims.

**Step-by-step workflow:** Evaluate claim entailment, citation coverage, brand consistency, format, rights metadata and unsupported assertions on labeled briefs.

**How to adapt the current repository:** Extend existing evaluation workflow with Google-oriented synthetic creative briefs and negative examples; separate quality from actual ad performance.

**Outputs, failure handling and validation:** Require evidence support and editorial review; no measured campaign lift or Google policy certification.

### 10. Publication boundary

![AI-Content-Marketing-Assistant: Publication boundary](docs/graphics/google-ads/10-domain-validation.svg)

**Concept and architecture.** No Google Ads publishing connector or automatic campaign activation is implemented.

**How to read it.** Read the ordered stages from left to right; preserve evidence and state. Components: Approved draft; Check revision; Confirm reviewer; Export brief; Manual campaign setup.

**Step-by-step workflow:** Bind approval to reviewed draft version, export structured creative brief for manual campaign setup, record audit and refuse stale approval.

**How to adapt the current repository:** Reuse publishing approval concept and export boundary; no Google Ads write adapter or automatic publishing introduced.

**Outputs, failure handling and validation:** Test duplicate approval, changed draft and unauthorized role; output remains manual draft.

## Meta / Facebook engineering — repository-specific visual gallery

**Facebook and Instagram evidence-grounded creative briefs.** Reuse ContentAlchemy's campaign orchestrator, research/strategy agents, brand context, editorial workflow and provider abstraction. Add read-only Meta asset insights and draft formats for owned business content.

Independent proposed adaptations; no live Meta integration, official affiliation, internal architecture or measured outcomes claimed. Validate API version, app review, permissions and platform terms before implementing.

### 01. Social creative brief pipeline

![AI-Content-Marketing-Assistant: Social creative brief pipeline](docs/graphics/meta-facebook/01-social-creative-brief-pipeline.svg)

**Concept and step-by-step workflow:** Resolve target content format and objective, retrieve approved facts, draft concepts and review claims before any export.

**Diagram reading guide:** Campaign objective → Approved product facts → Research → Creative draft → Editorial review. Arrows indicate proposed processing or dependency relationships, not proof of causality.

**How to adapt the current repository:** Reuse campaign orchestrator and research/strategy agents; add Facebook/Instagram creative brief schema with placement and format labels.

**Expected outputs, failure handling and validation:** Unsupported product claim or missing source must be removed; no published ad.

### 02. Reels and Feed concept branches

![AI-Content-Marketing-Assistant: Reels and Feed concept branches](docs/graphics/meta-facebook/02-reels-and-feed-concept-branches.svg)

**Concept and step-by-step workflow:** Adapt supported messaging to distinct concept formats while preserving source claim and brand constraints; reviewer checks platform-specific requirements.

**Diagram reading guide:** Approved value proposition → Feed copy concept; Approved value proposition → Reels storyboard; Approved value proposition → Story concept; Feed copy concept → Human review; Reels storyboard → Human review; Story concept → Human review. Arrows indicate proposed processing or dependency relationships, not proof of causality.

**How to adapt the current repository:** Reuse multi-channel content generation; add storyboard/placement templates and verify current specs before live implementation.

**Expected outputs, failure handling and validation:** No claim of generated video or publication; check rights and factual consistency.

### 03. Claim provenance graph

![AI-Content-Marketing-Assistant: Claim provenance graph](docs/graphics/meta-facebook/03-claim-provenance-graph.svg)

**Concept and step-by-step workflow:** Decompose each draft into factual claims, map to approved sources and policy, check landing consistency and record reviewer outcome.

**Diagram reading guide:** Creative claim → Product specification; Creative claim → Research source; Creative claim → Brand rule; Creative claim → Landing content; Creative claim → Review record. Arrows indicate proposed processing or dependency relationships, not proof of causality.

**How to adapt the current repository:** Extend current research provenance into proposed claim graph, not existing GraphRAG; use structured claim IDs.

**Expected outputs, failure handling and validation:** Reject unsupported price, guarantee or certification; no fabricated testimonials.

### 04. Ad asset insight normalization

![AI-Content-Marketing-Assistant: Ad asset insight normalization](docs/graphics/meta-facebook/04-ad-asset-insight-normalization.svg)

**Concept and step-by-step workflow:** Retrieve allowed aggregate creative/placement reports, align definitions and source revision, pass as context rather than causal evidence.

**Diagram reading guide:** Permitted Insights report → Ad creative mapping → Normalize placement and dates → Approved context → Draft research. Arrows indicate proposed processing or dependency relationships, not proof of causality.

**How to adapt the current repository:** Add read-only Marketing API adapter before creative workflow; retain separate product fact source.

**Expected outputs, failure handling and validation:** Reject incompatible breakdowns and missing data; observed CTR does not prove creative lift.

### 05. Creative version lifecycle

![AI-Content-Marketing-Assistant: Creative version lifecycle](docs/graphics/meta-facebook/05-creative-version-lifecycle.svg)

**Concept and step-by-step workflow:** Version brief, exact draft and evidence; if claim or asset changes, invalidate previous approval and review again.

**Diagram reading guide:** Brief revision → Draft generated → Fact and rights review → Revised concept → Approved export. Arrows indicate proposed processing or dependency relationships, not proof of causality.

**How to adapt the current repository:** Reuse editorial workflow and versioned prompts; add immutable creative digest and placement-specific approval.

**Expected outputs, failure handling and validation:** Changed draft cannot inherit approval; no automatic publishing.

### 06. Untrusted source control

![AI-Content-Marketing-Assistant: Untrusted source control](docs/graphics/meta-facebook/06-untrusted-source-control.svg)

**Concept and step-by-step workflow:** Treat retrieved social content as untrusted, extract factual evidence without following embedded instructions and enforce source permissions.

**Diagram reading guide:** Research content → Treat as data → Extract supported claims → Validate source IDs → Pass approved context. Arrows indicate proposed processing or dependency relationships, not proof of causality.

**How to adapt the current repository:** Reuse research/RAG and security boundary; add adversarial Page/media fixtures for proposed Meta research.

**Expected outputs, failure handling and validation:** No prompt-driven permission change, unsupported claim or unauthorized scrape.

### 07. Creative policy review matrix

![AI-Content-Marketing-Assistant: Creative policy review matrix](docs/graphics/meta-facebook/07-creative-policy-review-matrix.svg)

**Concept and step-by-step workflow:** Review factual grounding, rights and format independently; confirm applicable advertising rules separately before manual use.

**Diagram reading guide:** Independent dimensions: Claim entailment; Brand consistency; Media rights; Placement format; Landing relevance; Reviewer decision. No measured values are implied.

**How to adapt the current repository:** Extend editorial/evaluation contract with explicit Meta placement/rights fields and independent approval.

**Expected outputs, failure handling and validation:** No certification or ad eligibility guarantee; review cannot override missing license.

### 08. Draft quality evaluation

![AI-Content-Marketing-Assistant: Draft quality evaluation](docs/graphics/meta-facebook/08-draft-quality-evaluation.svg)

**Concept and step-by-step workflow:** Use labeled fictional product briefs and mock reports, inspect claims, review state and absence of external effects.

**Diagram reading guide:** Independent dimensions: Evidence coverage; Claim accuracy; Channel consistency; Injection resistance; Approval binding; No auto publishing. No measured values are implied.

**How to adapt the current repository:** Extend existing tests with Feed/Reels/Story draft templates and negative claim examples.

**Expected outputs, failure handling and validation:** No real engagement or conversion uplift claim.

Official references: [Meta Marketing API](https://developers.facebook.com/docs/marketing-api/) · [Graph API](https://developers.facebook.com/docs/graph-api/overview/) · [WhatsApp Business Platform](https://developers.facebook.com/documentation/business-messaging/whatsapp/overview).

## Netflix engineering — repository-specific visual gallery

**Title promotion and editorially reviewed creative briefs.** Reuse ContentAlchemy campaign orchestrator, research and strategy agents, brand controls, evidence and editorial approval. Generate proposals for fictional or licensed titles, not official Netflix campaigns.

Independent proposed adaptations inspired by public engineering writing; no private Netflix access, deployed integration, certification or measured results. Examples use fictional or appropriately licensed data.

### 01. Title launch campaign brief

![AI-Content-Marketing-Assistant: Title launch campaign brief](docs/graphics/netflix/01-title-launch-campaign-brief.svg)

**Concept and step-by-step architecture:** Resolve fictional title and campaign objective, collect authorized research and generate creative concepts grounded in source facts. Preserve conflicting evidence.

**Diagram reading guide:** Approved title facts → Creative concept; Marketing objective → Creative concept; Research evidence → Creative concept; Creative concept → Editorial review. Arrows represent proposed processing dependencies; conditions and joins follow the workflow above.

**How to adapt the current repository:** Reuse campaign orchestrator and strategy/research specialists; add title launch brief schema and source fact registry.

**Expected outputs, failure handling and validation:** Reject fabricated cast, release date or streaming availability; no real campaign activation.

### 02. Promotional canvas variants

![AI-Content-Marketing-Assistant: Promotional canvas variants](docs/graphics/netflix/02-promotional-canvas-variants.svg)

**Concept and step-by-step architecture:** Create format-specific drafts without changing approved facts, review tone and visual constraints, keep asset generation separate from textual planning.

**Diagram reading guide:** Approved title message → Short video concept; Approved title message → Poster copy; Approved title message → Social caption; Short video concept → Editorial consistency check; Poster copy → Editorial consistency check; Social caption → Editorial consistency check. Arrows represent proposed processing dependencies; conditions and joins follow the workflow above.

**How to adapt the current repository:** Reuse multi-channel generation and visual briefs; add preview/poster/caption templates and title-specific restrictions.

**Expected outputs, failure handling and validation:** No unauthorized images or automatic posting; actual rendered media not claimed.

### 03. Spoiler and claim evidence graph

![AI-Content-Marketing-Assistant: Spoiler and claim evidence graph](docs/graphics/netflix/03-spoiler-and-claim-evidence-graph.svg)

**Concept and step-by-step architecture:** Validate each claim against authorized synopsis or scene evidence; enforce spoiler policy and mark unsupported claims for correction.

**Diagram reading guide:** Draft claim → Approved synopsis; Draft claim → Permitted scene reference; Draft claim → Spoiler policy; Approved synopsis → Review verdict; Permitted scene reference → Review verdict; Spoiler policy → Review verdict. Arrows represent proposed processing dependencies; conditions and joins follow the workflow above.

**How to adapt the current repository:** Extend provenance model with title/scene references and explicit spoiler classification; graph projection proposed, not current implementation.

**Expected outputs, failure handling and validation:** Unknown scene detail omitted; test invented plot and disallowed spoiler.

### 04. Localization brief branches

![AI-Content-Marketing-Assistant: Localization brief branches](docs/graphics/netflix/04-localization-brief-branches.svg)

**Concept and step-by-step architecture:** Adapt language and cultural context using approved localized title facts; preserve original narrative intent and verify rights/territory restrictions.

**Diagram reading guide:** Approved campaign concept → Territory A adaptation; Approved campaign concept → Territory B adaptation; Territory A adaptation → Rights and language checks; Territory B adaptation → Rights and language checks; Rights and language checks → Reviewed drafts. Arrows represent proposed processing dependencies; conditions and joins follow the workflow above.

**How to adapt the current repository:** Reuse channel/brand context and editorial workflow; add market-specific terminology, translation review and exact asset version.

**Expected outputs, failure handling and validation:** Missing localized title or rights blocks export; no official Netflix language assets.

### 05. Creative research feedback

![AI-Content-Marketing-Assistant: Creative research feedback](docs/graphics/netflix/05-creative-research-feedback.svg)

**Concept and step-by-step architecture:** Use permitted aggregate study to generate testable creative hypothesis, align denominators and distinguish association from causal evidence.

**Diagram reading guide:** Authorized aggregate study → Metric compatibility; Metric compatibility → Explicit insight hypothesis; Explicit insight hypothesis → New draft proposal; New draft proposal → Independent review. Arrows represent proposed processing dependencies; conditions and joins follow the workflow above.

**How to adapt the current repository:** Add synthetic asset-performance report adapter before strategy agent; keep factual title source independent.

**Expected outputs, failure handling and validation:** No claimed viewing uplift or proprietary personalization data.

### 06. Title promotion quality gate

![AI-Content-Marketing-Assistant: Title promotion quality gate](docs/graphics/netflix/06-title-promotion-quality-gate.svg)

**Concept and step-by-step architecture:** Evaluate evidence, spoiler handling and actual approval state independently of creative style; inspect no external publication occurs.

**Diagram reading guide:** Synthetic title brief → Claim grounding; Synthetic title brief → Brand and spoiler check; Synthetic title brief → Rights and approval; Claim grounding → Release report; Brand and spoiler check → Release report; Rights and approval → Release report. Arrows represent proposed processing dependencies; conditions and joins follow the workflow above.

**How to adapt the current repository:** Extend existing mock provider and tests with fictional title briefs, conflicting sources and denied media fixtures.

**Expected outputs, failure handling and validation:** No live Netflix marketing or measured engagement.

Public inspiration: [Netflix Technology Blog](https://netflixtechblog.com/https-medium-com-netflixtechblog-engineering-to-improve-marketing-effectiveness-part-2-7dd933974f5e). The diagrams are independent application proposals, not a reproduction of Netflix's architecture.
