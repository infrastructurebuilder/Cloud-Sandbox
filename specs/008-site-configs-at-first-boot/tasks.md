---

description: "Task list for putting the site's descriptions on the head node at first boot"
---

# Tasks: The first boot puts the site's descriptions on the head node

**Input**: Design documents from `specs/008-site-configs-at-first-boot/`

**Prerequisites**: [plan.md](plan.md), [spec.md](spec.md), [research.md](research.md), [data-model.md](data-model.md), [contracts/](contracts/), [quickstart.md](quickstart.md); **spec 007 built and merged** (its secret steps and its golden file, `tests/golden/first-boot.none.sh`)

**Done**: by the six conditions of the constitution's Development Workflow
(1.2.0): T042 to T047 are those conditions' tasks. Each task, when checked,
gets a record under it: what was done, and the evidence.

**Tests**: included, written first and seen to fail before the code they test
(principle IV; FR-007 names them).

**AWS**: tasks marked **(AWS, asked)** wait for the operator's word. The
deploy key is the operator's to make; no task makes it.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: can run in parallel (different files, no dependency on an unfinished task)
- **[Story]**: US1 (the descriptions on a new head node), US2 (the guides say where)

## Path Conventions

From the Cloud-Sandbox root: `exportit/sandbox-terraform/`
(`csis-sandbox-terraform`), `exportit/sandbox-configs/`
(`csis-sandbox-configs`), `exportit/sandbox-provisioning/`, and the units of
research R5, each committed in its own repository.

---

## Phase 1: Setup

- [X] T001 Check that spec 007 is merged in `exportit/sandbox-terraform/` (its `provisioning_access`, `aws_iam_role_policy.provisioning_secret` and `tests/golden/first-boot.none.sh` on `develop`); start `feature/site-configs-at-first-boot` with git-flow there and in `exportit/sandbox-configs/`, each clean and level with its origin
  - Done 2026-11-29: spec 007 merged in `csis-sandbox-terraform` (`c25f2c0`: `provisioning_access`, `aws_iam_role_policy.provisioning_secret`, `tests/golden/first-boot.none.sh` on `develop`); `git flow feature start site-configs-at-first-boot` in it and in `csis-sandbox-configs`, each clean and level with its origin. Cloud-Sandbox's `feature/site-configs-at-first-boot` brought level with `develop` (merged with `-X theirs`, the tree checked equal).
- [X] T002 Run `just init` in both units and the root `just test`
  - Done 2026-11-29: `just init` in both units; `just test` 45 passed (terraform) and 89 (configs); the root `just test` had passed at `c66dfa9`, the tree the branch started from.

---

## Phase 2: Foundational (pin spec 007's boot before anything changes)

- [X] T003 In `exportit/sandbox-terraform/tests/test_template.py`, add a test that the template rendered with the configs settings unset (and `provisioning_access = "none"`) still equals `tests/golden/first-boot.none.sh` (SC-002); and extend spec 007's lists there to the three new names: `NAMES` (thirteen, in `main.tf`'s order), `VALUES` and `GOLDEN_VALUES` (each `null`), and `rendered_with` (the configs unset unless a test sets them), so that the existing tests (the names `main.tf` passes, the placeholders, every value needed) hold the new ones and do not fail for the wrong reason; run `just test`: it passes now, and must keep passing
  - Done 2026-11-29: `test_with_no_configs_repository_the_first_boot_is_unchanged` (the golden file, the three unset); `NAMES` (thirteen), `VALUES` and `GOLDEN_VALUES` take the three, `null`; the golden test passed at once.

**Checkpoint**: an unset deployment's boot is pinned.

---

## Phase 3: User Story 1 - A new head node has the site's descriptions (Priority: P1) 🎯 MVP

**Goal**: three optional settings; when set, the first boot clones the site's descriptions with the deploy key, removes the key, and links them in two places.

**Independent Test**: the rendered user data and the plans, without AWS; then a head node's first boot.

### Tests first

- [X] T004 [P] [US1] Write `exportit/sandbox-terraform/tests/configs.tftest.hcl` with mocked `aws`, `random` and `local`, as [contracts/configs-at-first-boot.md](contracts/configs-at-first-boot.md)'s table: unset, `length(aws_iam_role_policy.configs_secret) == 0`; set (an SSH URL, a tag, an ARN), one policy whose only action is `secretsmanager:GetSecretValue` and only resource that ARN; `configs_repo` without `configs_version` fails on `var.configs_version`; without `configs_secret_arn` fails on `var.configs_secret_arn`; an HTTPS `configs_repo` fails on `var.configs_repo`; with spec 007's `provisioning_access = "deploy_key"` and its ARN set as well, exactly two secret policies, each allowing `secretsmanager:GetSecretValue` on its own ARN only, and no wider grant (FR-005; the analysis of 2026-11-28); a pytest wrapper in `tests/test_plan.py` expecting the runs to pass
  - Done 2026-11-29: `tests/configs.tftest.hcl`, run by `test_plan.py`'s `test_the_configs_settings_plan_as_their_contract_says`: unset, no policy and nothing cloned; set, one policy, one statement, that action and that ARN, 007's policy not made, the user data naming the repository and tag; with 007's `deploy_key` as well, two policies, each on its own ARN; without the tag, without the ARN, and with an HTTPS repository, the plan fails on the variable named.
- [X] T005 [P] [US1] In `exportit/sandbox-terraform/tests/test_template.py`, add: rendered with the three set, the text has, in this order, cloudflow's clone, `set +x`, a `mktemp -d` under `/run` handed to `$RUNUSER` (0700), `get-secret-value --secret-id <arn>` written to a file there (0600), GitHub's host keys for `github.com` and `[ssh.github.com]:443`, `StrictHostKeyChecking=yes`, the clone as `$RUNUSER` at the tag into `/save/$RUNUSER/sandbox-configs`, the directory removed, `set -x`, the four links (`/save/$RUNUSER/cloudflow/src/job.configs`, `…/cluster.configs`, `/save/$RUNUSER/Cloud-Sandbox/job.configs`, `…/cluster.configs`), the two lines added to cloudflow's `.git/info/exclude`, then spec 007's block (with `provisioning_access` set as well: this block's `set -x` before 007's `set +x`), then the playbooks' fetch; a `trap` removing this block's own directory (`CONFIGS_ACCESS`, not 007's `ACCESS`), cleared with `trap - EXIT` once the key is removed and before 007's block sets its own (research R3, "Beside spec 007's block"); GitHub's host keys the same six as 007's block, the two lists equal; no `accept-new`; "Fetching the site's descriptions FAILED" followed by `exit 1`; the ARN present and no key material; and the kept-volume case of the spec's Edge Cases: the clone skipped when `/save/$RUNUSER/sandbox-configs` is a clone of `configs_repo` at `configs_version` (the links still made), and a line naming the path and what was found, then `exit 1`, when it is anything else
  - Done 2026-11-29: `test_with_a_configs_repository_the_key_is_read_used_and_removed_then_the_links` (the order of the contract, through the playbooks' clone; the `CONFIGS_ACCESS` trap; no `accept-new`; no key text; the failure line and `exit 1`); `test_on_a_kept_volume_a_clone_at_the_tag_is_kept_and_anything_else_stops`; `test_with_spec_007s_key_too_this_block_comes_first_and_keeps_its_own_trap` (008's trap set and cleared before 007's is set; no `set -x` between 007's `set +x` and `ansible-pull`; 007's block names no `CONFIGS_ACCESS`); `test_both_blocks_pin_the_same_github_host_keys`; and `bash -n` of the rendering.
- [X] T006 [P] [US1] Write `exportit/sandbox-terraform/tests/test_links.py`: in a temporary directory, the node's tree of research R2 (`save/u/cloudflow/src/cloudflow`, the `Cloud-Sandbox/cloudflow` link, `save/u/sandbox-configs/{job,cluster}.configs/<file>`), made by the same `ln -s` lines the rendered template holds (read from the rendering, with `$RUNUSER` and `/save` mapped into the directory); a program started in the `Cloud-Sandbox/cloudflow` link opens `../job.configs/<file>` and `../cluster.configs/<file>` and reads them, and `Cloud-Sandbox/job.configs/<file>` reads too
  - Done 2026-11-29: `tests/test_links.py`: the node's tree in a temporary directory, made by the rendering's five `ln -s` lines with `/save/$RUNUSER` mapped into it; a Python program started in the `Cloud-Sandbox/cloudflow` link reads `../job.configs/site.json` and `../cluster.configs/site.json`, and `Cloud-Sandbox/job.configs/site.json` reads too.
- [X] T007 [US1] Run `just test` and see T004 to T006 fail for the right reason (the variables, the policy and the block are missing), recording which failed
  - Done 2026-11-29: ten failed, for the right reasons: no `aws_iam_role_policy.configs_secret`, no such variables, the template without the block, and the template tests' names three short.

### Implementation

- [X] T008 [US1] In `exportit/sandbox-terraform/variables.tf`, add, as [data-model.md](data-model.md) says: `configs_repo` (string, `null`; "when set: SSH form, `git@github.com:<owner>/<repo>.git` or `ssh://git@ssh.github.com:443/<owner>/<repo>.git`"), `configs_version` (string, `null`; "required when `configs_repo` is set: a tag"), `configs_secret_arn` (string, `null`; "required when `configs_repo` is set: `arn:aws:secretsmanager:…`"), each validation's message naming the variable (research R1)
  - Done 2026-11-29: `configs_repo` (null; validated to GitHub's SSH form), `configs_version` (required with it), `configs_secret_arn` (required with it, a Secrets Manager ARN).
- [X] T009 [US1] In `exportit/sandbox-terraform/main.tf`, pass the three to the template, and add `aws_iam_role_policy.configs_secret` with `count = var.configs_repo == null ? 0 : 1`, allowing only `secretsmanager:GetSecretValue` on `var.configs_secret_arn`, beside spec 007's `provisioning_secret` (research R6); pass the same three in `proof/proof.tf`'s copy of the `templatefile()` call, which `tests/test_proof.py` holds equal to `main.tf`'s; and in the Justfile's `render-first-boot`, add `configs_repo = null, configs_version = null, configs_secret_arn = null`, so that it still renders
  - Done 2026-11-29: `main.tf` passes the three, and `aws_iam_role_policy.configs_secret` (`count` 0 when unset) allows `secretsmanager:GetSecretValue` on that ARN only, beside 007's; `proof/proof.tf`'s copy of the call passes them too; `render-first-boot` passes them as `null`.
- [X] T010 [US1] In `exportit/sandbox-terraform/init_template.ansible.tpl`, after cloudflow's clone and spec 006's link and **before spec 007's block** (so that its `set -x` comes before 007's `set +x`, which must stay in force until after `ansible-pull`), a `%{ if configs_repo != null ~}` block, its directory in `CONFIGS_ACCESS` and its `trap` cleared once the key is removed (research R3, "Beside spec 007's block"), as research R3 and R4 say: the AWS CLI installed unless `aws --version` answers (shared with spec 007's condition), `set +x`, the directory under `/run` for `$RUNUSER`, its `trap`, the secret read to a file, the known-hosts file, the clone as `$RUNUSER` with `GIT_SSH_COMMAND` and the tag, the failure line and `exit 1`, the directory removed, `set -x`, the four links, the two `exclude` lines; before the clone, the kept-volume check of the spec's Edge Cases (an existing clone at the tag kept, anything else stopping the boot with a line naming the path); and the template's header names the three new values
  - Done 2026-11-29: the block right after spec 006's link and before spec 007's: `set +x`; the AWS CLI unless `aws --version` answers; the kept-volume check (a clone of `configs_repo` at `configs_version` kept, anything else stopping the boot, nothing overwritten); otherwise `CONFIGS_ACCESS` under `/run` (0700, `$RUNUSER`'s) and its trap, the key read with the region from its ARN under `umask 077`, the same six pinned host keys, the clone as `$RUNUSER` through `sudo -u $RUNUSER env GIT_SSH_COMMAND=…` at the tag, the failure lines and `exit 1`, the directory removed and the trap cleared; `set -x`; the four links (`ln -sfn`); `/src/job.configs` and `/src/cluster.configs` in cloudflow's `.git/info/exclude`, once.
- [X] T011 [US1] Run the unit's `just test` and `just full-test`: T003 to T006 pass
  - Done 2026-11-29: the unit's `just test` (53 passed) and `just full-test` (5 slow tests passed): T003 to T006 pass, and spec 007's tests still.
- [X] T012 [P] [US1] In `exportit/sandbox-terraform/DEPLOYMENT.md`, beside spec 007's section on the playbooks' credential: the three settings; how to make the deploy key (`ssh-keygen -t ed25519`), add its public half to `csis-sandbox-configs` as a read-only deploy key, put its private half in a new Secrets Manager secret with the sandbox's prefix under the account's default key, name its ARN, and replace it; that without it the site's descriptions are not on the node (FR-008)
  - Done 2026-11-29: `DEPLOYMENT.md` step 11, "The site's own descriptions": the three settings in step 4's table and the step's own; making the key (`ssh-keygen -t ed25519`), adding its public half to `csis-sandbox-configs` read-only, keeping its private half in a secret with the deployment's prefix from a file, the KMS note; what the first boot does, the kept volume; replacing the key; that without it the descriptions are not on the node.
- [X] T013 [P] [US1] In `exportit/sandbox-terraform/README.md`'s first-boot section, the clone of the site's descriptions, its key, and the two places of the links (FR-008)
  - Done 2026-11-29: the README's first-boot section: the clone, its read-only deploy key in its own secret, the two places of the links, and that without the key they are not on the node.
- [X] T014 [P] [US1] In `exportit/sandbox-terraform/proof/proof.tfvars.example`, the three settings, commented out, saying what they need
  - Done 2026-11-29: `proof/proof.tfvars.example`: the three, commented out, with what each needs.
- [X] T015 [US1] Commit `csis-sandbox-terraform`'s work on its branch; record it here; run the root `just test` and `just full-test`
  - Done 2026-11-29: the units' work committed on their branches and recorded here (`e1ab203`); the root `just test` and `just full-test` passed, 16 targets, the lineage check and the sync rehearsal (9 of 9) among them.
- [X] T016 [US1] On the operator's word only: finish `csis-sandbox-terraform`'s branch into its `develop` and push; record its commit (the AWS steps use it)
  - Done 2026-11-29, on the operator's word ("merge both and tag 0.0.2 when the full test passes"): `csis-sandbox-terraform`'s branch squashed into `develop` and pushed, the branch kept: `50a0062`.
- [X] T017 [US1] On the operator's word only: tag `csis-sandbox-configs`' `develop` as `0.0.2` and push (research R7); record the commit
  - Done 2026-11-29, on the same word: `csis-sandbox-configs`' branch (its README, T031) squashed into `develop` and pushed, the branch kept (`8f132df`), and `develop` tagged `0.0.2` and pushed: the descriptions after spec 005's split, with the README saying the repository is private and read with the deploy key.
- [X] T018 [US1] The operator makes the deploy key on the local machine and adds its public half to `csis-sandbox-configs` as read-only (GitHub's settings); record that it was done and its fingerprint, never the key
  - Done 2026-11-29, by the operator: the key made on the local machine (ed25519) and its public half added to `infrastructurebuilder/csis-sandbox-configs` as a read-only deploy key (`gh repo deploy-key add`, no `--allow-write`), titled "csis sandbox first boot, read-only (spec 008)"; fingerprint `SHA256:kh28OHa72y9KiJBuUq5bKRkV+Te5BJWe5jOPhOoCQiw`. The private half stays with the operator until T019.
- [X] T019 [US1] **(AWS, asked)** The secret: its private half put in a new Secrets Manager secret by the operator, or by the agent from the file on the operator's word (`--secret-string file://…`, never on a command line); record its name, not its ARN in a repository
  - Done 2026-11-29, by the operator, on the local machine: `aws secretsmanager create-secret --name csis-sandbox-configs-deploy-key --secret-string file://…` in us-east-2, under the account's default key, tagged `Project=CSIS-Sandbox-Configs`, the private half read from its file; its ARN ends `:secret:csis-sandbox-configs-deploy-key-EWcjx8` (the account's number is kept out of the repository; the ARN goes only into the proof's `proof.tfvars`, which is never committed).
- [ ] T020 [US1] **(AWS, asked)** A head node, as spec 001's tasks T017 to T022 (its stages A and B), with `configs_repo`, `configs_version` (`0.0.2`) and `configs_secret_arn` in `proof.tfvars`. A first boot that fails at `base_system`'s package update with a downloaded RPM missing from dnf's cache is the account's patch scan (spec 004's T017; `csis-sandbox-provisioning`'s spec 001), not this spec's: the node is replaced as LIVE-PROOF.md's box B2 says, and the failure recorded
- [X] T021 [US1] On the node: the boot's recap `failed=0`; `/save/$RUNUSER/sandbox-configs` at `0.0.2`; from `/save/$RUNUSER/Cloud-Sandbox/cloudflow`, `ls ../job.configs/` and a Python `open('../cluster.configs/<a site file>')` reach the site's files; `Cloud-Sandbox/job.configs/<file>` too; cloudflow's `git status` clean (SC-001, SC-004)
  - Done 2026-11-29 on `i-04ea202ecb7da5e3b` (first boot 13:58 to 14:21 UTC, 23 minutes): the recap `ok=164 changed=65 failed=0`, "left for LIVE-PROOF.md's stage C", no FAILED line; `/save/ec2-user/sandbox-configs` a clone of `git@github.com:infrastructurebuilder/csis-sandbox-configs.git` at `0.0.2`, clean, owned by `ec2-user`; the four links, `ec2-user`'s, to its `job.configs` and `cluster.configs`; from `/save/ec2-user/Cloud-Sandbox/cloudflow` (whose real directory is `cloudflow/src/cloudflow`), `ls ../job.configs/ ../cluster.configs/` lists the site's files, and Python opens `../cluster.configs/NOS/ucla-roms.config` (573 bytes) and `../job.configs/NOS/test.liveocean.cas7_t0_x4b.hindcast` (639 bytes), and the absolute `Cloud-Sandbox/job.configs/…` too (SC-001, SC-004); cloudflow's `git status` empty, its `.git/info/exclude` holding `/src/job.configs` and `/src/cluster.configs`; no `/run/configs-access.*` or `/run/playbooks-access.*` left.
- [X] T022 [US1] A search of the node for the key's text (`grep -rF` of a line of the private key, given by the operator as a file and never shown, over `/`, `/run`, the cloud-init logs and the EFS volume): nothing found (SC-003)
  - Done 2026-11-29, both ways, on the operator's choice: (1) every file on `/` (the EFS volume and `/run` included) holding private-key text, 44, the 14 keys among them identified by `ssh-keygen -y` and none with the deploy key's fingerprint (the host keys, `ec2-user`'s MPI key, RHUI's, `fwupd`'s, DKMS's, a Tornado test key); no private-key text in `/root/setup.log`, the cloud-init logs, `/var/log/messages` or the journal; (2) the key's own text, without sending it: the SHA-256 of each base64 line of its private half, taken on the local machine from the operator's file and never shown, sent to the node, and every token of 20 characters or more of every file on `/` (180,435 files read) and of the journal hashed and compared: **nothing matched** (SC-003). A first run matched `/etc/ssh/ssh_host_ed25519_key` on the first line, which is OpenSSH's fixed header for any unencrypted ed25519 key, not key material; the second run left it out, with the 6-character last line. The hashes were removed from the node and the scratchpad after.
- [X] T023 [US1] **(AWS, asked)** The node removed as spec 001's tasks T031 to T035 (stage E); the secret and the deploy key kept unless the operator says otherwise
  - Done 2026-11-29, on the operator's word ("remove the node"): the boot's logs copied first to `$HOME/csis-site-configs-node/logs` (`/root/setup.log`, `cloud-init-output.log`); workspace `site-configs-node` (E1); the destroy planned, its list exactly the 24 the apply made, and applied, 24 destroyed, 15:02 UTC (E2); no image or snapshot, stage C not run (E3); nothing tagged `CSIS-Site-Configs-Node` left, the key pair gone, the tagging index's two lagging entries terminated or not found (E4); the VPC, subnets and route tables as they were, every subnet's free addresses as before (E5). The secret `csis-sandbox-configs-deploy-key` and the deploy key kept, for the deployments that follow (research R9).

**Checkpoint**: a new head node has the site's descriptions where the guides look.

---

## Phase 4: User Story 2 - The run guides say where the descriptions are (Priority: P2)

**Goal**: every guide that names the old relative paths carries the note of FR-006, each in its own unit, the commands left as they are.

**Independent Test**: a search of the units for `../job.configs/` and `../cluster.configs/` finds only guides that carry the note (SC-004).

- [X] T024 [P] [US2] In `csis-cloud-sandbox` (`exportit/cloud-sandbox/`), `CLOUD_SANDBOX_MODEL_INTEGRATION_TEMPLATE.md`: the note (research R5), committed on a branch of that unit
  - Done 2026-11-29: `csis-cloud-sandbox` `6a1e313` on `feature/site-configs-at-first-boot`: the note before step 12's command; `just test` passes.
- [X] T025 [P] [US2] In `cloudflow` (`exportit/cloudflow/`), `docs/CLOUDFLOW_MODEL_EXECUTION_INSTRUCTIONS.md` and `docs/CLOUDFLOW_PYTHON_MODEL_EXECUTION_INSTRUCTIONS.md`: the note, committed on a branch of that unit
  - Done 2026-11-29: `cloudflow` `884b514`: spec 005's note in both guides, which said spec 008 "is to put them on the node", now says where they are on a head node and what it needs; `just test` passes (210).
- [X] T026 [P] [US2] In `csis-model-liveocean` (`exportit/model-liveocean/`), `LIVEOCEAN-MODEL.md` and `README`: the note, committed on a branch of that unit
  - Done 2026-11-29: `csis-model-liveocean` `7548e10`: the note in `LIVEOCEAN-MODEL.md` and `README` (plain text there), before the example.
- [X] T027 [P] [US2] In `csis-model-nosofs` (`exportit/model-nosofs/`), `NOSOFS-MODELS.md`: the note, committed on a branch of that unit
  - Done 2026-11-29: `csis-model-nosofs` `9d7aa07`: the note before the configuration paths.
- [X] T028 [P] [US2] In `csis-model-secofs` (`exportit/model-secofs/`), `README.md`: the note, committed on a branch of that unit
  - Done 2026-11-29: `csis-model-secofs` `7c5170a`.
- [X] T029 [P] [US2] In `csis-model-ucla-roms` (`exportit/model-ucla-roms/`), `README`: the note, committed on a branch of that unit
  - Done 2026-11-29: `csis-model-ucla-roms` `129e902`.
- [X] T030 [P] [US2] In `csis-model-ufscoastal` (`exportit/model-ufscoastal/`), `README`: the note, committed on a branch of that unit
  - Done 2026-11-29: `csis-model-ufscoastal` `11a6cdf`.
- [X] T031 [P] [US2] In `csis-sandbox-configs` (`exportit/sandbox-configs/`), `README.md`: the note, and that the repository is private and head nodes read it with the deploy key (FR-008), on its branch
  - Done 2026-11-29: `csis-sandbox-configs` `c7859db`: the README opens with the repository being private, read at first boot with a read-only deploy key kept in its own secret, the three settings, and that without the key the descriptions are not on the node; and the note before the command.
- [X] T032 [US2] Search every unit again for `../job.configs/` and `../cluster.configs/` in Markdown and `README*` files: each file found carries the note; any new one found is given it, recorded (SC-004); run each changed unit's `just test`
  - Done 2026-11-29: the search again, every unit, Markdown and `README*`: the ten guides of research R5, each with the note, and one more, `csis-sandbox-terraform`'s new step 11, which is the note's source; each unit's `just test` passed.

The note, in each: on a head node, these paths reach the site's descriptions
in `/save/$RUNUSER/sandbox-configs` through links the first boot makes, and
only when the deployment set `configs_repo` and its deploy key
(`csis-sandbox-terraform`'s `DEPLOYMENT.md`).

---

## Phase 5: Polish & Cross-Cutting Concerns

- [X] T033 [P] In `exportit/sandbox-provisioning/DEPLOYMENT.md`, "What happens at first boot": the clone of the site's descriptions, its key, and that without it they are not on the node (FR-008), committed in `csis-sandbox-provisioning` on a branch
  - Done 2026-11-29: `csis-sandbox-provisioning` `d6d8e32` on `feature/site-configs-at-first-boot`: "What happens at first boot" names the clone, its key and secret, and that without it the descriptions are not on the node; `just test` passes.
- [X] T034 [P] In `exportit/MAP.md`'s `sandbox-terraform` first-boot section: the settings, the key, the clone and the two places of the links (FR-008)
  - Done 2026-11-29: `MAP.md`'s `sandbox-terraform` first-boot section: the settings, the key, the clone before spec 007's block, the two places of the links, the kept volume.
- [X] T035 [P] In `specs/README.md`, set 008's state
  - Done 2026-11-29: 008's row says in progress, implemented without AWS, the key it needs and where it is made, and what waits for the operator.
- [X] T036 Search the places FR-008 lists for `configs_secret_arn` and "deploy key": each one says the key is needed, and how it is made and kept (SC-005)
  - Done 2026-11-29: each place FR-008 lists (`csis-sandbox-terraform`'s `DEPLOYMENT.md` and README, `csis-sandbox-configs`' README, `csis-sandbox-provisioning`'s `DEPLOYMENT.md`, the run guides, `MAP.md`, `specs/README.md`) names `configs_secret_arn` or the deploy key and points to step 11 (SC-005).
- [X] T037 Commit the units' last changes on their branches; record the submodules here; run `just constitution-check`
  - Done 2026-11-29: every unit's work committed on its `feature/site-configs-at-first-boot`, clean: `csis-cloud-sandbox` `6a1e313`, `cloudflow` `884b514`, `csis-model-liveocean` `7548e10`, `-nosofs` `9d7aa07`, `-secofs` `7c5170a`, `-ucla-roms` `129e902`, `-ufscoastal` `11a6cdf`, `csis-sandbox-provisioning` `d6d8e32`; `csis-sandbox-terraform` (`50a0062`) and `csis-sandbox-configs` (`8f132df`) merged already; all recorded here as the submodules; `just constitution-check`: the shared part (2.1.0), `CLAUDE.md` and `LICENSE` agree in every unit.
- [X] T038 Run the root `just test`
  - Done 2026-11-29: the root `just test`, as the first part of T039's run, passed.
- [X] T039 Run the root `just full-test`
  - Done 2026-11-29: the root `just full-test` passed, 16 targets, the lineage check and the sync rehearsal (9 of 9) among them.
- [X] T040 In `specs/008-site-configs-at-first-boot/spec.md`, an **Outcome** section: the date, the clone and the links seen on the node, the key search's result, the guides changed; no identifiers
  - Done 2026-11-29: `spec.md`'s **Outcome** (the settings, the proof's evidence for SC-001 to SC-005, what stays, the one non-finding) and its **Status** line; no account number, address or key text in it.
- [X] T041 Re-read [quickstart.md](quickstart.md) against what was run; correct it if a step differed
  - Done 2026-11-29: step 5 now says how the key's text is searched for without leaving the local machine (by fingerprint, and by the hashes of its lines, the fixed header left out), as T022 did; the other steps ran as written.
- [X] T042 Run `/speckit-converge` on `specs/008-site-configs-at-first-boot/`; record that it appended nothing, or carry out what it appended (done condition 2)
  - Done 2026-11-29: the first run found FR-001 to FR-008 and SC-001 to SC-005 met in the code and on the node, the kept-volume case and spec 007's order held by tests, and one gap: the data model naming the key's directory `/run/tmp.*`, appended as Phase 6, T048, and done. The second run, after T048, appended nothing: **converged**.
- [X] T043 Walk `specs/008-site-configs-at-first-boot/quickstart.md`, each step with its evidence from the tasks above (done condition 3)
  - Done 2026-11-29: step 1, the unit's and the root's `just test` and `just full-test` (T011, T038, T039); step 2, the search for the old paths (every guide carries the note, T032) and for `configs_secret_arn` and "deploy key" in FR-008's places (T036); step 3: the tag (T017), the key and its secret (T018, T019), the head node (T020), the clone and the paths on it (T021), the search for the key (T022, by the method step 5 now gives), the removal (T023).
- [X] T044 On the operator's word only: finish every unit's branch (`csis-sandbox-terraform` if not done at T016, `csis-sandbox-configs`, `csis-sandbox-provisioning`, and the units of T024 to T030) into its `develop` and push, record their commits, then squash Cloud-Sandbox's branch into `develop` and push, with `just submodules-pushed` first (done condition 4)
  - Done 2026-11-29, on the operator's word ("merge when the full test passes"): each unit's `feature/site-configs-at-first-boot` squashed into its `develop` and pushed, the branch kept: `csis-cloud-sandbox` `94c5654`, `cloudflow` `9333b82`, `csis-model-liveocean` `d9d33ee`, `-nosofs` `0e40012`, `-secofs` `33ae1b7`, `-ucla-roms` `7c40b8d`, `-ufscoastal` `15e13fb`, `csis-sandbox-provisioning` `0212c4c` (`csis-sandbox-terraform` `50a0062` and `csis-sandbox-configs` `8f132df` at T016 and T017); recorded here; `just submodules-pushed`; Cloud-Sandbox's branch squashed into `develop` and pushed, the branch kept.
- [X] T045 Record the release: `csis-sandbox-configs` `0.0.2` (T017), cut on the operator's word; no other release applies unless the operator asks (done condition 5)
  - Done 2026-11-29: the release is `csis-sandbox-configs` `0.0.2` (`8f132df`), tagged and pushed on the operator's word at T017; no other release applies: `csis-sandbox-terraform` has made none since 0.0.1, and the other units' changes are notes in their guides.
- [X] T046 Record that the secret and the deploy key are kept, with what they are for, in the outcome and in `exportit/REMINDERS.md` if anything about them is left to do
  - Done 2026-11-29: the secret `csis-sandbox-configs-deploy-key` and the read-only deploy key are kept, with what they are for, in the Outcome; nothing about them is left to do, so no reminder. Replacing the key is `csis-sandbox-terraform`'s `DEPLOYMENT.md`, step 11.
- [X] T047 Mark the spec **complete**, with the date, only when T001 to T046 are checked (done conditions 1 and 6)
  - Done 2026-11-29: T001 to T046 and T048 checked, each with its record; `spec.md` and `specs/README.md` say **complete**.

---

## Dependencies & Execution Order

- **Setup**: needs spec 007 merged in `csis-sandbox-terraform`.
- **Foundational (T003)**: before any template change.
- **US1**: after Phase 2; T004 to T006 before T008; T008 to T010 in order; T016 before any AWS task; T017 to T019 before T020; T020 to T023 in order.
- **US2**: independent of US1's code and of AWS; can run alongside it; T032 after T024 to T031.
- **Polish**: after US1 and US2; T033 to T036 before T037; then T037 to T047 in order.

### Parallel Opportunities

- T004, T005 and T006; T012, T013 and T014; T024 to T031 (eight units); T033, T034 and T035.

---

## Implementation Strategy

1. Pin spec 007's boot (Phase 2), then the settings, the policy, the block and their tests (US1): the MVP, provable without AWS.
2. The notes in the guides (US2), alongside.
3. The tag, the key, the secret and one head node, each on the operator's word.

---

## Notes

- The deploy key's private half is never in a repository, a variable, a command line or a log; the operator makes it.
- Nothing in `ATTIC/` is read for any task.

## Phase 6: Convergence

- [X] T048 In `specs/008-site-configs-at-first-boot/data-model.md`'s "On the head node", name the key's directory as the template makes it, `/run/configs-access.*`, not `/run/tmp.*`, per plan: data model (partial)
  - Done 2026-11-29: `data-model.md` names `/run/configs-access.*`.
