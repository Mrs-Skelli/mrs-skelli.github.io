---
title: "My ARTEX Archive Journal Report Is Public (CVE-2026-151920)"
seoTitle: "CVE-2026-151920: My ARTEX Archive Journal Report"
date: 2026-12-18
draft: false
description: "The ARTEX archive journal file-write report I submitted is now public. Here is what was confirmed, how the other two reports ended, and what changed in the latest release."
summary: "One published ARTEX advisory, two duplicate reports, and a check of the fixes in v0.7.2."
technologies: ["artex", "go"]
vulnerabilities: ["path-traversal", "arbitrary-file-write"]
---

I reported three ARTEX issues in late November. The [archive staging journal report](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-fqvh-fxhq-4wxf) is now a published maintainer advisory, and [CVE-2026-151920](https://osv.dev/vulnerability/CVE-2026-151920) references it. The other two reports were closed as duplicates of advisories from other researchers. That is the honest shape of this disclosure, and I'm glad the issues are fixed.

## The archive journal finding

In ARTEX v0.7.0, a caller with access to the workspace file API could place a crafted archive staging journal where the root server would later read it. When an archive operation failed, rollback trusted a path from that journal. In my isolated Docker test, that let the server place an attacker-controlled file at a root-owned path outside the workspace. I observed the file write; I did not demonstrate code execution.

The maintainer [published the report](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-fqvh-fxhq-4wxf) on 1 December and lists **v0.7.1** as the patched version. The affected range in the advisory is **v0.7.0 and earlier**. The later [CVE record](https://osv.dev/vulnerability/CVE-2026-151920) was issued by VulnCheck and links back to that advisory.

## The other two reports

My [chat-upload symlink report](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-7h5v-9785-fwrv) was closed as a duplicate of [GHSA-r7q2-923j-j8wr](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-r7q2-923j-j8wr), which credits another reporter and is associated with CVE-2026-138590. My [custom command template report](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-q632-cg3x-294w) was closed as a duplicate of [GHSA-fcx3-hv8m-jq46](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-fcx3-hv8m-jq46), which also credits another reporter and is associated with CVE-2026-151919.

Both duplicates are real fixes. They are not additional CVEs that I can claim as my discoveries.

## Do these bugs still affect the latest ARTEX?

As of 18 December, the latest ARTEX release is [v0.7.2](https://github.com/BaaRai/ARTEX/releases/tag/v0.7.2). I checked its source and ran the project's focused regression tests for all three paths. They passed: the upload path rejects a symlinked uploads directory, template rendering does not rescan inserted parameter values, and the archive journal rejects hostile paths before rollback. The same protections are present in the current `main` source I reviewed.

That supports the maintainer's **v0.7.1 fixed** designation for these specific issues. It is not a claim that every possible variant or ARTEX feature has been tested. If you run v0.7.0 or earlier, update to the latest release and review the [maintainer's advisories](https://github.com/BaaRai/ARTEX/security/advisories).
