# HyperShift scrum status · 2026-12-08

Reporting window: 2026-12-04 through 2026-12-08 (America/New_York).

## 🦀 Things I've been working on

### CNTRLPLANE-5189 · Update KubeVirt creation docs and add Azure SNO nested virtualization recipe

**JIRA:** CNTRLPLANE-5189
**PR:** https://github.com/openshift/hypershift/pull/10513

- Merged openshift/hypershift #10513 with the KubeVirt creation-guide update and the Azure SNO nested-virtualization recipe plus helper scripts.
- The merge bot merged it on December 7, and CNTRLPLANE-5189 is Closed/Done with fix version openshift-5.2.

<!-- claim:CNTRLPLANE-5189:closed -->

### CNTRLPLANE-5186 · Export HyperShift lifecycle metrics from hypershift-dump-extra

**JIRA:** CNTRLPLANE-5186
**PR:** https://github.com/openshift/release/pull/89861

- Merged openshift/release #89861 so hypershift-dump-extra exports the hypershift_* lifecycle metrics; both rehearsals passed and produced valid metrics.
- The merge bot merged it on December 7, and CNTRLPLANE-5186 is Closed/Done with fix version openshift-5.2.

<!-- claim:CNTRLPLANE-5186:closed -->

### CNTRLPLANE-5188 · Expand HostedCluster and NodePool transition duration metrics

**JIRA:** CNTRLPLANE-5188
**PR:** https://github.com/openshift/hypershift/pull/10507

- Merged openshift/hypershift #10507, which expands the HostedCluster and NodePool transition-duration metrics and histogram buckets.
- The merge bot merged it on December 7; CNTRLPLANE-5188 remains in Review.

<!-- claim:CNTRLPLANE-5188:review -->

### OCPBUGS-153188 · Watch NodeClaims in the Karpenter CSR approver

**JIRA:** OCPBUGS-153188
**PR:** https://github.com/openshift/hypershift/pull/10535

- Merged openshift/hypershift #10535 to watch NodeClaims in the Karpenter CSR approver and added an e2e assertion that kubelet :10250 is ready within 30 seconds.
- The merge bot merged it early on December 8, and OCPBUGS-153188 is MODIFIED.

<!-- claim:OCPBUGS-153188:in_progress -->

### CNTRLPLANE-5063 · Port Azure self-managed performance benchmarks to e2e v2

**JIRA:** CNTRLPLANE-5063
**PR:** https://github.com/openshift/hypershift/pull/10475

- Merged openshift/hypershift #10475, which ports the Azure self-managed performance benchmarks to the e2e v2 framework.
- The merge bot merged it on December 8; CNTRLPLANE-5063 is still To Do in Jira and needs its status reconciled.

<!-- claim:CNTRLPLANE-5063:in_progress -->

### openshift/release#89711 · Add Azure self-managed performance v2 rehearsal jobs

**PR:** https://github.com/openshift/release/pull/89711

- openshift/release #89711 adds the Azure self-managed performance v2 rehearsal jobs; the config checks pass and one 5.0 rehearsal is still pending.
- The PR remains open.

<!-- claim:openshift/release#89711:open -->

### CNTRLPLANE-5133 · Migrate AKS v1 cluster creation checks to ARO HCP v2

**JIRA:** CNTRLPLANE-5133
**PR:** https://github.com/openshift/hypershift/pull/10479
**PR:** https://github.com/openshift/release/pull/89734
**PR:** https://github.com/Azure/ARO-HCP/pull/8354
**PR:** https://github.com/openshift/hypershift/pull/10546

- Advanced the AKS v1 to ARO HCP v2 cluster-creation migration: openshift/hypershift #10479, openshift/release #89734, and Azure/ARO-HCP #8354 remain open drafts.
- Opened openshift/hypershift #10546 with the v2 presubmit testing guide; CNTRLPLANE-5133 remains In Progress.

<!-- claim:CNTRLPLANE-5133:in_progress -->

### openshift/hypershift#10537 · Restore the Dependabot PR title workflow with workflow_run

**PR:** https://github.com/openshift/hypershift/pull/10537

- Opened openshift/hypershift #10537 as a follow-up to CNTRLPLANE-5019; it replaces the broken pull_request_target trigger with a two-stage workflow_run pattern so Dependabot PR titles receive the NO-JIRA prefix again.
- Unit tests and verify pass; tide still needs approval.

<!-- claim:openshift/hypershift#10537:open -->

### OCPBUGS-140851 · Serve CAPI manager metrics over TLS

**JIRA:** OCPBUGS-140851
**PR:** https://github.com/openshift/hypershift/pull/10323

- openshift/hypershift #10323 moves the CAPI manager metrics behind kube-rbac-proxy with TLS, regenerates the fixtures, and adds e2e coverage.
- Images, verify, verify-deps, and e2e-compile pass; OCPBUGS-140851 remains POST.

<!-- claim:OCPBUGS-140851:in_progress -->

### CNTRLPLANE-5206 · Parallelize Azure PrivateLinkService cleanup

**JIRA:** CNTRLPLANE-5206
**PR:** https://github.com/openshift/hypershift/pull/10514

- openshift/hypershift #10514 parallelizes Azure PrivateLinkService cleanup and lowers the LRO poll frequency.
- Unit tests and verify pass; CNTRLPLANE-5206 is in Code Review.

<!-- claim:CNTRLPLANE-5206:review -->

### openshift-eng/ship-help-bot#1530 · Claim a Dependabot repair per head, not per pull request

**PR:** https://github.com/openshift-eng/ship-help-bot/pull/1530

- jupierce merged openshift-eng/ship-help-bot #1530, which claims a Dependabot repair per head instead of per pull request.

<!-- claim:openshift-eng/ship-help-bot#1530:merged -->

### openshift-eng/ship-help-bot#1495 · Put a refused Dependabot decision on the pull request

**PR:** https://github.com/openshift-eng/ship-help-bot/pull/1495

- jupierce merged openshift-eng/ship-help-bot #1495, which puts a refused Dependabot decision on the pull request.

<!-- claim:openshift-eng/ship-help-bot#1495:merged -->

### CNTRLPLANE-3691 · Decouple conditions handling from capi.go

**JIRA:** CNTRLPLANE-3691

- Closed CNTRLPLANE-3691 as Won't Do with a comment explaining why we are not decoupling conditions handling from capi.go.

<!-- claim:CNTRLPLANE-3691:closed -->

## Code Reviews

- [Review: hypershift #10244](https://github.com/openshift/hypershift/pull/10244)
  <!-- claim:openshift/hypershift#10244:open -->
- [Review: hypershift #10505](https://github.com/openshift/hypershift/pull/10505)
  <!-- claim:openshift/hypershift#10505:merged -->
- [Review: hypershift #10522](https://github.com/openshift/hypershift/pull/10522)
  <!-- claim:openshift/hypershift#10522:merged -->
- [Review: hypershift #10531](https://github.com/openshift/hypershift/pull/10531)
  <!-- claim:openshift/hypershift#10531:merged -->
- [Review: hypershift #10532](https://github.com/openshift/hypershift/pull/10532)
  <!-- claim:openshift/hypershift#10532:merged -->
- [Review: release #89766](https://github.com/openshift/release/pull/89766)
  <!-- claim:openshift/release#89766:open -->
- [Review: hypershift #10350](https://github.com/openshift/hypershift/pull/10350)
  <!-- claim:openshift/hypershift#10350:open -->
- [Review: hypershift #10536](https://github.com/openshift/hypershift/pull/10536)
  <!-- claim:openshift/hypershift#10536:closed -->
- [Review: aws-node-termination-handler #21](https://github.com/openshift/aws-node-termination-handler/pull/21)
  <!-- claim:openshift/aws-node-termination-handler#21:merged -->

## ⭐ Things I plan on working on next

- **CNTRLPLANE-5133-next** · Finish the ARO HCP v2 migration and mark openshift/hypershift #10479, openshift/release #89734, Azure/ARO-HCP #8354, and openshift/hypershift #10546 ready for review.
  <!-- claim:CNTRLPLANE-5133-next:planned -->
- **CNTRLPLANE-5063-next** · Get the pending 5.0 rehearsal green and merge openshift/release #89711, then reconcile CNTRLPLANE-5063's Jira status after openshift/hypershift #10475 merged.
  <!-- claim:CNTRLPLANE-5063-next:planned -->
- **CNTRLPLANE-5019-next** · Get approval and tide on openshift/hypershift #10537 so the Dependabot title workflow is restored.
  <!-- claim:CNTRLPLANE-5019-next:planned -->
- **OCPBUGS-140851-next** · Get openshift/hypershift #10323 reviewed and merged for OCPBUGS-140851.
  <!-- claim:OCPBUGS-140851-next:planned -->
- **CNTRLPLANE-5206-next** · Get openshift/hypershift #10514 reviewed and merged for CNTRLPLANE-5206.
  <!-- claim:CNTRLPLANE-5206-next:planned -->

## Sources

- https://github.com/openshift/hypershift/pull/10513 · observed 2026-12-08T14:04:32Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-5189 · observed 2026-12-08T14:04:32Z
- https://github.com/openshift/release/pull/89861 · observed 2026-12-08T14:04:32Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-5186 · observed 2026-12-08T14:04:32Z
- https://github.com/openshift/hypershift/pull/10507 · observed 2026-12-08T14:04:32Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-5188 · observed 2026-12-08T14:04:32Z
- https://github.com/openshift/hypershift/pull/10535 · observed 2026-12-08T14:04:32Z
- https://redhat.atlassian.net/browse/OCPBUGS-153188 · observed 2026-12-08T14:04:32Z
- https://github.com/openshift/hypershift/pull/10475 · observed 2026-12-08T14:04:32Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-5063 · observed 2026-12-08T14:04:32Z
- https://github.com/openshift/release/pull/89711 · observed 2026-12-08T14:04:32Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-5133 · observed 2026-12-08T14:04:32Z
- https://github.com/openshift/hypershift/pull/10479 · observed 2026-12-08T14:04:32Z
- https://github.com/openshift/release/pull/89734 · observed 2026-12-08T14:04:32Z
- https://github.com/Azure/ARO-HCP/pull/8354 · observed 2026-12-08T14:04:32Z
- https://github.com/openshift/hypershift/pull/10546 · observed 2026-12-08T14:04:32Z
- https://github.com/openshift/hypershift/pull/10537 · observed 2026-12-08T14:04:32Z
- https://github.com/openshift/hypershift/pull/10323 · observed 2026-12-08T14:04:32Z
- https://redhat.atlassian.net/browse/OCPBUGS-140851 · observed 2026-12-08T14:04:32Z
- https://github.com/openshift/hypershift/pull/10514 · observed 2026-12-08T14:04:32Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-5206 · observed 2026-12-08T14:04:32Z
- https://github.com/openshift-eng/ship-help-bot/pull/1530 · observed 2026-12-08T14:04:32Z
- https://github.com/openshift-eng/ship-help-bot/pull/1495 · observed 2026-12-08T14:04:32Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-3691 · observed 2026-12-08T14:04:32Z
- https://github.com/openshift/hypershift/pull/10244 · observed 2026-12-08T14:04:32Z
- https://github.com/openshift/hypershift/pull/10505 · observed 2026-12-08T14:04:32Z
- https://github.com/openshift/hypershift/pull/10522 · observed 2026-12-08T14:04:32Z
- https://github.com/openshift/hypershift/pull/10531 · observed 2026-12-08T14:04:32Z
- https://github.com/openshift/hypershift/pull/10532 · observed 2026-12-08T14:04:32Z
- https://github.com/openshift/release/pull/89766 · observed 2026-12-08T14:04:32Z
- https://github.com/openshift/hypershift/pull/10350 · observed 2026-12-08T14:04:32Z
- https://github.com/openshift/hypershift/pull/10536 · observed 2026-12-08T14:04:32Z
- https://github.com/openshift/aws-node-termination-handler/pull/21 · observed 2026-12-08T14:04:32Z
