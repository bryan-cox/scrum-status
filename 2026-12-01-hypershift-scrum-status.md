# Work Report (2026-11-26 to 2026-12-01)

*Generated from the Obsidian daily worklog using the TaskLedger status-update workflow.*

Coverage: November 26 through December 1. November 26–27 were PTO and November 28–29 were the weekend, so the work entries come from November 30 and December 1. The worklog's latest watermark is December 1 at 8:08 a.m. Eastern; GitHub PR states, checks and Jira statuses were rechecked on December 1 at 9:05 a.m. Eastern.

## 🦀 Things I've been working on

### [CNTRLPLANE-5029](https://redhat.atlassian.net/browse/CNTRLPLANE-5029) · Self-managed Azure CI move to the ARO HCP root

- The OpenShift merge bot merged [openshift/release #89358](https://github.com/openshift/release/pull/89358) on December 1 at 4:33 a.m. Eastern after jmguzik approved, pointing the self-managed Azure rules at the UK South root. CNTRLPLANE-5029 is now Closed/Done.
- November 30 closed out the rest of the move: [CNTRLPLANE-5033](https://redhat.atlassian.net/browse/CNTRLPLANE-5033) for retiring the old Azure CI cluster, [CNTRLPLANE-5061](https://redhat.atlassian.net/browse/CNTRLPLANE-5061) for the performance jobs, and [OCPSTRAT-3858](https://redhat.atlassian.net/browse/OCPSTRAT-3858) moved to Release Pending.

### [CNTRLPLANE-5118](https://redhat.atlassian.net/browse/CNTRLPLANE-5118) · HyperShift after-branching duties - 5.2

- Opened [openshift/release #89633](https://github.com/openshift/release/pull/89633) to run the ARO HCP presubmit only on main and use 5.2 nightlies; the merge bot merged it on November 30 at 1:41 p.m. Eastern.
- The ticket is In Progress under Borja Clemente with a Critical priority and the openshift-5.2 target version.

### [CNTRLPLANE-3380](https://redhat.atlassian.net/browse/CNTRLPLANE-3380) · Rebasebot for HyperShift team-owned repos

- Opened [openshift/release #88782](https://github.com/openshift/release/pull/88782), the rebasebot periodic for openshift/aws-node-termination-handler. It is **open** on `1a5e4166`; 16 Prow statuses pass, one check run passes and `tide` is pending. That head was pushed at 8:42 a.m. Eastern today, after the worklog cutoff.
- mehabhalodiya commented on the PR and I replied; the ticket remains In Progress.

### [CNTRLPLANE-4969](https://redhat.atlassian.net/browse/CNTRLPLANE-4969) · HyperShift v2 checks in the ARO HCP presubmit

- Closed the payload-capability draft [openshift/hypershift #10335](https://github.com/openshift/hypershift/pull/10335) without merging on November 30, unchanged on `7bf3b68f` since November 18. CNTRLPLANE-4969 is Closed/Done.

### Kubernetes 1.37 CAPI provider bumps

- [CNTRLPLANE-4555](https://redhat.atlassian.net/browse/CNTRLPLANE-4555) moved to Release Pending with resolution Done; [CNTRLPLANE-4560](https://redhat.atlassian.net/browse/CNTRLPLANE-4560) closed Done with fix version openshift-5.1.
- [CNTRLPLANE-4819](https://redhat.atlassian.net/browse/CNTRLPLANE-4819) and [CNTRLPLANE-4822](https://redhat.atlassian.net/browse/CNTRLPLANE-4822) were re-parented under [CNTRLPLANE-5120](https://redhat.atlassian.net/browse/CNTRLPLANE-5120), the 1.38 provider bump, and are unassigned in Code Review. CNTRLPLANE-5120 is New with both linked as sub-tasks.

### [TRT-3130](https://redhat.atlassian.net/browse/TRT-3130) · Expired Azure service-principal certificate

- Took the ticket and moved it New → In Progress → Review. The expired service-principal certificate still blocks HyperShift AKS CI on 4.23 and 5.1; there is no PR yet.

### AKS v1 → ARO HCP v2 test migration

- [CNTRLPLANE-5133](https://redhat.atlassian.net/browse/CNTRLPLANE-5133) description updated for the cluster-creation checks. [CNTRLPLANE-3982](https://redhat.atlassian.net/browse/CNTRLPLANE-3982) now carries 30 task links, CNTRLPLANE-5133 through CNTRLPLANE-5162. Both remain In Progress.

### Non-feature work / CI Infrastructure

- Closed the dependency auto-approver repair-gate PR [openshift-eng/ship-help-bot #1374](https://github.com/openshift-eng/ship-help-bot/pull/1374) on November 30 and discussed the contract fix in the closed PR today.
- Opened [openshift-eng/ship-help-bot #1457](https://github.com/openshift-eng/ship-help-bot/pull/1457) so a Dependabot update keeps its title on the replacement; it is **open** on `05ae2789`, three statuses and one check run pass, and `tide` is pending.
- Took [OCPBUGS-145181](https://redhat.atlassian.net/browse/OCPBUGS-145181), the golang.org/x/net/html denial-of-service CVE for openshift-5.1; it is currently POST.

### Code Reviews

- **11 logged review/comment entries in this window**: reviewed [openshift/release #89645](https://github.com/openshift/release/pull/89645) (merged November 30), [#89608](https://github.com/openshift/release/pull/89608) (merged November 30) and [#86870](https://github.com/openshift/release/pull/86870) (open); reviewed [openshift/hypershift #10445](https://github.com/openshift/hypershift/pull/10445) (merged November 30), [#10450](https://github.com/openshift/hypershift/pull/10450) (open), [#10260](https://github.com/openshift/hypershift/pull/10260) (open) and [#10217](https://github.com/openshift/hypershift/pull/10217) (open); commented on [openshift/release #89638](https://github.com/openshift/release/pull/89638) (merged November 30), [openshift/hypershift #10444](https://github.com/openshift/hypershift/pull/10444) (merged November 30), [openshift/release #87085](https://github.com/openshift/release/pull/87085) (open) and [bryan-cox/hypershift #422](https://github.com/bryan-cox/hypershift/pull/422) (closed).

## ⭐ Things I plan on working on next

- Get [openshift/release #88782](https://github.com/openshift/release/pull/88782) reviewed and merged to finish the rebasebot periodic for [CNTRLPLANE-3380](https://redhat.atlassian.net/browse/CNTRLPLANE-3380).
- Get [openshift-eng/ship-help-bot #1457](https://github.com/openshift-eng/ship-help-bot/pull/1457) reviewed and merged.
- Resolve the expired Azure service-principal certificate for [TRT-3130](https://redhat.atlassian.net/browse/TRT-3130) since it still blocks AKS CI.
- Continue the AKS v1 to ARO HCP v2 migration in [CNTRLPLANE-5133](https://redhat.atlassian.net/browse/CNTRLPLANE-5133) and [CNTRLPLANE-3982](https://redhat.atlassian.net/browse/CNTRLPLANE-3982).
- Pick up or assign the Kubernetes 1.38 provider bumps under [CNTRLPLANE-5120](https://redhat.atlassian.net/browse/CNTRLPLANE-5120) and move [OCPBUGS-145181](https://redhat.atlassian.net/browse/OCPBUGS-145181) forward.

[Full, detailed status available here](https://github.com/bryan-cox/scrum-status/blob/main/2026-12-01-hypershift-scrum-status.md)
