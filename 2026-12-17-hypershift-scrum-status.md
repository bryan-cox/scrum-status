# HyperShift scrum status · 2026-12-17

Reporting window: 2026-12-15 through 2026-12-17 (America/New_York).

## 🦀 Things I've been working on

### PQC-5.2 · PQC on OpenShift 5.2


- PQC remains my active OpenShift 5.2 workstream. I'm keeping changes small, single-concern, and backport-friendly.

<!-- claim:PQC-5.2:in_progress -->

### CNTRLPLANE-5277 · Bump HyperShift to Go 1.27

**JIRA:** CNTRLPLANE-5277
**PR:** https://github.com/openshift/hypershift/pull/10622

- openshift/hypershift #10622 remains open with approved and lgtm at head 6701df8. It moves the API, root, workspace, and tools modules to Go 1.27 and updates the CLI builder to the UBI Go 1.27 image.
- At 14:01Z, 47 GitHub checks had passed, codecov/patch was failing, and ten Prow contexts including the e2e jobs and tide were still pending.

<!-- claim:CNTRLPLANE-5277:in_progress -->

### CNTRLPLANE-5278 · Support ECDSA and ML-DSA in certificate helpers

**JIRA:** CNTRLPLANE-5278
**PR:** https://github.com/openshift/hypershift/pull/10625

- openshift/hypershift #10625 remains an open draft for ECDSA and ML-DSA certificate-helper support.
- At head f5a8792, unit tests, envtest, lint, verify, e2e compile, and Konflux jobs were failing; the draft is not ready for review.

<!-- claim:CNTRLPLANE-5278:in_progress -->

### CNTRLPLANE-5133 · Migrate AKS v1 cluster creation checks to ARO HCP v2

**JIRA:** CNTRLPLANE-5133
**PR:** https://github.com/openshift/hypershift/pull/10479
**PR:** https://github.com/Azure/ARO-HCP/pull/8354
**PR:** https://github.com/openshift/hypershift/pull/10546
**PR:** https://github.com/openshift/release/pull/89734

- openshift/hypershift #10479 merged on December 16, adding the missing ARO HCP v2 TestCreateCluster checks and Managed Azure compatibility.
- Azure/ARO-HCP #8354 remains open at head a5b84ed after this morning's review updates; its ARO HCP validation is still running. openshift/hypershift #10546 and openshift/release #89734 remain drafts.

<!-- claim:CNTRLPLANE-5133:in_progress -->

### CNTRLPLANE-5242 · Provision worker nodes in parallel with control plane startup

**JIRA:** CNTRLPLANE-5242
**PR:** https://github.com/openshift/hypershift/pull/10551
**PR:** https://github.com/openshift/enhancements/pull/2203

- openshift/hypershift #10551 remains an open draft with 18 commits across 383 files; the latest head 5134e45 adds CAPI leader-change and feature-gate startup work.
- All 34 GitHub check runs were complete with none failing; the AWS, Azure, GKE v2 e2e presubmits and tide were still pending. openshift/enhancements #2203 remains a draft, and CNTRLPLANE-5242 is still unassigned and in To Do.

<!-- claim:CNTRLPLANE-5242:in_progress -->

### hypershift-community/test-results-verification#21 · Configurable-PKI test plan

**PR:** https://github.com/hypershift-community/test-results-verification/pull/21

- hypershift-community/test-results-verification #21 is open for the OCPSTRAT-3843 configurable-PKI test plan; its Validate artifacts and Go check failed at head 0963a41.

<!-- claim:hypershift-community/test-results-verification#21:open -->

### openshift/release#90604 · Give Konflux MintMaker the Tide query and presubmit path used by Dependabot

**PR:** https://github.com/openshift/release/pull/90604

- openshift/release #90604 is open and approved; it gives Konflux MintMaker the Tide query and presubmit path currently used by Dependabot. Eleven status contexts passed and tide remained pending.

<!-- claim:openshift/release#90604:open -->

### openshift-eng/ship-help-bot#1619 · Attest E2E passing and retry failing Dependabot jobs

**PR:** https://github.com/openshift-eng/ship-help-bot/pull/1619

- openshift-eng/ship-help-bot #1619 is open; it adds E2E attestation and retries failing Dependabot jobs. Lint, images, and unit checks passed, with tide pending.

<!-- claim:openshift-eng/ship-help-bot#1619:open -->

### openshift-eng/ship-help-bot#1620 · Accept Konflux MintMaker dependency PRs

**PR:** https://github.com/openshift-eng/ship-help-bot/pull/1620

- openshift-eng/ship-help-bot #1620 is open on do-not-merge/hold; it accepts Konflux MintMaker dependency PRs and exempts needs-area PRs from the author check. Lint, images, and unit checks passed, with tide pending.

<!-- claim:openshift-eng/ship-help-bot#1620:open -->

### openshift/hypershift#10638 · Prefix Konflux and MintMaker PR titles with NO-JIRA

**PR:** https://github.com/openshift/hypershift/pull/10638

- openshift/hypershift #10638 is open; it prefixes Konflux and MintMaker PR titles with NO-JIRA. The verify check is failing, and tide remains pending.

<!-- claim:openshift/hypershift#10638:open -->

### openshift/release#90594 · Patch hosted-Loki event-exporter tolerations on v2 workflows

**PR:** https://github.com/openshift/release/pull/90594

- openshift/release #90594 merged on December 16. It patches hosted-Loki event-exporter tolerations on v2 workflows.

<!-- claim:openshift/release#90594:merged -->

### openshift/hypershift#10323 · Serve CAPI manager metrics over TLS

**PR:** https://github.com/openshift/hypershift/pull/10323

- openshift/hypershift #10323 merged on December 16. It moves CAPI manager metrics behind kube-rbac-proxy with a generated serving certificate; OCPBUGS-140851 is Verified.

<!-- claim:openshift/hypershift#10323:merged -->

### openshift/hypershift#10620 · Retry deferred identity health checks in release-5.1

**PR:** https://github.com/openshift/hypershift/pull/10620

- openshift/hypershift #10620 merged on December 16 as the release-5.1 identity-health fix; OCPBUGS-158906 is now ON_QA.

<!-- claim:openshift/hypershift#10620:merged -->

### openshift/cluster-monitoring-operator#3198 · Avoid a five-minute bootstrap stall after the CMO RBAC race

**PR:** https://github.com/openshift/cluster-monitoring-operator/pull/3198

- openshift/cluster-monitoring-operator #3198 merged on December 16. It avoids the five-minute ValidatePrometheus poll after the CMO RBAC race; OCPBUGS-153535 is Verified.

<!-- claim:openshift/cluster-monitoring-operator#3198:merged -->

### openshift/hypershift#10550 · Retry deferred identity health checks every 30 seconds

**PR:** https://github.com/openshift/hypershift/pull/10550

- openshift/hypershift #10550 merged on December 15 after the prior scrum report. It replaces the five-minute deferred identity-health sleep with a 30-second retry; OCPBUGS-153530 is Verified.

<!-- claim:openshift/hypershift#10550:merged -->

## Code Reviews

- [Reviewed: chore(deps): update konflux references (open)](https://github.com/hypershift-community/lifecycle-perf/pull/2)
  <!-- claim:hypershift-community/lifecycle-perf#2:open -->
- [Reviewed: chore(deps): update dependency golangci/golangci-lint to v2.16.0 (open)](https://github.com/hypershift-community/lifecycle-perf/pull/4)
  <!-- claim:hypershift-community/lifecycle-perf#4:open -->
- [Reviewed: dependabot repair: push Dependabot's commits with their own signatures (merged)](https://github.com/openshift-eng/ship-help-bot/pull/1613)
  <!-- claim:openshift-eng/ship-help-bot#1613:merged -->
- [Reviewed: CNTRLPLANE-5118: Add OCP branching skill (open)](https://github.com/openshift/hypershift/pull/10460)
  <!-- claim:openshift/hypershift#10460:open -->
- [Reviewed: [release-5.0] OCPBUGS-149246,ARO-28905: fix(azure): validate private Key Vaults through the private router (open)](https://github.com/openshift/hypershift/pull/10469)
  <!-- claim:openshift/hypershift#10469:open -->
- [Reviewed: CNTRLPLANE-4994: block merges on stale linter baselines and drop stale entries (merged)](https://github.com/openshift/hypershift/pull/10559)
  <!-- claim:openshift/hypershift#10559:merged -->
- [Reviewed: CNTRLPLANE-5269: feat(api): add pki to ClusterConfiguration (open)](https://github.com/openshift/hypershift/pull/10595)
  <!-- claim:openshift/hypershift#10595:open -->
- [Reviewed: NO-JIRA: build(deps): bump github.com/klauspost/compress from 1.19.2 to 1.20.2 (merged)](https://github.com/openshift/hypershift/pull/10600)
  <!-- claim:openshift/hypershift#10600:merged -->
- [Reviewed: NO-JIRA: build(deps): bump the ibm-github-dependencies group with 6 updates (open)](https://github.com/openshift/hypershift/pull/10629)
  <!-- claim:openshift/hypershift#10629:open -->
- [Reviewed: OCPBUGS-153195: Bump github.com/elazarl/goproxy to v1.9.5 (merged)](https://github.com/openshift/hypershift/pull/10634)
  <!-- claim:openshift/hypershift#10634:merged -->
- [Reviewed: NO-JIRA: ci(deps): bump actions/actions-runner from 2.338.2 to 2.339.1 (merged)](https://github.com/openshift/hypershift/pull/10641)
  <!-- claim:openshift/hypershift#10641:merged -->
- [Reviewed: CNTRLPLANE-4377: add etcd re-encryption e2e CI for AWS KMS and Azure KMS (merged)](https://github.com/openshift/release/pull/86748)
  <!-- claim:openshift/release#86748:merged -->

## ⭐ Things I plan on working on next

- **CNTRLPLANE-5277-next** · Clear codecov/patch and the ten pending Prow contexts on openshift/hypershift #10622, then let the approved PR merge.
  <!-- claim:CNTRLPLANE-5277-next:planned -->
- **CNTRLPLANE-5278-next** · Repair the failing unit, envtest, lint, verify, e2e compile, and Konflux checks on openshift/hypershift #10625, finish the implementation, and mark it ready for review.
  <!-- claim:CNTRLPLANE-5278-next:planned -->
- **CNTRLPLANE-5133-next** · Resolve the remaining review and validation work on Azure/ARO-HCP #8354, then bring openshift/hypershift #10546 and openshift/release #89734 out of draft.
  <!-- claim:CNTRLPLANE-5133-next:planned -->
- **CNTRLPLANE-5242-next** · Clear the four pending Prow contexts on openshift/hypershift #10551, finish the implementation and dev tests, and move the enhancement openshift/enhancements #2203 with it.
  <!-- claim:CNTRLPLANE-5242-next:planned -->
- **configurable-pki-test-plan-next** · Fix the artifact validation in hypershift-community/test-results-verification #21 and get the configurable-PKI test plan reviewed.
  <!-- claim:configurable-pki-test-plan-next:planned -->
- **ci-automation-next** · Clear the remaining review and tide gates on openshift/release #90604, openshift-eng/ship-help-bot #1619 and #1620, and openshift/hypershift #10638.
  <!-- claim:ci-automation-next:planned -->
- **PQC-5.2-next** · Continue the PQC workstream on OpenShift 5.2, keeping changes small and backport-friendly.
  <!-- claim:PQC-5.2-next:planned -->

## Sources

- file:///Users/brcox/bryan-cox/chief-of-staff/state/scrum/2026-12-15/user-input.md · observed 2026-12-15T14:22:36Z
- https://github.com/openshift/hypershift/pull/10622 · observed 2026-12-17T14:01:14Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-5277 · observed 2026-12-17T14:05:39Z
- https://github.com/openshift/hypershift/pull/10625 · observed 2026-12-17T14:01:14Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-5278 · observed 2026-12-17T14:05:39Z
- https://github.com/openshift/hypershift/pull/10479 · observed 2026-12-17T14:01:14Z
- https://github.com/Azure/ARO-HCP/pull/8354 · observed 2026-12-17T14:01:14Z
- https://github.com/openshift/hypershift/pull/10546 · observed 2026-12-17T14:01:14Z
- https://github.com/openshift/release/pull/89734 · observed 2026-12-17T14:01:14Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-5133 · observed 2026-12-17T14:05:39Z
- https://github.com/openshift/hypershift/pull/10551 · observed 2026-12-17T14:01:14Z
- https://github.com/openshift/enhancements/pull/2203 · observed 2026-12-17T14:01:14Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-5242 · observed 2026-12-17T14:05:39Z
- https://github.com/hypershift-community/test-results-verification/pull/21 · observed 2026-12-17T14:01:14Z
- https://redhat.atlassian.net/browse/OCPSTRAT-3843 · observed 2026-12-17T14:05:39Z
- https://github.com/openshift/release/pull/90604 · observed 2026-12-17T14:01:14Z
- https://github.com/openshift-eng/ship-help-bot/pull/1619 · observed 2026-12-17T14:01:14Z
- https://github.com/openshift-eng/ship-help-bot/pull/1620 · observed 2026-12-17T14:01:14Z
- https://github.com/openshift/hypershift/pull/10638 · observed 2026-12-17T14:01:14Z
- https://github.com/openshift/release/pull/90594 · observed 2026-12-17T14:01:14Z
- https://github.com/openshift/hypershift/pull/10323 · observed 2026-12-17T14:01:14Z
- https://redhat.atlassian.net/browse/OCPBUGS-140851 · observed 2026-12-17T14:05:39Z
- https://github.com/openshift/hypershift/pull/10620 · observed 2026-12-17T14:01:14Z
- https://redhat.atlassian.net/browse/OCPBUGS-158906 · observed 2026-12-17T14:05:39Z
- https://github.com/openshift/cluster-monitoring-operator/pull/3198 · observed 2026-12-17T14:01:14Z
- https://redhat.atlassian.net/browse/OCPBUGS-153535 · observed 2026-12-17T14:05:39Z
- https://github.com/openshift/hypershift/pull/10550 · observed 2026-12-17T14:01:14Z
- https://redhat.atlassian.net/browse/OCPBUGS-153530 · observed 2026-12-17T14:05:39Z
- https://github.com/hypershift-community/lifecycle-perf/pull/2 · observed 2026-12-17T14:02:09Z
- https://github.com/hypershift-community/lifecycle-perf/pull/4 · observed 2026-12-17T14:02:09Z
- https://github.com/openshift-eng/ship-help-bot/pull/1613 · observed 2026-12-17T14:02:09Z
- https://github.com/openshift/hypershift/pull/10460 · observed 2026-12-17T14:02:09Z
- https://github.com/openshift/hypershift/pull/10469 · observed 2026-12-17T14:02:09Z
- https://github.com/openshift/hypershift/pull/10559 · observed 2026-12-17T14:02:09Z
- https://github.com/openshift/hypershift/pull/10595 · observed 2026-12-17T14:02:09Z
- https://github.com/openshift/hypershift/pull/10600 · observed 2026-12-17T14:02:09Z
- https://github.com/openshift/hypershift/pull/10629 · observed 2026-12-17T14:02:09Z
- https://github.com/openshift/hypershift/pull/10634 · observed 2026-12-17T14:02:09Z
- https://github.com/openshift/hypershift/pull/10641 · observed 2026-12-17T14:02:09Z
- https://github.com/openshift/release/pull/86748 · observed 2026-12-17T14:02:09Z
