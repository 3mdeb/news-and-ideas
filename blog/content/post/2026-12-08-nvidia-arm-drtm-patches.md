---
title: "A look at NVIDIA's downstream Arm DRTM for Linux"
abstract: 'Quick examination of the first and second known DEN0113
           implementations, both of which come from NVIDIA.  Overview of their
           state.  Comparison with TrenchBoot, Linux upstreaming process,
           and the possibilities of integration.'
cover: /covers/trenchboot-arm.png
author: sergii.dmytruk
layout: post
private: false
published: true
date: 2026-12-08
archives: "2026"

tags:
  - trenchboot
  - arm
  - drtm
categories:
  - Firmware
  - Security

---

The [last post in this series][qualcomm-qrtm] looked at a proprietary
vendor-specific DRTM on Arm, and how the implementation can be tricked to boot
Linux with DRTM on.  This post is an overview of an open-source implementation
of Arm's [DEN0113][den0113] by NVIDIA, available as patches against Linux
sources.  It's likely the first of its kind, yet already not the only one (keep
reading).

More details on the patches themselves along with some per-commit notes are
available [at the TrenchBoot site][tb-doc], while the discussion below uses a
slightly wider context and is less technical.

[qualcomm-qrtm]: /2026/2026-09-13-qualcomm-drtm/
[den0113]: https://developer.arm.com/documentation/den0113/latest/
[tb-doc]: https://trenchboot.org/blueprints/NVIDIA_Linux_DRTM/

## The nature of the DRTM patches

Not much background of these patches is known:

- they are made public by NVIDIA [on GitHub][patches]
- pre-built kernels [are available][prebuilt]
- target Linux 7.0
- used or at least tested on NVIDIA [GB200][gb200]/[GB300][gb300] ([Grace
  CPU][grace], [TH500][th500] platform), running modified [TF-A][tf-a]
  (both parts identified in code comments and commit messages)
- the changes are labeled as vendor-specific (per commit messages)

The important part is that they are there and reportedly tested on relevant
hardware.  An interesting choice is the use of NVIDIA's [FIRME][den0149]
implementation to collect measurements instead of a TPM.  The implementation
also takes various hardening steps during a DRTM launch to protect the kernel
at runtime.  Apart from supporting initiating DRTM from EFI stub, there is an
ability to `kexec` into a DRTM kernel.

[patches]: https://github.com/NVIDIA/NV-Kernels/commits/BMSAI-7.0/
[prebuilt]: https://bugs.launchpad.net/ubuntu/+source/linux-nvidia/+bug/2161563
[gb200]: https://www.nvidia.com/en-us/data-center/gb200-nvl72/
[gb300]: https://www.nvidia.com/en-us/data-center/gb300-nvl72/
[th500]: https://github.com/NVIDIA/edk2-nvidia/tree/main/Silicon/NVIDIA/Server/TH500
[grace]: https://www.nvidia.com/en-us/data-center/grace-cpu-superchip/
[tf-a]: https://github.com/ARM-software/arm-trusted-firmware/
[den0149]: https://support.arm.com/documentation/den0149/latest/

## The other Arm DRTM patches

At the same time, [Jason Gunthorpe][jgunthorpe], also of NVIDIA, started
upstreaming a different patchset which also adds Arm DRTM to Linux ([LWN][lwn],
[v2][v2], [v3][v3] posted on 2026-11-20, [GitHub][gh]).  The two patch sets
appear to be independent.  This newer patchset is smaller in scope and is meant
to be the first step, while the older one has more features.

[lwn]: https://lwn.net/Articles/1096800/
[v2]: https://lore.kernel.org/all/0-v2-989a18390eb1+486-arm64_drtm_jgg@nvidia.com/
[v3]: https://lore.kernel.org/all/0-v3-22d1a1eb7d2e+17de-arm64_drtm_jgg@nvidia.com/
[gh]: https://github.com/jgunthorpe/linux/commits/arm64_drtm
[rd-v3]: https://neoverse-reference-design.docs.arm.com/en/latest/platforms/rdv3.html

## DRTM and Confidential Computing

{{< figure src="/img/arm-els-and-worlds.png"
           caption="Figure 3 from DEN0113 v1.4 (B)" >}}

The use of FIRME by NVIDIA highlights one important role that DRTM can play.
Namely, protecting software from the hardware owner.  That's a rather nasty
thing when you're the owner of a device, and some party wants to limit how you
handle data on it (e.g., a DRM component).  But when you're a renter of a
service or a service provider yourself, a clear separation of an execution
environment from the rest of the hardware is a desirable property.  The
hardware boundary goes further than a mere promise not to eavesdrop or
manipulate the data being processed.

DRTM is one of the components that make this happen, specifically in the
Non-Secure world.  Secure world is privileged and trusted in some way, which is
why the DRTM service is implemented there.  The non-secure world needs its own
protection.  DRTM is one part of providing it.

## Revisiting Qualcomm's DRTM

Worth taking a moment to appreciate the differences between a vendor-specific
solution and an open one.  When the implementation for "Secured Core" PCs
was being developed, DEN0113 hadn't yet existed, and it would be unfair to
expect Qualcomm to develop the specification by itself.  Yet, it's hard not to
notice the degree to which open specifications and implementations
streamline everything.  Where [slbounce][slbounce] had to reverse-engineer the
internals across multiple binaries and find a way to divert execution, almost
anyone can at least attempt to read DEN0113 and these patches.  Specification,
commit messages, and comments are all in English, and will provide some
understanding even if the code looks cryptic.

[slbounce]: https://github.com/TravMurav/slbounce

## Where we are

Both versions of Arm DRTM patches are already enabling experimentation on both
real and virtual platforms.  [Michał Żygowski][miczyg] of 3mdeb has managed to
run v1 of the more recent patches in [Neoverse RD V3][rd-v3] FVP after
backporting them to an older Linux version (a newer one has issues booting in
the FVP):

{{< youtube hR0izdbAI3M >}}

Additionally, Jason Gunthorpe, the author of the patches proposed for
upstream, has [changes to emulate Arm DRTM in QEMU][qemu-drtm].

That's two great pieces of news for development and testing, in addition to
indications of the code being tested on NVIDIA GB200/GB300.

[miczyg]: /authors/michal-zygowski/
[jgunthorpe]: https://github.com/jgunthorpe
[qemu-drtm]: https://github.com/jgunthorpe/qemu/commits/arm64_drtm

## What's next

With one of the patch sets aiming at upstream, the question is what it means
for [TrenchBoot][tb] and its Linux patches.  As of publication, the only
DRTM-related code in Linux is that of [tboot][tboot].  TrenchBoot is attempting
to get merged into Linux with an aim to extend x86 DRTM support to AMD chips
(tboot is [built on Intel TXT][tboot-txt]).  Now Arm DRTM is added to the mix.

The worry is that every architecture will do it in its own specific
way, not facilitating interoperability.  Of course, not every use case needs the
interoperation, but it should be in the interest of many to be compatible and
extensible as reasonably possible.  Keeping the options open and having
interchangeable components is one of the goals of TrenchBoot's design.
Hopefully, progress can be made in a way that won't limit use cases beyond
what's necessary.  tboot carries common code for TXT; TrenchBoot tries to have
common interfaces, and having neither across multiple architectures and projects
is the least desirable scenario.

In particular, it would be nice to have DRTM-behavior configurable from outside
of Linux to some degree.  TrenchBoot has [SLRT][slrt] for this.  It provides
inputs, specifies measurement policy, and serves as a shared representation for
different kinds of DRTMs.  The specific SLRT entries aren't really the point;
it's shared concepts around which the code is written that's more valuable if
multiple DRTMs are to coexist in the same code base.  Adding DRTM support
reveals various issues when it comes to structuring a kernel image, and the more
agreement there is between architectures, the more likely anyone is to get a
more suitable kernel organization.

To that effect, if DRTM implementations in the kernel can agree on an API that
abstracts away configurable behavior (e.g., measurement policy), SLRT or
something else can always be integrated.  That's really what's needed to satisfy
both TrenchBoot-like approach and arch-specific data formats.  The other piece
would be the user-visible interface in securityfs.  The names and data formats
of the files must match where possible, so that users and tooling can rely on
them.

This matter was discussed at LPC2026 (talk [Arm DRTM beyond the reference
model: dynamic launch on real platforms and Linux][lpc2026]), recording of which
is [available online][talk].  The maintainers discussed the boot portion, TPM
integration, and spec alignment.

Feedback on the [v3][v3] series is best sent to the mailing list.

[tb]: https://trenchboot.org/
[tboot]: https://sourceforge.net/projects/tboot/
[tboot-txt]: https://docs.kernel.org/arch/x86/intel_txt.html
[slrt]: https://trenchboot.org/theory/Glossary/#secure-launch-resource-table-slrt
[lpc2026]: https://lpc.events/event/20/contributions/2577/
[talk]: https://youtu.be/OPRciCSsdS4?t=30931
