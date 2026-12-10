# Developing exeslim

This file is for people and agents working on the repo. `AGENTS.md` is not
addressed to you: it is exeuntu's agent context with exeslim's sections
appended, and the Dockerfile copies it into the image as
`~/.config/shelley/AGENTS.md` for agents running on VMs booted from exeslim.
Edit it only to change what those agents are told, and only below exeuntu's
lines.

## exeuntu is upstream

This repository's history starts at exeuntu's commits, and exeuntu is merged in
from time to time:

```sh
git remote add upstream https://github.com/boldsoftware/exeuntu.git   # once
git pull --ff-only origin main   # first, see below
git fetch upstream
git merge upstream/main
```

Bring `main` up to date with `origin/main` before merging upstream. Dependabot
commits to `origin/main`, and a local `main` behind it cannot push; catching up
then takes another merge, because rebasing would redo the upstream merge and
its conflict resolutions.

The diff against exeuntu reads as deletions plus a few appended files. Keep it
that way:

- The `Dockerfile` is exeuntu's text with lines deleted. Do not reorder,
  reformat or reword what survives, since a cosmetic change is a merge conflict
  every time upstream touches that line. Edit a surviving line only where
  deleting requires it (words dropped from a package list, a `&& \`
  continuation, a comment whose other half described something removed) or where
  the image needs it in place: the `FROM` digest pin, `--no-install-recommends`,
  and the locale and apt cleanup steps inside exeuntu's first `RUN`. exeslim's
  other additions (the hardening drop-in, `svc-exec`, nss-systemd, `LANG`, the
  OCI labels) are blocks between exeuntu's, not edits inside them.
- `Dockerfile.exeuntu26` is exeuntu's file of that name, exeuntu on Ubuntu
  26.04, cut by the same rules, and builds exeslim26. It keeps upstream's name
  so that a merge carries upstream's 26.04 changes into it. Its cuts and
  exeslim's blocks match the `Dockerfile`'s, so a change to one goes in the
  other, unless it is about one release only: 26.04's `t64` package names and
  `unminimize` are cut like the rest of their lines, while classic sudo, the
  masked `tmp.mount` and the disabled ssh generator are platform wiring and
  stay. `diff` each file against its upstream: the two diffs differ only in
  upstream's own 26.04 changes, the `FROM` pin and the labels.
- Files exeuntu also has stay at exeuntu's path and content: `init-wrapper.sh`,
  `exe-setup.service`, `tmpfiles-tmp.conf`, `tmpfiles-shelley.conf`,
  `fstrim-timer.conf`, `shelley.service`, `shelley.socket`,
  `distrust-emudhra.sh`, `LICENSE`, the head of `AGENTS.md`, and the `Makefile`
  with its target and image renamed to exeslim's and the `check` target
  appended. If one must differ, say why in the commit.
- `README.md` is exeslim's own, at upstream's path. A conflict there is upstream
  editing its README: keep exeslim's (`git checkout --ours README.md`) and port
  only facts about platform wiring.
- exeslim's own files live where exeuntu has nothing: `image/`, `examples/`,
  `docs/`, `ci/`, `.github/`, `.hadolint.yaml`, `.gitignore`,
  `Dockerfile.shelley*`, `Dockerfile.exeuntu26.shelley*`.

Merge only when some upstream change reaches exeslim's tree, including
upstream deleting a file exeslim kept. If every new upstream commit touches
only what exeslim removed, do not merge: the next merge that changes something
brings those commits along.

Resolving a merge: a conflict in the `Dockerfile` or `Dockerfile.exeuntu26` is
upstream changing a line exeslim deleted or its neighbour. Keep the deletion
unless the change is platform wiring exe.dev depends on, in which case port it,
in exeslim's own terms if the base lacks the tool upstream uses (the git
identity include is written without git), and to the other file too unless it
is about one release only. A modify/delete conflict is upstream touching a file
exeslim removed (`cli/`, `pi-extension/`, the installers, `.clabot`): `git rm`
it again. `AGENTS.md` conflicts when upstream changes its head: take upstream's
head and keep exeslim's sections below it. A `Makefile` conflict is upstream
changing a line exeslim renamed: take the change and keep the exeslim name and
tag. Then build and run the checks below.

Deliberately not carried over, so do not port them back: the agents, their
installers and their config directories, Go, uv, DuckDB, gh, Docker, Tailscale,
nginx, the MOTD, the terminfo, `unminimize`, `locales-all`, `ENV EXEUNTU=1`
(nothing in exeuntu reads it, and this image is not exeuntu), and `.clabot`,
upstream's CLA bot config. Also absent: `openssh-server`, since exe.dev supplies
its own sshd from `/exe.dev/bin`, and a firewall, since nothing listens on the
network interface and exe.dev reaches the VM over VSOCK and loopback (the
Shelley variants' one rule is between local users, not the network).

## Facts that live in several places

When you change one, update the others:

- The hardening profile: `image/svc-hardening.conf`, the rules in
  `deploying.md`, and the three rules `AGENTS.md` repeats (the `svc-` name, no
  `User=`, no secrets in `Environment=`).
- `svc-exec`: `image/svc-exec.sh`, the `HOME` bullet in `deploying.md`, and its
  check in `ci/check-image.sh`.
- `deploying.md` on the VM: the `Dockerfile` copies it to
  `/usr/share/doc/exeslim/deploying.md`, `AGENTS.md` points agents there, and
  `ci/check-image.sh` checks both. `AGENTS.md` keeps only what every session
  needs, and anything about writing a service goes in `deploying.md`.
- The two image lines: exeslim's `Dockerfile` and `Dockerfile.shelley*`, and
  exeslim26's `Dockerfile.exeuntu26` and `Dockerfile.exeuntu26.shelley*`, see
  above. Each 26.04 Shelley file is its 24.04 twin with exeslim26's names,
  except that `Dockerfile.exeuntu26.shelley-full` leaves out the eMudhra
  distrust and `libnss3-tools`, as exeuntu26 does. The line's name and
  Dockerfile are chosen in `ci/lib.sh`, and the workflow's matrix lists both.
- The Shelley variants' packages: `Dockerfile.shelley`,
  `Dockerfile.shelley-full` and its header, their exeslim26 twins, the check
  in `ci/check-shelley.sh`, and the Shelley section of `README.md`.
- The Shelley guard: `image/shelley-guard.nft`, which holds the reasons, and the
  sentences that point to it in `README.md`, `deploying.md` and `AGENTS.md`. CI
  reads the UID range from the rule.
- The git identity include: `/etc/gitconfig` written in the `Dockerfile`, its
  check in `ci/check-shelley.sh`, and the sentence in `README.md`.
- The golang build image, pinned by patch version and digest in
  `examples/hello/Dockerfile` and `ci/sandbox-probe/Dockerfile`, and Dependabot
  bumps both in one pull request.
- The hello example's Dockerfile: `examples/hello/Dockerfile` and its copy in
  `deploying.md`, which names no Go version so that a Dependabot bump of the
  example does not touch it.

## Checking a change locally

First `hadolint Dockerfile* */*/Dockerfile` and `shellcheck -x ci/*.sh`, which
is what CI runs before it builds. CI lints a recursive `Dockerfile*`, so a new
Dockerfile needs no workflow change. The glob skips hidden directories, so keep
Dockerfiles out of `.github/`. `.hadolint.yaml` lists the rules this repository
ignores and why. A rule that is wrong for one instruction gets a
`# hadolint ignore=` comment above that instruction, with the reason above it. A
finding in one of exeuntu's lines in the `Dockerfile` or `Dockerfile.exeuntu26`
is handled in `.hadolint.yaml`, not by editing the line.

Then `make check`, which runs what CI runs, on images tagged `dev`:

```sh
ci/build.sh dev            # base, hello, shelley, shelley-full
ci/check-image.sh dev      # the base, and hello booted on it
ci/check-shelley.sh dev    # the variants, shelley-full booted
```

`make check26` does the same for exeslim26: each script reads `EXESLIM`,
`exeslim` by default or `exeslim26`, as in
`EXESLIM=exeslim26 ci/build.sh dev`, and CI runs once for each.
`ci/build.sh dev base hello` builds only what `ci/check-image.sh` needs. CI
differs in the tag, in `DOCKER_DEFAULT_PLATFORM=linux/amd64`, in
`BUILDX_NO_DEFAULT_ATTESTATIONS=1`, and in taking the revision and created
labels from the run rather than from `HEAD` and the clock (see
`.github/workflows/build.yml`). A check that boots a container removes it when
it exits, after dumping its journal if the check failed. `make run` boots the
image under Docker with systemd as PID 1.

## Validating the hardening profile

CI runs `systemd-analyze security --offline=true --threshold=20` on the hello
example's unit inside the built image, so a configuration regression fails the
build, and boots hello under Docker. Neither shows that exe.dev's kernel
enforces what systemd configures, and several of these settings are silently
disabled on a kernel or architecture that lacks them. That was last checked by
hand on 2026-10-11, from inside a `svc-` unit on an exe.dev VM. Repeat it when
the drop-in gains a setting or exe.dev changes its kernel.

CI also runs `ci/sandbox-probe` in a `svc-` unit: the seccomp and Landlock
system calls must pass the filter, and a Landlock ruleset must refuse a read.
That proves the filter, and Landlock on the runner's kernel only. On a runner
without Landlock the probe prints `landlock unavailable` and the step warns
instead of failing. On an exe.dev VM the probe last passed on 2026-11-15, with
Landlock ABI 6. Repeat it when exe.dev changes its kernel:

```sh
docker build --platform linux/amd64 -o probe ci/sandbox-probe
scp probe/sandbox-probe <vm>.exe.xyz:
ssh <vm>.exe.xyz 'sudo install -m 0755 sandbox-probe /usr/local/bin/ &&
  sudo systemd-run --quiet --wait --pipe --collect --unit=svc-sandbox-probe \
    sh -c "/usr/local/bin/sandbox-probe || true";
  sudo rm -f /usr/local/bin/sandbox-probe; rm -f sandbox-probe'
```

It must end with `landlock enforced`. Ending with `landlock unavailable` means
the VM's kernel has no Landlock. Otherwise it names the call that failed and
whether the filter or the kernel refused it. The `|| true` keeps the profile
from restarting a failed probe for ever, and the last line removes the probe
from the VM.

In prose, never use em dashes, en dashes or spaced hyphens as sentence
interrupters. exeuntu's own lines are exempt: they are kept verbatim.
