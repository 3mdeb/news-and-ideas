---
title: 'Taskfile, Woodpecker and NixOS across Dasharo CI'
abstract: "Previously we've described moving our build logic into Docker
          containers orchestrated by Taskfile, and promised to report how it
          holds up. The CI in Dasharo coreboot, Dasharo edk2 and OSFV runs on
          Woodpecker with Taskfile now, testing on real hardware, and the
          builders that run it all are NixOS machines. Here is how it turned out"
cover: /covers/ci-cd-icon.png
author: filip.golas
layout: post
private: false
published: true
date: 2026-12-09
archives: "2026"

tags:
  - CI
  - devops
  - Dasharo
  - NixOS
categories:
  - Firmware
  - Miscellaneous

---

## Introduction

In [Stop rewriting your pipelines][portability-post] we described Taskfile and
Docker as the way to keep build logic independent of the CI platform, and
promised to report back on how it goes for us.

In short: it held up. Three firmware-related repositories moved off GitHub
Actions onto self-hosted [Woodpecker][woodpecker], the builders were rebuilt as
declarative [NixOS][nixos] machines, and every build and test step is a
`task` call you can run on your own laptop.

Development and CI of these repositories happen on our own Gitea instance, next
to the builders and the lab hardware the CI uses. We tell our customers to keep
control of their firmware, and we keep control of the infrastructure that builds
and tests ours. The GitHub repositories carry the released code and show the
result of every CI run as commit statuses. A pull request opened on GitHub is
reviewed by a maintainer first, and runs in CI once the maintainer allows it, so
nothing reaches our lab hardware without a human looking at it. The same QEMU
tests can be run before opening a pull request with a single `task` call,
described below.

All links to the pipelines below point to the
[Dasharo coreboot][cb-woodpecker] and [Dasharo EDK II][edk2-woodpecker]
repositories at a fixed revision, so they stay valid as the CI evolves.

[portability-post]: https://blog.3mdeb.com/2026/2026-04-27-stop-rewriting-your-pipelines/
[woodpecker]: https://woodpecker-ci.org/
[nixos]: https://nixos.org/
[dasharo-coreboot]: https://github.com/Dasharo/coreboot
[dasharo-edk2]: https://github.com/Dasharo/edk2
[cb-gha-last]: https://github.com/Dasharo/coreboot/tree/c1485557a15d81e52bbe107aaa78633aa4f914ce/.github/workflows
[cb-woodpecker]: https://github.com/Dasharo/coreboot/tree/a57f984ef3c8d042da051a46ef544e7d6e980e95/.woodpecker
[cb-build-yml]: https://github.com/Dasharo/coreboot/blob/a57f984ef3c8d042da051a46ef544e7d6e980e95/.woodpecker/build_and_test.yml
[cb-build-step]: https://github.com/Dasharo/coreboot/blob/a57f984ef3c8d042da051a46ef544e7d6e980e95/.woodpecker/build_and_test.yml#L220-L250
[cb-matrix-asrock]: https://github.com/Dasharo/coreboot/blob/a57f984ef3c8d042da051a46ef544e7d6e980e95/.woodpecker/build_and_test.yml#L137
[cb-taskfile]: https://github.com/Dasharo/coreboot/blob/a57f984ef3c8d042da051a46ef544e7d6e980e95/.ci/Taskfile.yml
[cb-tasks]: https://github.com/Dasharo/coreboot/tree/a57f984ef3c8d042da051a46ef544e7d6e980e95/.ci/tasks
[cb-checks]: https://github.com/Dasharo/coreboot/blob/a57f984ef3c8d042da051a46ef544e7d6e980e95/.woodpecker/checks.yml
[cb-signatures]: https://github.com/Dasharo/coreboot/blob/a57f984ef3c8d042da051a46ef544e7d6e980e95/.woodpecker/commit_signatures.yml
[cb-tags]: https://github.com/Dasharo/coreboot/blob/a57f984ef3c8d042da051a46ef544e7d6e980e95/.woodpecker/tag_check.yml
[cb-ucode]: https://github.com/Dasharo/coreboot/blob/a57f984ef3c8d042da051a46ef544e7d6e980e95/.woodpecker/ucode.yml
[cb-upstream]: https://github.com/Dasharo/coreboot/blob/a57f984ef3c8d042da051a46ef544e7d6e980e95/.woodpecker/upstream_pull.yml
[edk2-woodpecker]: https://github.com/Dasharo/edk2/tree/2fa8668c43612af65ce5ce6fd102f72b61318992/.woodpecker
[edk2-build-yml]: https://github.com/Dasharo/edk2/blob/2fa8668c43612af65ce5ce6fd102f72b61318992/.woodpecker/build_and_test.yml
[edk2-taskfile]: https://github.com/Dasharo/edk2/blob/2fa8668c43612af65ce5ce6fd102f72b61318992/.ci/Taskfile.yml
[edk2-clone-coreboot]: https://github.com/Dasharo/edk2/blob/2fa8668c43612af65ce5ce6fd102f72b61318992/.ci/Taskfile.yml#L20-L31

## Dasharo coreboot: the framework

[Dasharo coreboot][dasharo-coreboot] had GitHub Actions build the firmware since
September 2023, and the workflows grew with every new board, EC firmware and
capsule. Every build has been ported to Woodpecker CI and Taskfiles while
adding support for new targets and incorporating OSFV tests into the process.

What one pull request or tag gets now ([`build_and_test.yml`][cb-build-yml]):

- 41 build configurations: 39 boards from 8 vendors (NovaCustom, MSI, Dell,
  Protectli, PC Engines, Hardkernel, ASRock Rack, Gigabyte) and 2 QEMU Q35
  targets.
- EC firmware built alongside coreboot for the NovaCustom laptops, and UEFI
  capsules for the boards that support capsule updates.
- [OSFV][osfv] tests on QEMU, and on a real MSI PRO Z690-A DDR4 sitting in our
  lab, with the possibility to extend the platform coverage at any time.
- Results published back to GitHub as commit statuses, next to the code they
  were produced for.

Around the build there are smaller pipelines that used to be manual chores:

- a cron job mirrors the upstream coreboot `main` branch and its tags from
  `review.coreboot.org` ([`upstream_pull.yml`][cb-upstream]),
- lint, defconfig, capsule and `Upstream-Status` checks
  ([`checks.yml`][cb-checks]),
- commits that are unsigned, or signed only by the Gitea web UI, are rejected,
  with signatures verified through the Gitea API
  ([`commit_signatures.yml`][cb-signatures]),
- tags must be annotated and signed, and capsule version transitions are
  checked ([`tag_check.yml`][cb-tags]),
- Intel microcode updates are monitored, with automatic update PRs created
  when an update is available ([`ucode.yml`][cb-ucode]).

<figure>
  <img src="/img/woodpecker-ci-gh-result.png"
    alt="Woodpecker results on GitHub" style="width:100%">
  <figcaption style="text-align: center;">
  Woodpecker results on <a href="https://github.com/Dasharo/coreboot/commit/a57f984ef3c8d042da051a46ef544e7d6e980e95">GitHub</a>
  </figcaption>
</figure>

<figure>
  <img src="/img/woodpecker-ci-gh-result-details.png"
    alt="Woodpecker result details on GitHub" style="width:70%">
  <figcaption style="text-align: center;">
  Woodpecker result details on <a href="https://github.com/Dasharo/coreboot/commit/a57f984ef3c8d042da051a46ef544e7d6e980e95">GitHub</a>
  </figcaption>
</figure>

<figure>
  <img src="/img/woodpecker-example-job-page.png"
    alt="Steps of one QEMU build and test job in Woodpecker" style="width:40%">
  <figcaption style="text-align: center;">
  Steps of one QEMU build and test job, with their durations
  </figcaption>
</figure>

To compare how the dependency on the CI provider changed, we counted the lines
of the last GitHub Actions state, [`c1485557`][cb-gha-last], and of the
Woodpecker port at [`a57f984`][cb-woodpecker]. Both sides are whole files at
those commits, so you can recount them yourself. To compare like with like,
we left out:

- the GitHub `deploy` jobs (324 lines), which are outside this port,
- the two Woodpecker pipelines with no GitHub counterpart: the upstream mirror
  (24 lines) and the commit signature check (27 lines).

Shell and Python scripts are not counted on either side. GitHub Actions built
36 configurations, Woodpecker builds 41.

| Pipeline                                          | GitHub Actions [LoC] | Woodpecker [LoC] |
| ------------------------------------------------- | -------------------- | ---------------- |
| Build, EC, blobs, capsules, QEMU tests            | 417                  | 339              |
| Flashing and testing on hardware                  | 20                   | 24               |
| Lint, defconfig, capsule, Upstream-Status checks  | 63                   | 54               |
| Tag annotation, signature, capsule versioning     | 51                   | 34               |
| Intel ucode check and update PR                   | 62                   | 33               |
| Total CI-specific YAML                            | 613                  | 484              |
| Taskfile ([`.ci/Taskfile.yml`][cb-taskfile], [`.ci/tasks/`][cb-tasks]) |  | 647              |

The CI-specific YAML went from 613 to 484 lines, 21% less. In the build
pipeline, 130 of the 363 lines are the board matrix. The rest also does work
the GitHub side did not: reporting commit statuses back to GitHub, sharing
build caches, and locking QEMU between parallel jobs. The 647 Taskfile lines
are the part that runs unchanged on a laptop and would move to any other CI as
they are.

The hardware row is the best deal in the table. On GitHub, 20 lines flashed a
single Protectli VP66xx, only on pushes to `dasharo-25.12`.
In Woodpecker, 24 lines flash an MSI PRO Z690-A and run OSFV tests on it for
every pull request, using the same test tasks as the QEMU runs.

Counting the Taskfile, the ported jobs take 1131 lines against 613. The total
count has risen mainly for these reasons:

- GitHub Actions hid logic in marketplace actions. For example, the ucode
  workflow opened its pull request with `peter-evans/create-pull-request`.
  Taskfile does it by calling the Gitea API, which works for any Gitea
  instance, from any machine.
- GitHub-hosted runners come with a clean disk and a ready image. On our own
  builders the CI image is built in house, and a cleanup step removes build
  artifacts after every run.
- Woodpecker and Taskfile are two systems, and they need some interfacing. Every
  Woodpecker step passes its inputs to a task and calls it.

The new design shines best when adding a board. A board from a new vendor used
to need its own GitHub Actions job: 27 lines for the ASRock Rack SPC741D8,
repeating the checkout, submodule, build and upload steps. In Woodpecker it is
[one line of the matrix][cb-matrix-asrock]:

```yaml
    - BOARD: "asrock_spc741d8"
```

Each build and test step in Woodpecker is a thin wrapper around a task. The
[build step][cb-build-step] declares the container image, volumes, caches and
the token used to report the status, and then runs one command:

```yaml
  - name: build
    image: git.3mdeb.com/dasharo/coreboot-build-ci:latest
    commands:
      - |
        task --taskfile .ci/Taskfile.yml ci:build-coreboot \
        BOARD="${BOARD}" HOSTPATH="$${HOSTPATH}" \
        EDK2_REPO="${EDK2_REPO}" EDK2_REV="${EDK2_REV}"
```

`EDK2_REPO` and `EDK2_REV` are there on purpose, which brings us to edk2.

[osfv]: https://github.com/Dasharo/open-source-firmware-validation

## Dasharo EDK II: the payload

A [Dasharo EDK II][dasharo-edk2] payload change matters on our coreboot+edk2
flavors only once it runs inside a coreboot image that can be booted on real
hardware. The edk2 pipeline therefore builds Dasharo coreboot with the edk2
revision from the PR and runs the same OSFV tests on it. Because the coreboot
Taskfile already accepted overrides for the edk2, EC, blob and submodule
revisions, this was a matter of calling existing tasks, not writing a second
build system. The [edk2 pipeline][edk2-build-yml] now runs on every push and pull
request to the `dasharo` branch, testing that the Dasharo firmware with an EDK2
payload builds correctly, boots on the tested devices and passes some basic E2E
tests in OSFV.

<figure>
  <img src="/img/woodpecker-ci-gh-edk2-result.png"
    alt="Woodpecker results of an edk2 commit on GitHub" style="width:70%">
  <figcaption style="text-align: center;">
  Woodpecker results of an
  <a href="https://github.com/Dasharo/edk2/commit/2fa8668c43612af65ce5ce6fd102f72b61318992">edk2
  commit</a>
  on GitHub, with the coreboot build and the hardware test
  </figcaption>
</figure>

The best part is that if we'd like to add the same CI to other payload
repositories, it's cheap. The line counts show how little that took. The whole
edk2 build and test CI is 316 lines:

| File                             | Lines | What is in it                                               |
| -------------------------------- | ----- | ----------------------------------------------------------- |
| [`.woodpecker/build_and_test.yml`][edk2-build-yml] | 223   | thin Woodpecker layer with the same structure as coreboot's, 3 boards in the matrix |
| [`.ci/Taskfile.yml`][edk2-taskfile]               | 93    | 1 new task, 6 wrapper tasks calling into coreboot, 1 cleanup task, 1 upstream sync task |

The only new logic is [`ci:clone-coreboot`][edk2-clone-coreboot], 12 lines that
clone Dasharo coreboot and put the edk2 checkout where the coreboot expects the
payload source. The 6 other tasks are just passing the execution to the imported
coreboot Taskfiles, with adjusted paths.

Contrary to coreboot, Dasharo EDK2 payload is much more platform independent,
so there are few situations where a build for one device would pass,
while it would fail for another. For this reason the EDK2 workflows only
build for QEMU, an MSI and a NovaCustom target, running the OSFV
tests only on QEMU and the MSI. If more thorough testing becomes useful, extending
the coverage is a matter of adding more devices
to the Woodpecker matrix thanks to the reuse of the tasks defined in
the coreboot repository.

## OSFV: the test framework tests itself

OSFV is the Robot Framework suite that validates Dasharo releases. A broken
test in OSFV means a wrong verdict on firmware. It now has seven Woodpecker
pipelines:

<style>#post-content>table code { white-space: nowrap; }</style>

| Pipeline                | When                               | What it does                                                 |
| ----------------------- | ---------------------------------- | ------------------------------------------------------------ |
| `precommit`             | every PR                           | linters and formatting                                       |
| `qemu-self-test`        | PRs touching `lib/`, nightly       | keyword self-tests in QEMU with KVM                          |
| `qemu-stress-test`      | nightly                            | stability tests of certain functionalities                   |
| `develop-pr-regression` | PRs touching `*.robot` or `lib/`   | scoped regression on an MSI PRO Z690-A and a PC Engines APU3, basing on a known-good firmware |
| `stability`             | weekly                             | release test scope, repeated 2 times on 5 devices            |
| `sync-db`               | merge to `develop` or `main`       | uploads `test_cases.json` to the test case database          |
| `release-image`         | merge changing the CI images       | rebuilds and pushes the OSFV CI images                       |

The hardware pipelines reserve each device in our asset tracker before they
access it, and release it again even when the run is killed. If someone
wonders why a board is taken, the reservation links straight to the job that's
using it.

Every pipeline runs on a dedicated container image, so that no time is wasted
installing all the tools at the start of each run. The `osfv-ci` image built using
`.ci/Dockerfile` ships Python, Task, the Docker CLI and pre-commit. It runs
`pre-commit install-hooks` while the image is built, so the hook environments
are already configured when a job starts.
The `release-image` pipeline rebuilds it whenever `.pre-commit-config.yaml`,
`requirements.txt` or a Dockerfile changes.

The pre-commit pipeline received one of the largest boosts thanks to the
prebuilt image. It used to take 10 to 20 minutes, checking only the changed
files, and now it checks the whole repository with `--all-files` in 2 minutes.

<div style="margin: 4em 1em 2em 1em">
  <img src="/img/osfv-precommit-old.png"
    alt="OSFV pre-commit before the dedicated container" style="width:70%">
  <figcaption style="text-align: center;">
  OSFV pre-commit before the dedicated container
  </figcaption>
</div>

<div style="margin: 4em 1em 2em 1em">
  <img src="/img/osfv-precommit-new.png"
    alt="OSFV pre-commit with the dedicated container" style="width:70%">
  <figcaption style="text-align: center;">
  OSFV pre-commit with the dedicated container
  </figcaption>
</div>

Thanks to using Taskfiles, OSFV is another instance of CI code reuse.
The exact same code that verifies every test passes on a known-good firmware
can be executed on a well-known OSFV revision to test a new firmware build.
When running tests on real hardware in coreboot, the generic OSFV taskfiles are
imported, and the coreboot taskfiles are in turn reused in EDK2, so each layer
calls the one below instead of repeating it.

## The builders: NixOS, with VM tests

Before, each of our builder machines was set up on its own, and what it ran
(GitHub Actions or Gitea Actions runners, other services) was recorded on the
machine itself. Setting up a new builder, or moving a service to another one
after a failure, meant reconstructing that setup first. Now every builder is
described in one repository, so both are a matter of applying a configuration.
In [April][portability-post-nix] we decided against Nix for the firmware
builds, and they still run in containers. Configuring the machines that run
those containers is a different problem, and there Nix fits well: it gives us
Infrastructure as Code, where the state of every builder is defined in a Git
repository, reviewed in pull requests and deployed automatically on merge.

The builder configuration lives in an internal repository as a Nix flake:

| Path                      | What is in it                                                          |
| ------------------------- | ---------------------------------------------------------------------- |
| `flake.nix`, `flake.lock` | inputs pinned to exact revisions, VM tests                             |
| `hosts/`                  | one directory per machine, only what makes it different                |
| `profiles/`, `roles/`     | shared configs for classes of machines, and duties a machine can take  |
| `tests/`                  | NixOS VM tests                                                         |

### Many machines from one repository

Each builder is one small directory in the repository, named after the machine.
The flake turns every such directory into its own NixOS configuration. When a
builder updates, it picks the configuration that matches its host name. All
machines deploy from the same commit and still end up different, yet versioned
and reproducible.

A host directory holds only what makes that machine different, such as:

- its profile, the class of the machine: a powerful builder also takes the
  heaviest builds, a weaker one only takes CI jobs,
- the roles it takes,
- its hardware: network interfaces, disks and how they are partitioned,
- the labels of its Woodpecker agent, which decide the jobs it accepts.

### Admin access, passwords, credentials

Builders accept only SSH keys, and the allowed keys are listed in the
repository. Adding or removing an admin is a pull request, reviewed like any
other change, that adds or deletes the admin's public key and re-encrypts the
secrets for the new set of keys.

Secrets, local passwords included, are stored encrypted in the repository with
[sops-nix][sops-nix]. Each value is encrypted with AES-256-GCM under a random
data key, and that key is encrypted separately for each machine or admin
allowed to read it. The example below uses fake bytes:

```json
{
 "example": {
  "token": "ENC[AES256_GCM,data:XXX=,iv:XXX=,tag:XXX=,type:str]"
 },
 "sops": {
  "age": [
   {
    "enc": "-----BEGIN AGE ENCRYPTED FILE-----\nXXX==\n-----END AGE ENCRYPTED FILE-----\n",
    "recipient": "…"
   },
   {
    "enc": "-----BEGIN AGE ENCRYPTED FILE-----\nXXX==\n-----END AGE ENCRYPTED FILE-----\n",
    "recipient": "…"
   }
  ]
 }
}
```

## Deployments and tests

CI checks every change to the builders before it is merged, and the merge
deploys it.

### Installing a new machine

A new builder needs only its host directory, which tells [disko][disko] how to
partition and format the disks. When the disks are prepared, [nixos-anywhere][nixos-anywhere]
installs the system from the NixOS installer, or any other Linux with kexec.
The code fence below shows an example host config that could be put under `/hosts/<hostname>/default.nix`.

```nix
_:

{
  builder = {
    profile = "strong";
    roles = [ # selection of roles
      "role-a"
      "role-b"
    ];
    address = "<ip-address>";
    disks = {
      root = "/dev/disk/by-id/ata-XXX";
      data = [
        "/dev/disk/by-id/ata-YYY"
        "/dev/disk/by-id/ata-ZZZ"
      ];
    };
  };
  system.stateVersion = "26.11";
}
```

### Testing in a VM

`nix flake check` boots NixOS VMs that test the runner services, the secrets
handling, the trigger logic and the key management scripts. CI runs it on every
pull request to the infrastructure repository, so a broken config fails the
checks without affecting the machines.

The VM tests are one of three ways to boot the configuration in a VM:

|            | NixOS VM tests            | disko's `vmWithDisko`        | Real install into a VM         |
| ---------- | ------------------------- | ---------------------------- | ------------------------------ |
| What runs  | only modules              | the full machine             | the full machine               |
| Disks      | none                      | throwaway, real layout       | partitioned by the install     |
| Secrets    | test values               | none                         | test values                    |
| Checked by | CI                        | a person                     | a person                       |
| Answers    | do the modules work?      | does the machine boot?       | does the install and update work? |

The disko and real-install ways are especially useful for verifying significant
changes that can have side effects not apparent just from the contents of
the repository, like updating the NixOS release.

### Updates without killing jobs

The CI pipelines run constantly, so a deployment must not kill running jobs.
On each builder it runs:

```sh
nixos-rebuild build
builder-runners drain --for ./result
nixos-rebuild switch
```

`drain --for` compares the systemd units of the running system with the new
build and waits until the runners it would restart are free. A change to `tmux`
drains nothing. A change to Docker drains everything, because every job
container lives there.

[portability-post-nix]: https://blog.3mdeb.com/2026/2026-04-27-stop-rewriting-your-pipelines/#nix---powerful-but-a-steep-learning-curve
[sops-nix]: https://github.com/Mic92/sops-nix/blob/master/README.md
[disko]: https://github.com/nix-community/disko
[nixos-anywhere]: https://github.com/nix-community/nixos-anywhere

## Summary

The Taskfile + Docker approach held up in practice. Developers debug the
pipelines locally, and the CI-specific YAML, the part tied to the provider, is
21% smaller.

What we got from its adoption:

- One command per step, everywhere. `task --taskfile .ci/Taskfile.yml
  ci:build-coreboot BOARD=...` gives the same result on a laptop and in
  Woodpecker, which removes the infamous push-and-wait step from CI debugging
  loop
- Tests are performed on real hardware on every relevant PR in coreboot, edk2
  and OSFV, with device reservation that can be tracked back to a job, to
  reconcile the CI with the real world.
- Declarative builders, that can be rebuilt from a Git repository,
  updated without cancelling jobs, and tested in VMs before applying the changes
- The proof of the [April concept][portability-post]: the build, test and check
  workflows from three years of GitHub Actions became Taskfile tasks, and the
  next migration, if it comes, only touches the thin Woodpecker layer.

The next step is to scale the idea: more boards in the hardware test matrix,
higher test coverage, more devices in the stability rotation, and more builders
described in the Nix flakes to carry the load.

If you are frustrated with being too dependent on outside providers of the CI
ecosystems, we recommend trying a similar approach: Taskfile for orchestration,
Docker for environment definition, NixOS for CI runner configuration.

## Funding

The integration of automated tests in Dasharo open-source firmware
repositories, the CI for [Dasharo EDK II][dasharo-edk2] and
[Dasharo coreboot][dasharo-coreboot], was carried out within the
[Filling the Gaps in Testing Open-Source Firmware][nlnet-prj] project, funded
through the [NGI0 Commons Fund][ngi0-commons], a fund established by
[NLnet](https://nlnet.nl) with financial support from the European Commission's
[Next Generation Internet](https://ngi.eu) programme, under the aegis of DG
Communications Networks, Content and Technology under grant agreement
No 101135429. Additional funding is made available by the Swiss State
Secretariat for Education, Research and Innovation (SERI).

![NLnet](/covers/nlnet-logo.png)

[nlnet-prj]: https://nlnet.nl/project/Firmware-TestAutomation/
[ngi0-commons]: https://nlnet.nl/commonsfund/

Unlock the full potential of your hardware and secure your firmware with the
experts at 3mdeb! If you're looking to boost your product's performance and
protect it from potential security threats, our team is here to help. [Schedule
a call with
us]({{< param appointmentURL >}}) or
drop us an email at `contact<at>3mdeb<dot>com` to start unlocking the hidden
benefits of your hardware. And if you want to stay up-to-date on all things
firmware security and optimization, be sure to sign up for our newsletter:

{{< subscribe_form
  "3160b3cf-f539-43cf-9be7-46d481358202" "Subscribe to 3mdeb Newsletter" >}}
