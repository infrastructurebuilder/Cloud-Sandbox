---

description: "Task list for reading a private playbooks' repository at first boot"
---

# Tasks: The first boot reads a private playbooks' repository

**Input**: Design documents from `specs/007-private-playbooks-access/`

**Prerequisites**: [plan.md](plan.md), [spec.md](spec.md), [research.md](research.md), [data-model.md](data-model.md), [contracts/](contracts/), [quickstart.md](quickstart.md); spec 006 merged

**Done**: (T031 to T034 added 2026-11-23, on the operator's word: the credential noted in every place a deployer reads) By the six conditions of the constitution's Development Workflow
(1.2.0): T026 to T030 are those conditions' tasks. Each task, when checked,
gets a record under it: what was done, and the evidence.

**Tests**: included, written first and seen to fail before the code they test
(principle IV; FR-009 names them).

## Format: `[ID] [P?] [Story] Description`

- **[P]**: can run in parallel (different files, no dependency on an unfinished task)
- **[Story]**: US1 (`none` unchanged), US2 (deploy key), US3 (token)

## Path Conventions

Paths are from the Cloud-Sandbox root; `csis-sandbox-terraform` is
`exportit/sandbox-terraform/`, committed in its own repository.

---

## Phase 1: Setup

- [X] T001 Start `feature/private-playbooks-access` with git-flow in `exportit/sandbox-terraform/` from its `develop` (with spec 006 merged there), after checking it is clean and level with its origin
  - Done 2026-11-28: `git flow feature start private-playbooks-access` in `csis-sandbox-terraform`, from `develop` (clean, level with origin, spec 006 merged there). Cloud-Sandbox's `feature/private-playbooks-access`, from 2026-11-22, was brought level with `develop` (merged with `-X theirs`, the tree checked equal).
- [X] T002 Run `just init` in `exportit/sandbox-terraform/` and the root `just test`
  - Done 2026-11-28: the unit's `just init` and `just test` (39 passed); the root `just test` had passed at `57517ed` the same day, the tree this branch started from.

---

## Phase 2: Foundational (pin `none` before anything changes)

- [X] T003 Write `exportit/sandbox-terraform/tests/golden/first-boot.none.sh`: the user data spec 006's template renders for fixed sample values (`just render-first-boot`'s values), byte for byte, before any template change (research R7)
  - Done 2026-11-28: `tests/golden/first-boot.none.sh`, rendered with `jsonencode(templatefile(…))` through `tofu console` for `just render-first-boot`'s values, before any template change (160 lines).
- [X] T004 In `exportit/sandbox-terraform/tests/test_template.py`, add the golden test: the template rendered with those values and `provisioning_access = "none"` equals the golden file; run `just test` (it passes now, and must keep passing)
  - Done 2026-11-28: `test_with_no_access_mode_the_first_boot_is_spec_006s_byte_for_byte`, rendering through `jsonencode` so the text is exact; it passed before the change and after every one.

**Checkpoint**: today's boot is pinned.

---

## Phase 3: User Story 1 - Nothing changes for a public repository (Priority: P1) 🎯 MVP

**Goal**: two new variables with `none` as the default, and no permission for `none`.

**Independent Test**: T004's golden comparison, and no policy planned for `none`.

### Tests first

- [X] T005 [P] [US1] Write `exportit/sandbox-terraform/tests/access.tftest.hcl` with mocked `aws`, `random` and `local`: a `run` with no access variables asserts `length(aws_iam_role_policy.provisioning_secret) == 0` and `local.user_data` unchanged from the `none` rendering; a `run` with `provisioning_access = "other"` and `expect_failures = [var.provisioning_access]`
  - Done 2026-11-28: `tests/access.tftest.hcl`, run by `tests/test_plan.py`'s `test_the_access_modes_plan_as_their_contract_says`: with no mode, no `aws_iam_role_policy.provisioning_secret` and no `secretsmanager` in the user data (the golden comparison is pytest's, since a mocked plan's EFS name is not the sample's).
- [X] T006 [US1] Run `just test` in the unit and see T005 fail for the right reason (the variable and resource are missing), recording which failed
  - Done 2026-11-28: it failed as it should, "Reference to undeclared resource" for `aws_iam_role_policy.provisioning_secret`.

### Implementation

- [X] T007 [US1] In `exportit/sandbox-terraform/variables.tf`, add `provisioning_access` (string, default `"none"`, validation: one of `none`, `deploy_key`, `token`, its message listing the three) and `provisioning_secret_arn` (string, default `null`, validation: an `arn:aws:secretsmanager:` ARN when `provisioning_access` is not `none`) ([contracts/access-modes.md](contracts/access-modes.md))
  - Done 2026-11-28: `provisioning_access` (default `none`, validated to the three) and `provisioning_secret_arn` (default `null`, validated to a Secrets Manager ARN when a mode is set).
- [X] T008 [US1] In `exportit/sandbox-terraform/main.tf`, pass `provisioning_access` and `provisioning_secret_arn` to the template, and add `aws_iam_role_policy.provisioning_secret` with `count = var.provisioning_access == "none" ? 0 : 1`, allowing only `secretsmanager:GetSecretValue` on `var.provisioning_secret_arn` (research R2)
  - Done 2026-11-28: `main.tf` passes both to the template, and `aws_iam_role_policy.provisioning_secret` (`count` 0 with `none`) allows `secretsmanager:GetSecretValue` on that ARN only. `proof/proof.tf`'s copy of the call passes them too (a test holds the two calls equal).
- [X] T009 [US1] In `exportit/sandbox-terraform/init_template.ansible.tpl`, add the `%{ if provisioning_access != "none" ~}` … `%{ endif ~}` frame where the credential steps will go, empty, and run `just test`: T004 and T005 pass
  - Done 2026-11-28: the two frames, empty, then filled by T015 and T020; the golden test and T005 passed with them. The template tests now take ten values, and count a name a directive reads as used.

**Checkpoint**: the choice exists; `none` is byte for byte spec 006's.

---

## Phase 4: User Story 2 - A private repository read with a deploy key (Priority: P2)

**Goal**: with `deploy_key`, the boot reads the key into `/run`, clones over SSH with pinned host keys, and removes it.

**Independent Test**: the rendered user data for `deploy_key`, without AWS; then quickstart step 2.

### Tests first

- [X] T010 [P] [US2] In `exportit/sandbox-terraform/tests/access.tftest.hcl`, add: `deploy_key` with an SSH URL and an ARN plans one policy whose only resource is that ARN and only action `secretsmanager:GetSecretValue`; `deploy_key` without an ARN fails on `var.provisioning_secret_arn`; `deploy_key` with an HTTPS URL fails on `var.provisioning_repo`
  - Done 2026-11-28: `deploy_key` with an SSH URL and an ARN plans one policy, one statement, that action and that ARN, and the user data names the ARN; without an ARN, and with an HTTPS URL, the plan fails on `var.provisioning_secret_arn` and `var.provisioning_repo`; an unknown mode, and a secret that is not an ARN, fail too.
- [X] T011 [P] [US2] In `exportit/sandbox-terraform/tests/test_template.py`, add: rendered with `deploy_key`, the text has, in this order, `set +x`, the AWS CLI check, `get-secret-value --secret-id <arn>` written to a file under a `mktemp -d` in `/run`, the known-hosts file with GitHub's keys for `github.com` and `[ssh.github.com]:443`, `GIT_SSH_COMMAND` with `StrictHostKeyChecking=yes`, the clone, `ansible-pull`, the directory's removal, `set -x`; a `trap` removing the directory; no `accept-new`
  - Done 2026-11-28: `test_with_a_deploy_key_the_key_is_read_used_and_removed_in_order` (cloudflow's anonymous clone, `set +x`, `aws --version`, `mktemp -d /run/`, the secret's ARN, GitHub's keys for `github.com` and `[ssh.github.com]:443`, `GIT_SSH_COMMAND` with `StrictHostKeyChecking=yes`, the clone, `ansible-pull`, the removal, `unset`, `set -x`, then cloudflow's install; the `trap`; no `accept-new`); and that no mode's user data holds key or token text.
- [X] T012 [US2] Run them and see them fail for the right reason, recording which failed
  - Done 2026-11-28: T010's and T011's runs failed as they should: the user data lacked the ARN and the template the steps; the HTTPS case planned instead of failing.

### Implementation

- [X] T013 [US2] Check whether the RHEL 10 image `data.aws_ami.rhel_10` selects carries the AWS CLI and git 2.31 or later (its package list, or AWS's and Red Hat's documentation), and whether Ansible's `git` module, as the boot installs it, passes `GIT_SSH_COMMAND` through when no key file is given; record both answers in `specs/007-private-playbooks-access/research.md` under R3 and R5
  - Done 2026-11-28: the RHEL 10 image cannot be read without AWS; the legacy script tests for any `aws` on the PATH before installing it (L112), and `base_system` installs it from AWS's installer, which needs `unzip` (in its package list), so the image is taken to have neither. The template checks `aws --version` and otherwise installs `unzip` and the same AWS CLI release as `base_system` (2.35.13) into `/usr/local/bin`, where `base_system` later finds it. Ansible's `git` module, as ansible-core 2.16 has it (`set_git_ssh_env`), keeps an existing `GIT_SSH_COMMAND` and appends `-o BatchMode=yes` for git 2.3 or later, so one environment variable serves the clone and `ansible-pull`; no `--private-key` is needed. RHEL 10's git is later than 2.31 (the token's `GIT_CONFIG_*`).
- [X] T014 [US2] In `exportit/sandbox-terraform/variables.tf`, add to `provisioning_repo` the validation that `deploy_key` needs the SSH form (research R5)
  - Done 2026-11-28: `provisioning_repo`'s validation: with `deploy_key`, `git@github.com:<owner>/<repo>` or `ssh://git@ssh.github.com:443/<owner>/<repo>`.
- [X] T015 [US2] In `exportit/sandbox-terraform/init_template.ansible.tpl`, inside the frame: the AWS CLI installed with AWS's installer unless `aws --version` answers; `set +x`; the temporary directory under `/run` (0700) and its `trap`; the secret read to a file (0600), failing with a line naming the secret and `exit 1` (no fallback); for `deploy_key`, GitHub's published host keys written to a known-hosts file there and `GIT_SSH_COMMAND` exported for the clone and `ansible-pull` (or `--private-key` if T013 found the environment is not passed); after `ansible-pull`, the directory removed and `set -x`
  - Done 2026-11-28: the credential block after cloudflow's link: `set +x`; the AWS CLI unless `aws --version` answers; `mktemp -d /run/playbooks-access.XXXXXX` (0700) and its `trap`; the secret read with the region from its ARN into a file made under `umask 077`, its failure line naming the ARN and `exit 1`; GitHub's six published host keys (api.github.com/meta, the day's) for `github.com` and `[ssh.github.com]:443`; `GIT_SSH_COMMAND` with the key, `IdentitiesOnly`, the known-hosts file and `StrictHostKeyChecking=yes`. After `ansible-pull`, the directory removed, the variables unset, the `trap` cleared, `set -x`. A deploy-key hint on a refused clone.
- [X] T016 [US2] Run `just test` and `just full-test` in the unit: T010 and T011 pass; T004 still passes
  - Done 2026-11-28: the unit's `just test` (45 passed) and `just full-test` (the 5 slow tests passed): T010 and T011 pass, T004 still.

**Checkpoint**: the deploy-key path is rendered and planned as the contract says.

---

## Phase 5: User Story 3 - A private repository read with a fine-grained token (Priority: P2)

**Goal**: with `token`, the boot reads the token into `/run`, clones over HTTPS with a credential helper, and removes it.

### Tests first

- [X] T017 [P] [US3] In `exportit/sandbox-terraform/tests/access.tftest.hcl`, add: `token` with an HTTPS URL and an ARN plans the one policy; `token` without an ARN fails
  - Done 2026-11-28: `token` with an ARN plans the one policy on that ARN; without one, the plan fails on `var.provisioning_secret_arn`.
- [X] T018 [P] [US3] In `exportit/sandbox-terraform/tests/test_template.py`, add: rendered with `token`, the text sets `GIT_CONFIG_COUNT=1`, `GIT_CONFIG_KEY_0=credential.helper` and a `GIT_CONFIG_VALUE_0` helper that reads the token file, for the clone and `ansible-pull` only; no `x-access-token:` in a URL; no `extraHeader`; the refused-clone line says the token may have expired
  - Done 2026-11-28: `test_with_a_token_git_asks_a_helper_that_reads_the_file`: `GIT_CONFIG_COUNT=1`, `GIT_CONFIG_KEY_0=credential.helper`, `GIT_CONFIG_VALUE_0`, the clone, `ansible-pull`, the removal and the `unset`; `x-access-token`; no `GIT_SSH_COMMAND`; the expired-token line; no credential in the URL. And `test_the_first_boot_is_a_bash_script_that_parses_in_every_mode` (`bash -n`, all three).
- [X] T019 [US3] Run them and see them fail for the right reason, recording which failed
  - Done 2026-11-28, with T012: failed as it should, the steps missing.

### Implementation

- [X] T020 [US3] In `exportit/sandbox-terraform/init_template.ansible.tpl`, inside the frame, the `token` branch: the helper given through the environment for the clone and `ansible-pull`, reading the token file; the clone's failure line naming a possible expiry (research R6)
  - Done 2026-11-28: the `token` branch: a helper script in the same directory that answers `get` with `username=x-access-token` and the token read from its file, given to git as `credential.helper` through `GIT_CONFIG_*`; a refused clone's line says the token may have expired or lack read access.
- [X] T021 [US3] Run `just test` and `just full-test` in the unit: T017 and T018 pass; T004 still passes
  - Done 2026-11-28, with T016: T017 and T018 pass, T004 still.

---

## Phase 6: Polish & Cross-Cutting Concerns

- [X] T022 [P] In `exportit/sandbox-terraform/DEPLOYMENT.md`, for each mode: making the credential (a read-only deploy key; a fine-grained token, the repository only, `Contents: Read-only`, an expiry), keeping it in a new Secrets Manager secret with the sandbox's prefix under the account's default key, naming its ARN, renewing a token (FR-010)
  - Done 2026-11-28: `DEPLOYMENT.md` step 10, "A private playbooks' repository": the two modes and their URL forms; making a read-only deploy key and a fine-grained token (that repository, `Contents: Read-only`, an expiry); keeping it in a secret with the deployment's prefix, from a file (`--secret-string file://…`); the KMS note; what the first boot does; renewing a token and replacing a key. Step 4 names the two settings and that a private copy needs the credential.
- [X] T031 [P] In `exportit/sandbox-terraform/README.md`'s "Two first-boot scripts", say that a private playbooks' repository needs `provisioning_access` and its credential (a read-only deploy key or a fine-grained token, in its own secret), that a public one needs none, and point at `DEPLOYMENT.md` (FR-011)
  - Done 2026-11-28: the README's "Two first-boot scripts": ten values, the access modes, that a private copy needs a read-only deploy key or a fine-grained token kept in its own secret, that without it the first boot stops, and the golden file.
- [X] T032 [P] In `exportit/sandbox-provisioning/DEPLOYMENT.md`'s "What happens at first boot" and `README.md`'s "How it is applied", say that the playbooks' clone needs that credential when their repository is private, and that without it the first boot stops before applying anything (FR-011), committed in `csis-sandbox-provisioning` on this spec's branch and recorded here
  - Done 2026-11-28: `csis-sandbox-provisioning` `e8a4d68` on `feature/private-playbooks-access`: `DEPLOYMENT.md`'s "What happens at first boot" and `README.md`'s "How it is applied" say a private copy needs that credential and what the first boot does without it; `just test` passes.
- [X] T033 [P] In `exportit/MAP.md`'s `sandbox-terraform` first-boot section, the access modes and their credential; in `specs/README.md`, 007's row says a private playbooks' repository needs one (FR-011)
  - Done 2026-11-28: `exportit/MAP.md`'s `sandbox-terraform` first-boot section describes the three modes, the credential the operator makes and keeps in its own secret, and that without it the boot stops; `specs/README.md`'s 007 row says a private playbooks' repository needs one, and where it is made.
- [X] T034 Search the places FR-010 and FR-011 list for "deploy key" and "token": each one says the credential is needed and points at how it is made (SC-006)
  - Done 2026-11-28: every place FR-010 and FR-011 list names the deploy key and the token, the secret, and points to how they are made (`csis-sandbox-terraform`'s `DEPLOYMENT.md` step 10): that file, its README, `csis-sandbox-provisioning`'s `DEPLOYMENT.md` and README, `MAP.md` and `specs/README.md` (SC-006).
- [X] T023 [P] In `specs/README.md`, set 007's state
  - Done 2026-11-28: 007's row says in progress, implemented without AWS, the credential it needs and where it is made, the AWS proof waiting.
- [X] T024 Commit `csis-sandbox-terraform`'s work on its branch; record the submodule here; run `just constitution-check`
  - Done 2026-11-28: `csis-sandbox-terraform` `1d22751` and `csis-sandbox-provisioning` `e8a4d68` committed on their `feature/private-playbooks-access`, recorded here as the submodules (`d190d7e`); `just constitution-check`: the shared part (2.1.0), `CLAUDE.md` and `LICENSE` agree in every unit.
- [X] T025 Run the root `just test` and `just full-test`
  - Done 2026-11-28: the root `just test` and `just full-test` passed, 16 targets, the lineage check and the sync rehearsal (9 of 9) among them.
- [X] T026 Run `/speckit-converge` on `specs/007-private-playbooks-access/`; record that it appended nothing, or carry out what it appended (done condition 2)
  - Done 2026-11-28: `/speckit-converge` appended nothing: **converged**. FR-001 to FR-011 met; SC-001, SC-003, SC-005 and SC-006 proved without AWS; SC-002 and SC-004 left by the spec to its quickstart's step 2 (T027, T030), not gaps in the code. The rendered user data holds no credential text in any mode, and the contract's guarantees are each in the template.
- [X] T027 Walk `specs/007-private-playbooks-access/quickstart.md`'s step 1, recording each command and result; record that step 2, on AWS, waits for someone who needs a private repository and the operator's word to make one (done condition 3, as far as it reaches without AWS); and add a line to `exportit/REMINDERS.md` saying that SC-002 and SC-004 are proved only by that step, what it needs (a private copy of the playbooks, a credential, a head node) and that the spec stays **merged** until it runs (the analysis of 2026-11-28)
  - Done 2026-11-28: step 1 walked: `cd exportit/sandbox-terraform && just test` (45 passed) and `just full-test` (5 slow tests passed), with each expected result of the quickstart seen (the golden `none`, one policy per mode on its ARN, the three failing plans). Step 2, on AWS, waits for someone who needs a private repository and the operator's word to make one; `exportit/REMINDERS.md` says so, and that SC-002 and SC-004 are proved only by it.
- [X] T028 On the operator's word only: finish `csis-sandbox-terraform`'s branch into its `develop` and push, record its commit, then squash Cloud-Sandbox's branch into `develop` and push, with `just submodules-pushed` first (done condition 4)
  - Done 2026-11-28, on the operator's word ("merge when the full test passes"): `csis-sandbox-terraform`'s and `csis-sandbox-provisioning`'s `feature/private-playbooks-access` squashed into their `develop` and pushed, the branches kept: `c25f2c0` and `71fb499`; recorded here; `just submodules-pushed`; then Cloud-Sandbox's branch squashed into `develop` and pushed, the branch kept.
- [X] T029 Record that no release applies, unless the operator asks for one (done condition 5)
  - Done 2026-11-28: no release applies; the plan names none and the operator asked for none. `csis-sandbox-terraform` has no release since 0.0.1, and `csis-sandbox-provisioning`'s change is documentation, carried on `develop` until its next release.
- [ ] T030 Mark the spec **complete**, with the date, only when T001 to T029 are checked and quickstart step 2 has been run; until then it stays **merged** (done conditions 1 and 6)
  - Not complete: done conditions 1 to 5 hold but quickstart step 2 has not run. `spec.md` and `specs/README.md` say **merged**, 2026-11-28; this task is checked when step 2 runs and the spec is marked complete.

---

## Dependencies & Execution Order

- **Setup**: needs spec 006 merged in the unit.
- **Foundational (T003, T004)**: before any template change.
- **US1**: after Phase 2; blocks US2 and US3 (the variables, the frame).
- **US2 and US3**: after US1; T013 before T015; US3 after US2's T015 (the shared steps).
- **Polish**: after US3; T031 to T034 with T022 and T023, before T024; then T026 to T030 in order.

### Parallel Opportunities

- T005; T010 and T011; T017 and T018; T022 and T023.

---

## Implementation Strategy

1. Pin `none` (Phase 2), then the variables (US1): the MVP is that nothing changes.
2. The deploy key (US2), then the token (US3).
3. The AWS proof when it is wanted.

---

## Notes

- No credential is ever created by a task; making one is the operator's.
- Nothing in `ATTIC/` is read for any task.
