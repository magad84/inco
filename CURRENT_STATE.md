# INCO Current State

## Current production checkpoint — 2026-12-23

- **Actual:** owner-authorized production deployment via isolated Hostinger static Nginx gateway/Caddy. Public routes: `https://moustafagad.com/inco/` and `https://moustafagad.com/ar/inco/`.
- **Actual:** owner preview confirmed bilingual pages and tested functionality; retired GPT link returned 404 and its section was removed from both pages on owner approval. No engine or knowledge pack changes were made in this cutover.
- **Evidence:** terminal deployment reported success; served HTML matched staged files, JS/CSS and knowledge assets returned successfully, MG home/CAP/robots/sitemap stayed unchanged, both sitemap entries present. Legacy redirects configured; independent external status checks not performed.
- **Recovery:** exact exported production bundle is recorded in `releases/production-20261223/` (22 files); archive SHA-256 `88767bdeeeac724374bf2e025b250ea20fe32f569ab9a5fab9ced4764b9cacf4`. Keep the runtime intact. The older source/UAT build is not established as byte-equivalent; provenance and reproducibility remain open.
- **Legal:** English/Arabic parent Terms and Privacy links reachable at deployment preflight; no final INCO legal or hosting-log/analytics sign-off inferred. Figma parity not independently verified.
- **Next:** reconcile source/build pipeline against the snapshot, then verify external legacy redirects and MG discovery links. No replacement GPT/plugin, new customer data flows or changed product scope approved.

The August state below is retained as historical evidence; this checkpoint supersedes its old domain, deployment status and GPT link availability statements.

**Date:** 2026-08-16  
**Phase:** PUBLIC REPOSITORY READINESS COMPLETE / V1.1 DESIGN INTEGRATION POLISH OWNER APPROVED / PRODUCTION DEPLOYMENT STILL SEPARATE  
**Product Owner:** Mostafa Gad  
**Repository:** `magad84/inco`

This file records current status only. Stable product requirements live in `PROJECT_CONTEXT.md`.

---

# 1. Public Repository Readiness

- `DONE` Public repository presentation reviewed under Issue #17.
- `DONE` Public licensing statements reconciled to Apache License 2.0 across `README.md`, `LICENSE`, `NOTICE`, and `CONTRIBUTING.md`.
- `DONE` README made business-first and aligned with the approved Founder / Product Owner / Domain and Governance positioning.
- `DONE` Approved V1 public runtime clearly identified as the governed static browser build under MostafaGad.net.
- `DONE` Node.js, Docker, compose, UAT server, and environment-template assets classified as development/test tooling rather than the approved V1 production runtime.
- `DONE` `.env.example` remains a secret-free development/demo template and contains no committed credential value.
- `DONE` Terms and Privacy material remains explicitly classified as draft pending unresolved owner/legal/hosting items.
- `DONE` Public/private/protected knowledge boundaries remain explicit.
- `READY FOR PUBLIC PROFILE PROMOTION` Repository-level public presentation is suitable for GitHub profile promotion after the readiness PR is merged and `main` is re-verified.

This readiness classification applies to the public GitHub repository and profile presentation. It does not declare production deployment live.

---

# 2. Approved Product and Design State

- `APPROVED` V1 product positioning, scope, free-service model, controlled states, safety/privacy boundaries, MyGPT role, SEO/GEO direction, canonical routes, and MostafaGad.net brand relationship.
- `APPROVED` Four bilingual Figma visual baselines and logo governance.
- `APPROVED` EN route `/inco/` and AR route `/ar/inco/` with self-canonicals and reciprocal hreflang.
- `APPROVED` `/products/inco/` and `/ar/products/inco/` are redirect-only if they exist; product hubs remain discovery pages.
- `APPROVED` MyGPT operating boundary.
- `OWNER APPROVED 2026-08-16` V1.1 integration polish described below.
- `NOT LIVE` Public production deployment is not declared complete by this review.

## Figma

File: `https://www.figma.com/design/ukiYrUNG1zs38GMS3edxJ2`

Current Owner-approved screens:

1. EN Desktop, node `2:2` — **V1.1 / parent return + footer navigation + no feedback**.
2. EN Mobile, node `2:150` — **V1.1 / parent return + footer navigation + no feedback**.
3. AR Desktop RTL, node `40:2` — **V1.1 / parent return + footer navigation + no feedback**.
4. AR Mobile RTL, node `45:2` — **V1.1 / parent return + footer navigation + no feedback**.

Approved logo master: node `31:12`.

## V1.1 Owner-approved visual / UX changes

1. **Parent ecosystem return**
   - Add a clear footer route back to `MostafaGad.net / Products`.
   - Preserve INCO's independent visual identity; do not replace the INCO header with the parent website header.

2. **Footer navigation**
   - Add visible labels for `Privacy`, `Terms`, `Sources`, and `Methodology` in EN and genuine Arabic counterparts in AR.
   - Legal wording and final legal destinations remain governed by the later Legal pass; do not invent legal copy or wire dead/unapproved destinations.

3. **Feedback block removed from V1**
   - The earlier feedback UI with `Very useful` / `Needs development` is removed from the V1 visual baseline because V1 has no approved real feedback persistence mechanism.
   - Codex must not render buttons that imply feedback was stored when it is not actually submitted/persisted.
   - A future privacy-safe feedback mechanism may be added only through a later explicit product decision.

4. **Approval annotations are not product UI**
   - Figma approval-baseline badges were hidden from the actual product screens and must not be implemented in production UI.

---

# 3. Runtime Boundary

## Approved V1 public runtime

The approved public deployment model is the governed static browser release under MostafaGad.net. Public runtime does not require Node.js, Docker, a database, Redis, Qdrant, or an AI provider.

The browser UI must continue to respect the approved privacy boundary: no intentional shipment-case persistence or transmission merely to provide the deterministic result.

## Retained development/test tooling

The repository retains:

- `Dockerfile` for Node-based UAT/development execution;
- `docker-compose.prod.yml` as a historical filename used for development/test container orchestration, now explicitly labeled as not being the approved V1 public production model;
- `.env.example` as a secret-free development/demo template;
- internal build/test utilities required to generate and validate the governed static public artifact.

Useful tooling was retained rather than deleted merely for presentation cleanup.

---

# 4. Codex implementation instructions from V1.1 approval

When INCO reaches its authorized implementation/release position, Codex must:

1. preserve canonical EN `/inco/` and AR `/ar/inco/` routes;
2. implement the parent return link to `/products/`;
3. preserve the INCO product header/identity rather than injecting the full parent-site header;
4. omit the removed Feedback block in V1;
5. not create fake/no-op feedback actions;
6. add Footer navigation for Privacy / Terms / Sources / Methodology only with authoritative destinations or approved internal anchors; no dead links and no invented legal content;
7. preserve self-canonical + reciprocal hreflang behavior for genuine EN/AR counterparts;
8. preserve static browser/runtime privacy boundaries and deterministic rules-first result behavior;
9. keep MyGPT conversational assistance subordinate to the deterministic result and never auto-transfer shipment data;
10. run visual parity QA against all four V1.1 Figma frames before release.

These instructions do not authorize production deployment by themselves.

---

# 5. Validation Evidence

The public-readiness change set and V1.1 design-state documentation do not by themselves claim a new build, test, or production deployment result.

Previously verified repository evidence reviewed during the 2026-08-10 public-readiness pass:

- `CodeQL` scheduled run on then-current pre-readiness `main` commit `a03700a4063a4405b11b597c2602e0300c64389a`: `SUCCESS` on 2026-08-10.
- `Domain Core` workflow on Dependabot PR #20: `SUCCESS` on 2026-08-10.
- The `Domain Core` workflow executes repository-defined `npm run check`, generates the static bundle, verifies required public artifact files, and scans the generated artifact for forbidden internal/private/licensed/credential markers.

No test, build, security, or deployment result is claimed for a run that did not execute.

---

# 6. Licensing

- `APPROVED / CURRENT` Public core license: Apache License, Version 2.0.
- `LICENSE`, `NOTICE`, `README.md`, and `CONTRIBUTING.md` are aligned to that state.
- Protected/licensed source material, customer data, credentials, private rule packs, confidential operational knowledge, visual identity, and name/trademark rights remain outside any broader implication of public visibility and are governed by the actual license/notices and repository boundaries.

---

# 7. Legal and Privacy Status

Current legal/privacy files remain launch-review drafts.

## OWNER / LEGAL DECISION REQUIRED

- Governing law.
- Jurisdiction and dispute wording.
- Final limitation-of-liability language.
- Final public destinations/wording for INCO Privacy and Terms links where not already conclusively governed.

## TECHNICAL / HOSTING VALIDATION REQUIRED

- Actual Neom Cloud / parent-site request logging.
- Technical-log purposes, access, retention, and deletion.
- Whether the parent site or hosting layer injects analytics, trackers, scripts, cookies, or headers into INCO routes.

These items do not change the repository's suitability as a truthful public proof of work, but they remain blockers to any unsupported legal or live-production claim.

---

# 8. Production and Integration Items Still Separate

- Live deployment of `/inco/` and `/ar/inco/`.
- Live route, canonical, redirect, hreflang, sitemap, and internal-link verification.
- Final live Figma-to-code V1.1 visual parity verification.
- Final hosting/logging/analytics facts.
- Final public Terms and Privacy publication after required decisions.

None of these are implied by GitHub profile promotion or Figma approval.

---

# 9. Public Profile Positioning

Approved GitHub positioning:

- Founder and Product Owner: Mostafa Gad.
- Domain Architect and Business-Rules Owner.
- Knowledge and Source-Governance Lead.
- Technology is a management, transformation, and execution enabler.
- The repository does not position Mostafa Gad as a software developer or AI engineer.

---

# 10. Current Decision

**Figma V1.1 integration polish:** `OWNER APPROVED`.

**Repository public-readiness classification:** `READY FOR PUBLIC PROFILE PROMOTION` after applicable readiness conditions are satisfied.

**Production-live classification:** `NOT DECLARED LIVE`.

The next implementation/release action must follow the governing execution queue and release gates; this document does not bypass them.
