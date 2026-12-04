# Reminders

Things put aside on purpose, to come back to. Each says when it was put
aside and why, and where the details are.

## Open

- **A head node replaced on a kept EFS volume gets no `/save`**
  (2026-11-23, a finding of [spec 001](../specs/001-live-proof-on-aws/spec.md#outcome);
  `csis-sandbox-terraform`). The first boot makes the `/save` link only
  inside `if [ ! -d save ]`, that is, only on a new volume; a node booted
  on a volume an earlier node used has no link, and cloudflow's clone into
  `/save/$RUNUSER/cloudflow` fails. The volume also holds the earlier
  clone. The original had the same `if`, but cloned into its working
  directory and ran the old checkout unnoticed. To become a spec: make the
  link always, and decide what a second boot does with an existing clone.
- **The drivers are built for a kernel the image does not boot**
  (2026-11-23, a finding of spec 001; `csis-sandbox-provisioning`). The
  first boot's "Update every installed package" installed a newer kernel
  (RHEL 10.3's) without rebooting, then `efa_driver` and
  `fsx_lustre_client` were installed for the running one (RHEL 10.2's);
  `efa_driver` says so in a warning. The image boots the newer kernel by
  default, so whether the EFA and Lustre modules load on a compute node
  is not proved. The script does the same (it does not reboot). To become a spec:
  reboot, or build for the newest installed kernel, before the drivers, and
  prove it on a compute node.
- **The subscription-manager plugin is silenced before the update that
  upgrades it** (2026-11-23, a finding of spec 001;
  `csis-sandbox-provisioning`). On the first boot the update upgraded
  subscription-manager (1.30.12 to 1.30.16) after "Silence the
  subscription-manager dnf plugin" ran, and by the second apply the file
  said `enabled=1` again, so that apply changed it. Small, and in the
  script's order; to become a spec if a second apply must change nothing.
- **The first boot's own `dnf install` is not retried** (2026-11-29,
  `csis-sandbox-provisioning`'s spec 001, its research R1;
  `csis-sandbox-terraform`). The first-boot script
  (`init_template.ansible.tpl`) installs `git` and `ansible-core` with dnf
  before the playbooks run, in the first minute after the node's SSM agent
  registers, the same minute the account's patch scan ran its `dnf clean
  all` on 2026-11-27. The playbooks' package tasks now retry when that
  happens; this step does not, and a boot whose install meets the scan stops
  before the playbooks. To become a spec in `csis-sandbox-terraform`: retry
  that install a bounded number of times, as the playbooks do.
- **A package removed during rpm's own transaction is not retried**
  (2026-11-29, a finding of `csis-sandbox-provisioning`'s spec 001;
  `csis-sandbox-provisioning`). The retry matches the failure the node saw:
  dnf's `FileNotFoundError` for a downloaded package missing from
  `/var/cache/dnf/`, raised when dnf reads it again after the download (its
  signature check). A package deleted later still, after dnf has read the
  headers and while rpm installs, fails in rpm's callback instead
  (`TypeError: 'NoneType' object cannot be interpreted as an integer`,
  `python callback ??? failed`), which names no file, so it is not
  retried. Found while writing the spec's container case. To become a spec if
  it is ever seen on a node: tell that failure from others well enough to
  retry it.
- **Narrow the head node's managed policies** (2026-11-24, spec 002's
  research R2; `csis-sandbox-terraform`). The main module's default
  `managed_policies` attach `AmazonEC2FullAccess`, `AmazonS3FullAccess`,
  `AmazonFSxFullAccess`, `AmazonDynamoDBFullAccess_v2` and others to the head
  node's role (its `variables.tf` says `TODO: limit this`), so a node may write
  to any bucket, `ioos-cloud-sandbox` included. Spec 002's scoped policy on the
  build cache (`build_cache_bucket`) is written for when that list is narrowed;
  narrowing it, to what cloudflow and the playbooks use, is a spec of its own.
- **Links that leave a unit** (2026-11-17, moving day's decision 5).
  27 links in the units' own pages lead out of the unit, 25 of them to
  [MAP.md](MAP.md). They resolve where the units are checked out under
  `exportit/`; in a unit's own repository on GitHub they lead nowhere.
  Left on purpose; rewrite them when a unit is first used apart from
  Cloud-Sandbox.
- **Remove the link at `/save/$RUNUSER/Cloud-Sandbox/cloudflow`**
  (2026-11-22, spec 006). The first boot links the old checkout's path to
  cloudflow's new place, because about twenty of `csis-sandbox-configs`'
  job descriptions (`CONFIGTMPL`) and some of cloudflow's scripts and
  examples (`run_liveocean.sh`, `liveocean_fallback.sh`, `examples/cron/`)
  name it; [spec 006's research R3](../specs/006-first-boot-runs-playbooks/research.md)
  lists them. Once they name the new place, each in its own unit, the
  template's link goes.
- **Compare a node built by the playbooks with one built the old way**
  (2026-11-23, spec 001, FR-018). The live proof's stage D builds a second
  head node by the original's first boot at the units' baseline and compares
  the two; it is off by default (`compare_with_script = false` in
  `csis-sandbox-terraform`'s `proof/proof.tfvars.example`), so the last row of
  the "Not proved" table stays deferred. To attempt it, set the flag to `true`
  for a run of `csis-sandbox-provisioning`'s `docs/LIVE-PROOF.md`.
- **Releasing from a unit's own repository** (2026-11-17). Each unit's
  `release` target still says "nothing to release from exportit/". How a
  unit is released, now that it has a repository and a first tag, is not
  decided.
- **The stage 12 tasks of the `spack` role can go** (2026-11-14). Since
  [stage 12](../ATTIC/SPECS/COMPLETED/STAGE-12.md) the role removes the script's two
  settings (the install-tree padding and the Tcl modules) from the login
  user's `~/.spack` on head nodes built before stage 11, where they hold
  what the site scope holds. Once no such head node is left, its three
  stage 12 tasks and `tasks/user_scope.yml` can be deleted, with their
  tests (`tests/test_user_scope.py`, the step's parity test, and the
  container test's seeding in `converge.sh` and check in `verify.yml`).
- **Spec 007's proof on AWS** (2026-11-28, [spec 007](../specs/007-private-playbooks-access/spec.md);
  `csis-sandbox-terraform`). The first boot's deploy-key and token modes are
  proved without AWS (mocked plans, the rendered template); SC-002 (a first
  boot against a private copy, and no credential left on the node) and SC-004
  (an unreadable secret or a refused credential stopping it) are proved only
  by its quickstart's step 2, which needs a private copy of the playbooks, a
  credential in a secret, and a head node, each on the operator's word. Until
  it runs, spec 007 stays **merged**, not complete. Whether the RHEL 10 image
  carries the AWS CLI is to be seen then too (the template installs it if not).
- **The account's patch scan can take a first boot's downloads**
  (2026-11-27, a finding of [spec 004](../specs/004-spack-stack-ufs-coastal/spec.md#outcome);
  `csis-sandbox-provisioning`, and `csis-sandbox-terraform`'s first-boot
  script). The noaa account's State Manager associations run a patch scan
  as soon as a node's agent registers; its `dnf clean all` removed the
  packages `base_system`'s update had just downloaded, and the first boot
  failed one minute in. Planned as `csis-sandbox-provisioning`'s own spec
  001 (the dnf tasks retry); the first-boot script's own `dnf install` of
  `git` and `ansible-core` can meet the same race and is that unit's.
- **`spack_env` and a module root written with `$env`** (2026-11-27, a
  finding of spec 004; the collection). It took spack-stack's
  `$env/modules` literally, regenerated the module files on every run
  without saying so, and its check mode sees an `$env/install` tree as
  empty. Planned as `ansible-collection-csis-spack`'s spec 014; until it is
  released, `ufs-stack.yml` makes the module files itself, and its check
  mode on a built node over-reports (`docs/SPACK-STACK.md`).
- **No build cache for spack-stack** (2026-11-28, spec 004, FR-005;
  `csis-sandbox-provisioning`, `csis-sandbox-ops`). Every head node that
  runs `ufs-stack.yml` compiles the stack, about two hours. `sandbox-ops`'
  `spack-stack-update-mirror.sh` and `spack-stack-mirror-create.sh` push to
  the old RHEL 8 spack-stack mirror and are not replaced. To become a spec:
  a cache for the fork's environment, as spec 002 made one for the sandbox's,
  with its key and a push playbook.
- **UFS Coastal builds with Intel's classic Fortran** (2026-11-28, spec 004;
  `csis-model-ufscoastal`). Its module file sets `FC=mpiifort` and
  `I_MPI_F90=ifort`; ifort is deprecated, and the stack's own packages are
  built with oneAPI's ifx. It built (`ufs_model`), but a move to ifx, and
  whether the model runs, is not proved.
- **cloudflow's patches can go once nothing rebuilds its copy**
  (2026-12-04; this repository's `exportit/`). The nine corrections in
  [cloudflow.patches/](cloudflow.patches/) (MAP.md's "Corrections made in the
  copy") are already commits in cloudflow's own repository, and since stage
  22 made cloudflow `owned`, the acceptance tests no longer read them:
  `export-baselines` skips owned units, `export-lineage` compares with the
  original *without* patches, and `export-sync` lets the merge decide an
  owned unit's files. Two commands still apply them: `just export cloudflow`
  (recopy the unit from the original) and `just export-check source=<clone>`
  (which, unlike the others, does not skip owned units). Without the patches,
  both would report the patched files, `cluster/AWSCluster.py` among them, as
  differing from the original. To delete them: make those two skip owned
  units, or stop using them on cloudflow; then remove the directory and point
  MAP.md's table at cloudflow's commits instead of the patch files.
