# HyperShift scrum status · 2026-12-15

Reporting window: 2026-12-10 through 2026-12-15 (America/New_York).

## 🦀 Things I've been working on

### PQC-5.2-current · PQC on OpenShift 5.2


- I'm starting PQC on the OpenShift 5.2 release and will continue working on it.

<!-- claim:PQC-5.2-current:in_progress -->

### openshift/release#90279 · Skip excluded AWS regions and isolate per-region LB inventory failures in ipi-deprovision

**PR:** https://github.com/openshift/release/pull/90279

- Merged openshift/release #90279, which makes the IPI deprovision job skip AWS regions that EC2 lists but that are offline, and isolates load-balancer inventory failures to the region that produced them.
- The merge bot merged it on December 10 at 21:42 UTC, after the previous scrum report had gone out, so this is the fix behind the every-15-minutes `periodic-ipi-deprovision-aws-osd-hypershift` alerts.

<!-- claim:openshift/release#90279:merged -->

### OCPBUGS-140851 · Serve CAPI manager metrics over TLS

**JIRA:** OCPBUGS-140851
**PR:** https://github.com/openshift/hypershift/pull/10323

- openshift/hypershift #10323 is out of draft and labelled approved and lgtm; it moves the CAPI manager metrics behind kube-rbac-proxy with a generated serving certificate.
- At head 15df03e the unit, envtest, lint, verify and Konflux checks pass; the AWS, AKS, ARO HCP and registry-override e2e presubmits were still running when I checked.

<!-- claim:OCPBUGS-140851:in_progress -->

### OCPBUGS-153530 · Retry deferred identity health checks every 30 seconds

**JIRA:** OCPBUGS-153530
**PR:** https://github.com/openshift/hypershift/pull/10550

- openshift/hypershift #10550 replaces the 5-minute sleep on deferred identity health checks with a 30-second retry and carries approved and lgtm for OCPBUGS-153530.
- At head 052f6c8 every GitHub check passed; ci/prow/images, ci/prow/unit, ci/prow/verify and tide were still pending.

<!-- claim:OCPBUGS-153530:in_progress -->

### CNTRLPLANE-5133 · Migrate AKS v1 cluster creation checks to ARO HCP v2

**JIRA:** CNTRLPLANE-5133
**PR:** https://github.com/openshift/hypershift/pull/10479
**PR:** https://github.com/openshift/release/pull/89734
**PR:** https://github.com/openshift/hypershift/pull/10546

- openshift/hypershift #10479 has 34 checks passing at head 9964e7b with only tide left, and it is the only non-draft PR I could verify in the ARO HCP v2 migration.
- openshift/release #89734 and openshift/hypershift #10546 are still drafts, and #10479 still needs a review approval before tide can act.

<!-- claim:CNTRLPLANE-5133:in_progress -->

### CNTRLPLANE-5242 · Provision worker nodes in parallel with control plane startup

**JIRA:** CNTRLPLANE-5242
**PR:** https://github.com/openshift/hypershift/pull/10551

- openshift/hypershift #10551 is still a draft and now spans 14 commits, 12,231 added and 2,423 removed lines across 378 files, covering parallel NodePool provisioning, CPOv2 waves, ignition bootstrap and e2e sharding.
- Lint is the one failing check at head 85e5047, with the e2e presubmits and verify still running; CNTRLPLANE-5242 itself is still To Do and unassigned.

<!-- claim:CNTRLPLANE-5242:in_progress -->

### CNTRLPLANE-5233 · Rotate GitHub App credentials for hypershift-jira-solve-ci

**JIRA:** CNTRLPLANE-5233

- Closed CNTRLPLANE-5233 after the December 11 Dependabot triage run on main minted both the fork and upstream GitHub App tokens from the new GSM secret, with the 4.22 run also minting both before timing out later.
- The ticket is Closed/Done as of December 15.

<!-- claim:CNTRLPLANE-5233:closed -->

### CNTRLPLANE-5236 · Rotate GitHub App credentials for HyperShift Rebase Bot

**JIRA:** CNTRLPLANE-5236

- Closed CNTRLPLANE-5236 after all four December 14 Prow rebase jobs authenticated with the replacement key in both the destination and rebase repository roles.
- The ticket is Closed/Done as of December 15.

<!-- claim:CNTRLPLANE-5236:closed -->

## Code Reviews

- [Reviewed: Add OCP branching skill](https://github.com/openshift/hypershift/pull/10460)
  <!-- claim:openshift/hypershift#10460:open -->
- [Reviewed: Run Azure KMS re-encryption after oauth-lb-private](https://github.com/openshift/hypershift/pull/10563)
  <!-- claim:openshift/hypershift#10563:merged -->
- [Reviewed: Clean up the legacy OLM ServiceMonitor](https://github.com/openshift/hypershift/pull/10503)
  <!-- claim:openshift/hypershift#10503:merged -->
- [Reviewed: bump golangci-lint to v2.16.0](https://github.com/hypershift-community/lifecycle-perf/pull/4)
  <!-- claim:hypershift-community/lifecycle-perf#4:open -->

## ⭐ Things I plan on working on next

- **CNTRLPLANE-5133-next** · Get a review approval and tide on openshift/hypershift #10479, then bring openshift/release #89734 and openshift/hypershift #10546 out of draft so CNTRLPLANE-5133 can close.
  <!-- claim:CNTRLPLANE-5133-next:planned -->
- **OCPBUGS-140851-next** · Get the four e2e presubmits green on openshift/hypershift #10323 so OCPBUGS-140851 can merge.
  <!-- claim:OCPBUGS-140851-next:planned -->
- **OCPBUGS-153530-next** · Get ci/prow/images, ci/prow/unit and ci/prow/verify green on openshift/hypershift #10550 and let tide take it for OCPBUGS-153530.
  <!-- claim:OCPBUGS-153530-next:planned -->
- **CNTRLPLANE-5242-next** · Fix the lint failure on openshift/hypershift #10551, finish the implementation, dev-test it, and mark it ready for review; assign CNTRLPLANE-5242 along the way.
  <!-- claim:CNTRLPLANE-5242-next:planned -->
- **PQC-5.2** · I'm continuing PQC on the OpenShift 5.2 release, keeping each change small, single-concern, and backport-friendly with the backport target stated in the PR. The 2026-12-14 kickoff notes target Q1 GA on 5.2 and expect PQC to backport to 5.1.
  <!-- claim:PQC-5.2:planned -->

## Sources

- file:///Users/brcox/bryan-cox/chief-of-staff/state/scrum/2026-12-15/user-input.md · observed 2026-12-15T14:22:36Z
- https://github.com/openshift/release/pull/90279 · observed 2026-12-15T14:13:07Z
- https://github.com/openshift/hypershift/pull/10323 · observed 2026-12-15T14:13:07Z
- https://redhat.atlassian.net/browse/OCPBUGS-140851 · observed 2026-12-15T14:13:07Z
- https://github.com/openshift/hypershift/pull/10550 · observed 2026-12-15T14:13:07Z
- https://redhat.atlassian.net/browse/OCPBUGS-153530 · observed 2026-12-15T14:13:07Z
- https://github.com/openshift/hypershift/pull/10479 · observed 2026-12-15T14:13:07Z
- https://github.com/openshift/release/pull/89734 · observed 2026-12-15T14:13:07Z
- https://github.com/openshift/hypershift/pull/10546 · observed 2026-12-15T14:13:07Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-5133 · observed 2026-12-15T14:13:07Z
- https://github.com/openshift/hypershift/pull/10551 · observed 2026-12-15T14:13:07Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-5242 · observed 2026-12-15T14:13:07Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-5233 · observed 2026-12-15T14:13:07Z
- https://redhat.atlassian.net/browse/CNTRLPLANE-5236 · observed 2026-12-15T14:13:07Z
- https://github.com/openshift/hypershift/pull/10460 · observed 2026-12-15T14:13:07Z
- https://github.com/openshift/hypershift/pull/10563 · observed 2026-12-15T14:13:07Z
- https://github.com/openshift/hypershift/pull/10503 · observed 2026-12-15T14:13:07Z
- https://github.com/hypershift-community/lifecycle-perf/pull/4 · observed 2026-12-15T14:13:07Z
- https://drive.google.com/file/d/17Pf4pwBhPi1NwFKo9wgYR5FgIGdeyRKj/view · observed 2026-12-15T14:13:07Z
