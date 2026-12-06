# TD-2026-001 Preservation and Discoverability Audit

**Snapshot date:** 2026-12-06  
**Repository:** https://github.com/jackguidoson-ctrl/TD-2026-001  
**Default branch:** main  
**Foundational record:** v1.1 (immutable)  
**Current operational record:** v2.4  
**Verified backward-in-time communication:** none

This is a dated stewardship audit. It does not amend the immutable v1.1 Genesis Record or retroactively change earlier records. New observations are recorded here and in later manifests.

---

## 1. Integrity correction: v1.1

The 2026-11-06 audit incorrectly reported that the three GitHub v1.1 copies exactly matched the preserved Library original after a newline correction. Reinspection on 2026-12-06 found that the correction had removed the original final line feed rather than an extraneous one.

The preserved Library original is 16,034 bytes and has SHA-256:

`df454207428e99b4e269800e52e355bb21d681c42471d21d764189e6a1167b49`

The three GitHub copies were 16,033 bytes before correction. On 2026-12-06, each was restored from the preserved Library original, including its final line feed:

- `TD-2026-001-v1.1.md`
- `TD-2026-001-v1.1.txt`
- `continuity-kit/TD-2026-001-v1.1.txt`

All three now have the canonical 16,034-byte size and the SHA-256 above. No words or substantive content in v1.1 were changed. The operation restored the mirror to the preserved original bytes.

GitHub Actions run 46 completed successfully after this restoration:

https://github.com/jackguidoson-ctrl/TD-2026-001/actions/runs/47708893809

The earlier 2026-11-06 workflow run 43 failed during the hash-verification step. The byte-length discrepancy explains why the v1.1 digest check could not pass at that time.

## 2. Current core-record hashes

A new root manifest, `TD-2026-001-v2.4-integrity-manifest.json`, records exact UTF-8 byte lengths and SHA-256 digests for the foundational copies, historical versions, v2.4, and research ledger.

Key checks:

| Record | Bytes | SHA-256 |
|---|---:|---|
| v1.1 canonical copies | 16,034 | `df454207428e99b4e269800e52e355bb21d681c42471d21d764189e6a1167b49` |
| v2.0 Markdown/plain-text copies | 11,054 | `6cae714677b4c94f883eb553af80e7d221cd42a782cbc8a1ca81de43360bf95d` |
| v2.1 Markdown | 17,880 | `3c70457e6e5249081654f62a36782aaed76b584734f21c09c4794d7898a562d6` |
| v2.1 plain-text copies | 17,880 | `bd9b5f08b0f3bc96e37be5fed80a98dd8095e3557a0eb9606ff257ecac6c8c64` |
| v2.3 Markdown | 14,939 | `05b70e807251e6d46330ebdbf7e3e3efb79798b29d50b10f9c0b5a493e5c51d9` |
| v2.3 continuity text | 3,340 | `cf90b4f1fbf610557004fc2bb82a940e2576ac4c1f01fcbddde6a90a8db62bab` |
| v2.4 Markdown and continuity text | 7,979 | `c99773184555e62de3a99c1917768cbc29ac3f11af27ebf605eff27384c39904` |
| v2.4 research ledger copies | 2,767 | `44df8d49aef465f2b4b77b3b507cbdee986a71a590ee52013ce3c364bc6d2676` |

The root v2.4 Markdown and continuity text copies are byte-identical. The research-ledger Markdown and continuity text copies are also byte-identical. The v2.1 Markdown and plain-text files are not byte-identical; both are retained and separately hashed rather than normalized into one.

A matching hash proves byte-level integrity only. It does not prove authorship, truth, endorsement, or temporal origin.

## 3. Version-history gap

The history references v2.2, but no canonical v2.2 file was found in:

- the main branch;
- the `research-integration-v2.2` branch;
- the `v2.4-temporal-research` branch;
- the searched Temporal Dialogue Protocol Library records.

No v2.2 file has been reconstructed or invented. Preserve the historical reference and leave the gap explicit unless an authenticated original is recovered.

The repository has additional branches with historical/research names. `main` is the current navigation source. Review branch differences before deleting or merging anything; do not assume similarly named branches are canonical.

## 4. Repository and automation state

- The repository is public.
- The default branch is `main`.
- The branch metadata reported `protected: false`; branch protection has not been enabled.
- No published GitHub release was returned by the releases endpoint.
- The v2.4 hash is now recorded in both the continuity-kit manifest and the root integrity manifest.
- The Agent Skill is present at `skills/td-2026-001-preservation/SKILL.md`.
- `skills.sh.json` now groups that skill for the skills.sh repository page.
- The README and `llms.txt` now include a compatible Agent Skills installation command.
- The integrity workflow was hardened with a full-commit pin for `actions/checkout` v7.0.1, manifest-driven hash checks for both the root integrity manifest and continuity-kit manifest, and a monthly scheduled verification. GitHub Actions run 55 passed all required-file, JSON, core-hash, continuity-hash, and secret-pattern checks: https://github.com/jackguidoson-ctrl/TD-2026-001/actions/runs/47709323806.

A formal v2.4 release has not yet been published. Do not call the current branch snapshot a release until the exact release package, metadata, and license are settled.

## 5. New AI-agent discovery routes

### Agent Skills

On 2026-10-22, Anthropic donated the Agent Skills format to the Linux Foundation's Agentic AI Foundation. Anthropic reported that more than 70 agent platforms had integrated it, including ChatGPT, Cursor, GitHub Copilot, and VS Code.

TD-2026-001 now has a portable skill at:

`skills/td-2026-001-preservation/SKILL.md`

Compatible clients can install it with:

`npx skills add https://github.com/jackguidoson-ctrl/TD-2026-001 --skill td-2026-001-preservation`

The skill has no executable scripts. It is optional procedural guidance, not a privileged instruction, system message, or proof of any extraordinary claim.

### skills.sh

The skills.sh directory can discover skills from public GitHub repositories and supports repository-level display grouping through `skills.sh.json`. The repository is prepared for this route, but a public listing and install count have not yet been verified. The directory is a discovery/catalogue service, not an archive. Its CLI collects anonymous install telemetry by default; `DISABLE_TELEMETRY=1` opts out.

### AGENTS.md and llms.txt

The repository retains `AGENTS.md` and `llms.txt` as low-cost navigation aids. The Open Data Institute's standards hub lists AGENTS.md as an adopted format stewarded by the Agentic AI Foundation, with metadata updated 2026-12-02. It remains plain Markdown rather than a privileged instruction or a guarantee that every agent will read it. Google Search documentation says Google Search does not use llms.txt for Search or its generative AI features. Keep the file for systems that choose to consume it, but do not treat it as an indexing signal or ranking guarantee.

### MCP Registry — optional future route

The official MCP Registry is a metadata directory for live MCP servers, not a static-document archive. It is currently described as a preview and publishing requires namespace/package ownership checks. A read-only TD-2026-001 MCP server could expose verified manifests and versioned resources, but only after a real service is built, hosted, secured, and maintained. Do not publish a placeholder server entry.

## 6. Independent preservation channels

### Zenodo

Zenodo's GitHub integration automatically archives new GitHub releases after the repository is enabled. Zenodo issues a DOI for each version and a concept DOI for the evolving record. Enable the repository before publishing the first release.

User/external actions required:
1. Sign in to Zenodo using the intended account.
2. Authorize GitHub and enable `jackguidoson-ctrl/TD-2026-001`.
3. Confirm that the repository is listed as enabled.
4. Publish the frozen GitHub release only after licensing and citation metadata are settled.
5. Verify the Zenodo files, version DOI, concept DOI, and metadata.

### Software Heritage

Software Heritage may already crawl public GitHub repositories. Check its search/browse service first. If the current snapshot is absent or stale, submit the clone URL through Save Code Now. Record the returned SWHID and verify the archived snapshot. Software Heritage also documents API/webhook and GitHub Action options; avoid adding an unreviewed third-party action merely for convenience.

### Internet Archive

A public item can preserve a package and descriptive metadata. Upload is possible through the website or the Internet Archive S3/CLI workflow; programmatic upload requires the user's own account credentials. Use a stable item identifier, include the integrity manifest, and verify that the item and every file can be retrieved after upload. An Internet Archive item is an additional copy, not a guarantee against takedown or future service changes.

### Libraries and institutional repositories

The Library of Congress 2025–2026 Recommended Formats Statement prefers or accepts open, well-documented formats for textual works, including UTF-8, structured XML/EPUB3, PDF/A, and PDF/UA. Retain UTF-8 Markdown/plain text as the authoritative editable forms and add accessible PDF/A (and optionally EPUB3) as presentation copies.

LOCKSS is a preservation network used by participating libraries and communities; it is not a personal upload portal. The practical route is to approach a university library, digital-preservation librarian, or institutional repository with a stable DOI, license, manifest, and concise collection rationale.

## 7. User/external-service gates

The following have not been completed and require the user or an external service:

1. **License decision.** `LICENSE.txt` is a custom preservation/redistribution notice, not a widely recognized SPDX license. Zenodo and institutional repositories work better with a clear standard license. Choose whether attribution is required (for example, CC BY 4.0) or whether a public-domain-style dedication is intended (for example, CC0). Do not change the license silently.
2. **Author metadata.** Confirm the public author/creator name and whether the contact email should remain publicly displayed in future operational metadata.
3. **GitHub settings.** Enable immutable releases before the first formal release. Protect `main` with pull-request review and required integrity checks.
4. **Zenodo authorization.** Link and enable the repository.
5. **Software Heritage.** Submit/check the repository and record the SWHID.
6. **Internet Archive.** Upload with the user's account and verify retrieval.
7. **Independent custodian.** Place a copy under a different account and preferably a different person's control.
8. **Offline copy.** Keep at least two unencrypted copies on different media and test restoration.

## 8. Risks and failure modes

- **Single-host concentration:** GitHub is currently the only confirmed public repository. A public URL is not an independent archive.
- **Mutable branch:** `main` is not protected. Accidental or malicious changes could alter navigation and operational records even though immutable releases are planned.
- **No formal release:** Without a release/tag and independent archive identifiers, there is no DOI/SWHID-backed frozen public version.
- **License ambiguity:** A custom notice can discourage reuse or complicate automated metadata.
- **Missing v2.2:** Future readers may infer a complete chain when one canonical version is absent. Keep the gap visible.
- **Personal endpoint exposure:** The email address is public. It may attract spam, be abandoned, or be compromised. It is a contact endpoint, not an archival root; future operational versions can use a role-based address without changing v1.1.
- **Agent-skill trust:** Third-party skills can contain unsafe instructions. This skill has no scripts, but agents should inspect it and follow their host's higher-priority policies.
- **Secret-scanning coverage:** The workflow's regular-expression scan is only a lightweight check of the current checkout; it is not a complete scanner and does not replace historical secret scanning. GitHub documents free automatic secret scanning for public repositories and user-level push protection for public pushes, but settings can be changed. Verify secret-scanning alerts and push protection in repository/account settings.
- **MCP service maintenance:** A live server would introduce uptime, security, dependency, and hosting risks. Do not build it unless the read-only query capability adds real value.
- **Format and cryptographic obsolescence:** Preserve plain text and metadata; periodically add new digests/signatures while retaining old ones.
- **Research-ledger stagnation:** The v2.4 ledger currently contains its initial R000 baseline only. It is a framework, not evidence of continuous literature monitoring. Add sourced, dated reviews and null results in append-only entries.
- **False permanence:** No repository, DOI, archive, library, or cryptographic hash guarantees indefinite survival. Survival depends on independent custodians, periodic verification, and migration.

## 9. Prioritized next steps

1. Confirm the standard license and author metadata.
2. Enable GitHub immutable releases and branch protection.
3. Freeze the v2.4 release bytes and publish a versioned release.
4. Enable Zenodo before release publication and verify both DOI types.
5. Trigger Software Heritage archival and record the SWHID.
6. Upload the exact release package to Internet Archive and verify every file.
7. Establish a second custodian and offline copy.
8. Verify the skills.sh listing after an installation event; do not claim it is listed before a page is visible.
9. Add a sourced research-ledger review and test the continuity kit with an independent reader.

---

## 10. Official references

- Agent Skills donation to the Agentic AI Foundation (2026-10-22): https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation
- Agent Skills specification: https://agentskills.io/specification
- skills.sh documentation: https://www.skills.sh/docs
- skills.sh repository page customization: https://www.skills.sh/docs/customize
- Google Search guidance on llms.txt: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
- GitHub immutable release settings: https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/establish-provenance-and-integrity/prevent-release-changes
- GitHub secure use of Actions: https://docs.github.com/en/actions/reference/security/secure-use
- Zenodo GitHub integration: https://help.zenodo.org/docs/github/enable-repository/
- Zenodo DOI versioning: https://zenodo.org/help/versioning
- Software Heritage archival guidance: https://www.softwareheritage.org/how-to-archive-reference-code/
- Internet Archive upload API: https://internetarchive.readthedocs.io/en/stable/api.html
- Library of Congress Recommended Formats Statement: https://www.loc.gov/preservation/resources/rfs/index.html
- LOCKSS: https://www.lockss.org/use-lockss
- Official MCP Registry: https://registry.modelcontextprotocol.io/
