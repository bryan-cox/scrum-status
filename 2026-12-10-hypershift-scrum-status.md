# HyperShift scrum status · 2026-12-10

Reporting window: 2026-12-08 through 2026-12-10 (America/New_York).

## 🦀 Things I've been working on

### CNTRLPLANE-5019 · Prefix HyperShift Dependabot PR titles with NO-JIRA while preserving conventional commits

**JIRA:** CNTRLPLANE-5019
**PR:** https://github.com/openshift/hypershift/pull/10537

- Merged openshift/hypershift #10537, which prefixes Dependabot pull request titles with NO-JIRA through a workflow_run step and documents the new flow beside it.
- The merge bot merged it on December 9; CNTRLPLANE-5019 is Closed/Done with fix version openshift-5.2, and every required check was green at the merged head.

<!-- claim:CNTRLPLANE-5019:closed -->

### CNTRLPLANE-5063 · Convert the Azure self-managed performance test to the HyperShift e2e v2 framework

**JIRA:** CNTRLPLANE-5063
**PR:** https://github.com/openshift/release/pull/89711

- Merged openshift/release #89711 with the Azure self-managed performance v2 rehearsal jobs, giving the ported benchmarks their own rehearsal coverage.
- The merge bot merged it on December 8; CNTRLPLANE-5063 is Closed/Done with fix version openshift-5.2.

<!-- claim:CNTRLPLANE-5063:closed -->

### openshift/hypershift#10558 · Group KubeVirt and cluster-api modules in one Dependabot dependency group

**PR:** https://github.com/openshift/hypershift/pull/10558

- Merged openshift/hypershift #10558, which adds a capi-provider-dependencies group covering kubevirt.io, github.com/kubevirt, and the openshift cluster-api modules ahead of the generic github* groups.
- The merge bot merged it on December 9 with every required check green.

<!-- claim:openshift/hypershift#10558:merged -->

### openshift-eng/ship-help-bot#1548 · Teach ship-help-bot to treat KubeVirt updates as cluster-api provider changes

**PR:** https://github.com/openshift-eng/ship-help-bot/pull/1548
**PR:** https://github.com/openshift-eng/ship-help-bot/pull/1547

- Opened openshift-eng/ship-help-bot #1548 to treat KubeVirt updates as cluster-api provider changes when deciding whether Dependabot needs human review.
- Once the narrower grouping fix landed in openshift/hypershift #10558, I closed #1548 unmerged; its predecessor #1547 had already been closed the same day in favor of #1548.

<!-- claim:openshift-eng/ship-help-bot#1548:closed -->

### CNTRLPLANE-5133 · Migrate AKS v1 cluster creation checks to ARO HCP v2

**JIRA:** CNTRLPLANE-5133
**PR:** https://github.com/openshift/hypershift/pull/10479
**PR:** https://github.com/openshift/release/pull/89734
**PR:** https://github.com/openshift/hypershift/pull/10546
**PR:** https://github.com/Azure/ARO-HCP/pull/8354

- openshift/hypershift #10479 now has every check green, including the ARO HCP presubmit and both e2e-v2 jobs; tide is the only remaining gate.
- openshift/release #89734 and openshift/hypershift #10546 are still drafts, and Azure/ARO-HCP #8354 remains a draft as well.
- CNTRLPLANE-5133 is In Progress.

<!-- claim:CNTRLPLANE-5133:in_progress -->

### CNTRLPLANE-5206 · Parallelize Azure PrivateLinkService cleanup and lower LRO poll frequency

**JIRA:** CNTRLPLANE-5206
**PR:** https://github.com/openshift/hypershift/pull/10514

- Addressed the requested changes on openshift/hypershift #10514 by coordinating DNS zone cleanup and adding a shared helper that lowers the Azure LRO poll frequency.
- The latest push is working through CI, with the images job still in progress.
- CNTRLPLANE-5206 is in Code Review.

<!-- claim:CNTRLPLANE-5206:review -->

### OCPBUGS-140851 · Serve cluster-api manager metrics over TLS through kube-rbac-proxy

**JIRA:** OCPBUGS-140851
**PR:** https://github.com/openshift/hypershift/pull/10323

- openshift/hypershift #10323 now passes the e2e-v2 AWS and AWS metrics jobs plus every other required check; tide is pending.
- OCPBUGS-140851 is in POST.

<!-- claim:OCPBUGS-140851:in_progress -->

### OCPBUGS-153530 · Retry deferred control-plane identity health checks every 30 seconds

**JIRA:** OCPBUGS-153530
**PR:** https://github.com/openshift/hypershift/pull/10550

- Opened openshift/hypershift #10550, which retries deferred identity health checks every 30 seconds instead of leaving the updater asleep for five minutes.
- Every required check passes and only tide is pending.
- OCPBUGS-153530 is in POST.

<!-- claim:OCPBUGS-153530:in_progress -->

### OCPBUGS-153535 · Avoid the five-minute bootstrap stall on an RBAC race and a missing Prometheus

**JIRA:** OCPBUGS-153535
**PR:** https://github.com/openshift/cluster-monitoring-operator/pull/3198

- Opened openshift/cluster-monitoring-operator #3198, which moves ClusterMonitoringOperatorDeps into the first task group and stops the ValidatePrometheus poll when the resource is NotFound.
- Unit, lint, and generate checks pass; the versions job is failing and the e2e jobs are still running.
- OCPBUGS-153535 is in POST with a 5.1.0 backport target.

<!-- claim:OCPBUGS-153535:in_progress -->

### openshift/hypershift#10551 · Provision worker nodes in parallel with control plane startup

**PR:** https://github.com/openshift/hypershift/pull/10551

- openshift/hypershift #10551 is a draft that decouples NodePool provisioning from KAS readiness and adds pre-pull image init containers, offline token minting, and faster health checks.
- The e2e jobs are still running; CNTRLPLANE-5242 is still To Do and unassigned, so the ticket status needs reconciling.

<!-- claim:openshift/hypershift#10551:open -->

### openshift/hypershift#10552 · Mint per-node kubelet certificates via cryptographic node attestation

**PR:** https://github.com/openshift/hypershift/pull/10552

- openshift/hypershift #10552 is a draft that adds cryptographic node attestation to the ignition server and gates it behind the NodeAttestation feature gate.
- Every required check passes and only tide is pending; CNTRLPLANE-5243 is still To Do and needs its status reconciled.

<!-- claim:openshift/hypershift#10552:open -->

### OCPBUGS-149245 · Triage the Private Azure Key Vault KMS validation backports


- Moved the Private Azure Key Vault KMS validation backports into their release tracks: OCPBUGS-149245 is Verified on 5.1, OCPBUGS-149246 is in POST on 5.0, and OCPBUGS-149247, OCPBUGS-149248, and OCPBUGS-149249 are assigned for 4.22, 4.21, and 4.20.
- All five backports carry a 5.1.0 fix version.

<!-- claim:OCPBUGS-149245:in_progress -->

### OCPBUGS-152244 · MachineSet selector hotfix backports reach Verified


- The MachineSet selector hotfix backports OCPBUGS-152244 on 5.1, OCPBUGS-152245 on 5.0, and OCPBUGS-152246 on 4.22 all moved MODIFIED to Verified on December 9.

<!-- claim:OCPBUGS-152244:closed -->

## Code Reviews

- [[release-5.0] Validate private Azure Key Vaults for OCPBUGS-149246](https://github.com/openshift/hypershift/pull/10469)
  <!-- claim:openshift/hypershift#10469:open -->
- [[release-4.22] Validate private Azure Key Vaults for OCPBUGS-149247](https://github.com/openshift/hypershift/pull/10470)
  <!-- claim:openshift/hypershift#10470:open -->
- [Add Azure Government Top Secret (IL7) as a valid cloud environment](https://github.com/kubernetes-sigs/cluster-api-provider-azure/pull/6851)
  <!-- claim:kubernetes-sigs/cluster-api-provider-azure#6851:open -->
- [Add etcd re-encryption e2e CI for AWS and Azure KMS](https://github.com/openshift/release/pull/86748)
  <!-- claim:openshift/release#86748:open -->
- [Use 5.1 for v2 N-1 upgrade jobs](https://github.com/openshift/release/pull/90092)
  <!-- claim:openshift/release#90092:merged -->
- [Enable envtest workflows for release-5.1 and release-5.2](https://github.com/openshift/hypershift/pull/10484)
  <!-- claim:openshift/hypershift#10484:merged -->
- [Update KubeVirt dependencies and regenerate provider CRDs](https://github.com/openshift/hypershift/pull/10570)
  <!-- claim:openshift/hypershift#10570:open -->
- [Park broken HyperShift PowerVS OVN periodics](https://github.com/openshift/release/pull/90169)
  <!-- claim:openshift/release#90169:open -->

## ⭐ Things I plan on working on next

- **CNTRLPLANE-5133-next** · Get openshift/hypershift #10479, openshift/release #89734, openshift/hypershift #10546, and Azure/ARO-HCP #8354 through review and merged so CNTRLPLANE-5133 can close.
  <!-- claim:CNTRLPLANE-5133-next:planned -->
- **CNTRLPLANE-5206-next** · Address the remaining feedback on openshift/hypershift #10514 and get it merged.
  <!-- claim:CNTRLPLANE-5206-next:planned -->
- **OCPBUGS-140851-next** · Get approval and tide on openshift/hypershift #10323 so the TLS metrics change lands.
  <!-- claim:OCPBUGS-140851-next:planned -->
- **OCPBUGS-153535-next** · Fix the versions failure and get openshift/cluster-monitoring-operator #3198 green.
  <!-- claim:OCPBUGS-153535-next:planned -->
- **OCPBUGS-153530-next** · Get openshift/hypershift #10550 approved and merged.
  <!-- claim:OCPBUGS-153530-next:planned -->
- **CNTRLPLANE-5242-next** · Finish the work in openshift/hypershift #10551, reconcile the ticket status, and mark the draft ready for review.
  <!-- claim:CNTRLPLANE-5242-next:planned -->
- **CNTRLPLANE-5243-next** · Finish openshift/hypershift #10552, reconcile the ticket status, and mark the draft ready for review.
  <!-- claim:CNTRLPLANE-5243-next:planned -->

## Sources

- https://github.com/openshift/hypershift/pull/10537 · observed 2026-12-10T14:04:19Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-5019 · observed 2026-12-10T14:04:19Z
- https://github.com/openshift/release/pull/89711 · observed 2026-12-10T14:04:19Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-5063 · observed 2026-12-10T14:04:19Z
- https://github.com/openshift/hypershift/pull/10558 · observed 2026-12-10T14:04:19Z
- https://github.com/openshift-eng/ship-help-bot/pull/1548 · observed 2026-12-10T14:04:19Z
- https://github.com/openshift-eng/ship-help-bot/pull/1547 · observed 2026-12-10T14:04:19Z
- https://github.com/openshift/hypershift/pull/10479 · observed 2026-12-10T14:04:19Z
- https://github.com/openshift/release/pull/89734 · observed 2026-12-10T14:04:19Z
- https://github.com/openshift/hypershift/pull/10546 · observed 2026-12-10T14:04:19Z
- https://github.com/Azure/ARO-HCP/pull/8354 · observed 2026-12-10T14:04:19Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-5133 · observed 2026-12-10T14:04:19Z
- https://github.com/openshift/hypershift/pull/10514 · observed 2026-12-10T14:04:19Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-5206 · observed 2026-12-10T14:04:19Z
- https://github.com/openshift/hypershift/pull/10323 · observed 2026-12-10T14:04:19Z
- https://redhat.atlassian.net/browse/OCPBUGS-140851 · observed 2026-12-10T14:04:19Z
- https://github.com/openshift/hypershift/pull/10550 · observed 2026-12-10T14:04:19Z
- https://redhat.atlassian.net/browse/OCPBUGS-153530 · observed 2026-12-10T14:04:19Z
- https://github.com/openshift/cluster-monitoring-operator/pull/3198 · observed 2026-12-10T14:04:19Z
- https://redhat.atlassian.net/browse/OCPBUGS-153535 · observed 2026-12-10T14:04:19Z
- https://github.com/openshift/hypershift/pull/10551 · observed 2026-12-10T14:04:19Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-5242 · observed 2026-12-10T14:04:19Z
- https://github.com/openshift/hypershift/pull/10552 · observed 2026-12-10T14:04:19Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-5243 · observed 2026-12-10T14:04:19Z
- https://redhat.atlassian.net/browse/OCPBUGS-149245 · observed 2026-12-10T14:04:19Z
- https://redhat.atlassian.net/browse/OCPBUGS-149246 · observed 2026-12-10T14:04:19Z
- https://redhat.atlassian.net/browse/OCPBUGS-149247 · observed 2026-12-10T14:04:19Z
- https://redhat.atlassian.net/browse/OCPBUGS-149248 · observed 2026-12-10T14:04:19Z
- https://redhat.atlassian.net/browse/OCPBUGS-149249 · observed 2026-12-10T14:04:19Z
- https://redhat.atlassian.net/browse/OCPBUGS-152244 · observed 2026-12-10T14:04:19Z
- https://redhat.atlassian.net/browse/OCPBUGS-152245 · observed 2026-12-10T14:04:19Z
- https://redhat.atlassian.net/browse/OCPBUGS-152246 · observed 2026-12-10T14:04:19Z
- https://github.com/openshift/hypershift/pull/10469 · observed 2026-12-10T14:04:19Z
- https://github.com/openshift/hypershift/pull/10470 · observed 2026-12-10T14:04:19Z
- https://github.com/kubernetes-sigs/cluster-api-provider-azure/pull/6851 · observed 2026-12-10T14:04:19Z
- https://github.com/openshift/release/pull/86748 · observed 2026-12-10T14:04:19Z
- https://github.com/openshift/release/pull/90092 · observed 2026-12-10T14:04:19Z
- https://github.com/openshift/hypershift/pull/10484 · observed 2026-12-10T14:04:19Z
- https://github.com/openshift/hypershift/pull/10570 · observed 2026-12-10T14:04:19Z
- https://github.com/openshift/release/pull/90169 · observed 2026-12-10T14:04:19Z
