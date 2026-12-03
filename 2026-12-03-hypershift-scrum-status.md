# HyperShift scrum status · 2026-12-03

Reporting window: 2026-12-01 through 2026-12-03 (America/New_York).

## 🦀 Things I've been working on

### RITS · RITS


- I'm on RITS.

<!-- claim:RITS:in_progress -->

### metrics-dashboard · Metrics dashboard prototype


- I'm also prototyping a metrics dashboard.

<!-- claim:metrics-dashboard:in_progress -->

### CNTRLPLANE-5168 · Prevent recurring Azure role-assignment leaks in HyperShift AKS e2e

**JIRA:** CNTRLPLANE-5168
**PR:** https://github.com/openshift/release/pull/89723

- Root-caused the AKS role-assignment leak as teardown silently skipping the shared-scope Key Vault grant, and fixed it in openshift/release #89723 by recording the assignment and deleting it by ID during deprovision.
- The merge bot merged the PR on December 2 after I verified the rehearsal against the logs and Azure rather than the green checks; CNTRLPLANE-5168 is Closed/Done with fix version openshift-5.2.

<!-- claim:CNTRLPLANE-5168:closed -->

### CNTRLPLANE-5083 · Konflux hotfix branches build with the common operator pipeline

**PR:** https://github.com/openshift/hypershift/pull/10497
**PR:** https://github.com/openshift/hypershift/pull/10496
**PR:** https://github.com/openshift/hypershift/pull/10495
**PR:** https://github.com/openshift/hypershift/pull/10494
**PR:** https://github.com/openshift/hypershift/pull/10498

- The four Konflux hotfix PRs (#10497, #10496, #10495 and #10494) merged on December 2, so the cert_hotfix and CPO hotfix branches now build with the common operator pipeline.
- The merge bot also merged #10498, which stops Dependabot from proposing Kubernetes and CAPI bumps.

<!-- claim:CNTRLPLANE-5083:merged -->

### CNTRLPLANE-5170 · Add guest Private Endpoint subnet fields to HostedCluster

**JIRA:** CNTRLPLANE-5170
**PR:** https://github.com/openshift/hypershift/pull/10477

- Addressed the review feedback and pushed the refreshed API, regenerated artifacts and aggregated-reference changes to openshift/hypershift #10477; the newest revision is 73d95b3a from 8:00 a.m. Eastern today.
- The PR is open with ci/prow/verify and tide still pending.

<!-- claim:CNTRLPLANE-5170:review -->

### CNTRLPLANE-5063 · Port Azure self-managed performance benchmarks to e2e v2

**JIRA:** CNTRLPLANE-5063
**PR:** https://github.com/openshift/hypershift/pull/10475
**PR:** https://github.com/openshift/release/pull/89711

- Pushed the Azure v2 scaling jobs and NodePool-scaling benchmarks to openshift/hypershift #10475 and the draft rehearsal jobs to openshift/release #89711 on December 3.
- #10475 is open with unit and verify green, ci/prow/images failing on the newest revision ef5a0df4, and tide pending.

<!-- claim:CNTRLPLANE-5063:in_progress -->

### CNTRLPLANE-5133 · Migrate AKS v1 cluster creation checks to ARO HCP v2

**JIRA:** CNTRLPLANE-5133
**PR:** https://github.com/openshift/hypershift/pull/10479
**PR:** https://github.com/openshift/release/pull/89734
**PR:** https://github.com/Azure/ARO-HCP/pull/8354

- Addressed the CodeRabbit and Copilot comments on the cluster-creation migration; openshift/hypershift #10479, openshift/release #89734 and Azure/ARO-HCP #8354 remain open drafts for CNTRLPLANE-5133.

<!-- claim:CNTRLPLANE-5133:in_progress -->

### CNTRLPLANE-3380 · Add rebasebot periodic for openshift/aws-node-termination-handler

**JIRA:** CNTRLPLANE-3380
**PR:** https://github.com/openshift/release/pull/88782

- The merge bot merged openshift/release #88782 on December 1 after the Tuesday report, so the rebasebot periodic for aws-node-termination-handler is live; CNTRLPLANE-3380 remains In Progress.

<!-- claim:CNTRLPLANE-3380:in_progress -->

### OCPBUGS-145181 · CVE-2026-78661: golang.org/x/net/html denial of service

**JIRA:** OCPBUGS-145181

- Retargeted from openshift-5.1 to 5.2 and closed as Done with fix version 5.2.0 on December 2.

<!-- claim:OCPBUGS-145181:closed -->

### OCPBUGS-143853 · CVE-2026-78660: net/http HTTP/2 response smuggling

**JIRA:** OCPBUGS-143853

- Retargeted from openshift-5.1 to 5.2 and closed as Done with fix version 5.2.0 on December 2.

<!-- claim:OCPBUGS-143853:closed -->

### TRT-3130 · Expired Azure service-principal certificate blocked HyperShift AKS CI

**JIRA:** TRT-3130

- Closed as Done on December 1 after replacing the expired Azure service-principal certificate that blocked HyperShift AKS CI in 4.23 and 5.1.

<!-- claim:TRT-3130:closed -->

### CNTRLPLANE-4444 · Include ServiceAccounts in hypershift dump output

**JIRA:** CNTRLPLANE-4444

- Closed as Done with fix version openshift-5.2 on December 3.

<!-- claim:CNTRLPLANE-4444:closed -->

### CNTRLPLANE-4100 · Extract contrib packages into their own repos

**JIRA:** CNTRLPLANE-4100

- Started the contrib extraction work: the automated readiness checks now pass for CNTRLPLANE-4100, CNTRLPLANE-4101 and CNTRLPLANE-4104, the descriptions were auto-fixed, and all three are In Progress with me assigned.

<!-- claim:CNTRLPLANE-4100:in_progress -->

## Code Reviews

- [Review: hypershift #10433](https://github.com/openshift/hypershift/pull/10433)
  <!-- claim:openshift/hypershift#10433:open -->
- [Review: hypershift #10483](https://github.com/openshift/hypershift/pull/10483)
  <!-- claim:openshift/hypershift#10483:merged -->
- [Review: hypershift #10500](https://github.com/openshift/hypershift/pull/10500)
  <!-- claim:openshift/hypershift#10500:merged -->
- [Review: ship-help-bot #1481](https://github.com/openshift-eng/ship-help-bot/pull/1481)
  <!-- claim:openshift-eng/ship-help-bot#1481:open -->
- [Review: hypershift #10352](https://github.com/openshift/hypershift/pull/10352)
  <!-- claim:openshift/hypershift#10352:closed -->
- [Review: hypershift #10374](https://github.com/openshift/hypershift/pull/10374)
  <!-- claim:openshift/hypershift#10374:merged -->
- [Review: hypershift #10450](https://github.com/openshift/hypershift/pull/10450)
  <!-- claim:openshift/hypershift#10450:open -->
- [Review: hypershift #10456](https://github.com/openshift/hypershift/pull/10456)
  <!-- claim:openshift/hypershift#10456:open -->
- [Review: ai-helpers #871](https://github.com/openshift-eng/ai-helpers/pull/871)
  <!-- claim:openshift-eng/ai-helpers#871:merged -->
- [Review: release #89569](https://github.com/openshift/release/pull/89569)
  <!-- claim:openshift/release#89569:merged -->
- [Review: release #87085](https://github.com/openshift/release/pull/87085)
  <!-- claim:openshift/release#87085:open -->
- [Review: bryan-cox/hypershift #422](https://github.com/bryan-cox/hypershift/pull/422)
  <!-- claim:bryan-cox/hypershift#422:closed -->

## ⭐ Things I plan on working on next

- **openshift/hypershift#10477** · Get openshift/hypershift #10477 reviewed and merged; ci/prow/verify and tide are the remaining blockers.
  <!-- claim:openshift/hypershift#10477:planned -->
- **openshift/hypershift#10475** · Get ci/prow/images green on openshift/hypershift #10475, then review and merge the Azure performance v2 work with openshift/release #89711.
  <!-- claim:openshift/hypershift#10475:planned -->
- **openshift/hypershift#10479** · Finish the AKS v1 to ARO HCP v2 cluster-creation migration and mark #10479, #89734 and #8354 ready for review.
  <!-- claim:openshift/hypershift#10479:planned -->
- **CNTRLPLANE-4101** · Start the contrib extractions now that CNTRLPLANE-4100, CNTRLPLANE-4101 and CNTRLPLANE-4104 have passed readiness.
  <!-- claim:CNTRLPLANE-4101:planned -->
- **openshift/release#88782** · Continue the remaining team-owned repo rebasebot work under CNTRLPLANE-3380.
  <!-- claim:openshift/release#88782:planned -->

## Sources

- file:///Users/brcox/bryan-cox/chief-of-staff/state/scrum/2026-12-03/user-input.md · observed 2026-12-03T09:59:20-05:00
- https://github.com/openshift/release/pull/89723 · observed 2026-12-03T14:04:23Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-5168 · observed 2026-12-03T14:04:23Z
- https://github.com/openshift/hypershift/pull/10497 · observed 2026-12-03T14:04:23Z
- https://github.com/openshift/hypershift/pull/10496 · observed 2026-12-03T14:04:23Z
- https://github.com/openshift/hypershift/pull/10495 · observed 2026-12-03T14:04:23Z
- https://github.com/openshift/hypershift/pull/10494 · observed 2026-12-03T14:04:23Z
- https://github.com/openshift/hypershift/pull/10498 · observed 2026-12-03T14:04:23Z
- https://github.com/openshift/hypershift/pull/10477 · observed 2026-12-03T14:04:23Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-5170 · observed 2026-12-03T14:04:23Z
- https://github.com/openshift/hypershift/pull/10475 · observed 2026-12-03T14:04:23Z
- https://github.com/openshift/release/pull/89711 · observed 2026-12-03T14:04:23Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-5063 · observed 2026-12-03T14:04:23Z
- https://github.com/openshift/hypershift/pull/10479 · observed 2026-12-03T14:04:23Z
- https://github.com/openshift/release/pull/89734 · observed 2026-12-03T14:04:23Z
- https://github.com/Azure/ARO-HCP/pull/8354 · observed 2026-12-03T14:04:23Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-5133 · observed 2026-12-03T14:04:23Z
- https://github.com/openshift/release/pull/88782 · observed 2026-12-03T14:04:23Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-3380 · observed 2026-12-03T14:04:23Z
- https://redhat.atlassian.net/browse/OCPBUGS-145181 · observed 2026-12-03T14:04:23Z
- https://redhat.atlassian.net/browse/OCPBUGS-143853 · observed 2026-12-03T14:04:23Z
- https://redhat.atlassian.net/browse/TRT-3130 · observed 2026-12-03T14:04:23Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-4444 · observed 2026-12-03T14:04:23Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-4100 · observed 2026-12-03T14:04:23Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-4101 · observed 2026-12-03T14:04:23Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-4104 · observed 2026-12-03T14:04:23Z
- https://github.com/openshift/hypershift/pull/10433 · observed 2026-12-03T14:04:23Z
- https://github.com/openshift/hypershift/pull/10483 · observed 2026-12-03T14:04:23Z
- https://github.com/openshift/hypershift/pull/10500 · observed 2026-12-03T14:04:23Z
- https://github.com/openshift-eng/ship-help-bot/pull/1481 · observed 2026-12-03T14:04:23Z
- https://github.com/openshift/hypershift/pull/10352 · observed 2026-12-03T14:04:23Z
- https://github.com/openshift/hypershift/pull/10374 · observed 2026-12-03T14:04:23Z
- https://github.com/openshift/hypershift/pull/10450 · observed 2026-12-03T14:04:23Z
- https://github.com/openshift/hypershift/pull/10456 · observed 2026-12-03T14:04:23Z
- https://github.com/openshift-eng/ai-helpers/pull/871 · observed 2026-12-03T14:04:23Z
- https://github.com/openshift/release/pull/89569 · observed 2026-12-03T14:04:23Z
- https://github.com/openshift/release/pull/87085 · observed 2026-12-03T14:04:23Z
- https://github.com/bryan-cox/hypershift/pull/422 · observed 2026-12-03T14:04:23Z
