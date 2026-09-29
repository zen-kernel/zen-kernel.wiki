# What is Zen Kernel?

Zen Kernel is a fork of Linux that applies out-of-tree features, early backports, and fixes, that impact desktop usage of Linux.  Many of the features that change system behavior are hidden behind **CONFIG_ZEN_INTERACTIVE**, while many others are always available or configurable (such as **CONFIG_SCHED_ALT**), for custom builds and distributions of Zen Kernel.

Below is a general guide to branches that are merged to X.Y/main:
* Major kernel out-of-tree features get their own branch
* Small and/or trivial enhancements are added to X.Y/zen-sauce
* Bug fixes that apply to both [Arch's kernel](https://archlinux.org/packages/core/x86_64/linux/) and Zen Kernel go in X.Y/fixes
* Stable updates from Greg Kroah-Hartman go in X.Y/upstream-updates

# What does Zen Kernel change?

Zen Kernel trades throughput and power usage for responsiveness.  Expect lower latency under load, and somewhat worse battery life, than a stock kernel.  It is a good choice for desktops, laptops, and workstations, but not for servers.

### Default tuning
**CONFIG_ZEN_INTERACTIVE** (on by default) changes defaults in the block layer, virtual memory, CPU schedulers, and the ondemand cpufreq governor.  Its help text lists every value it changes, old -> new.  Read it in [init/Kconfig](https://github.com/zen-kernel/zen-kernel/blob/HEAD/init/Kconfig) (search for `ZEN_INTERACTIVE`), or in `make menuconfig` under **General setup**.

### Feature branches
* **X.Y/prjc**: Project C, the PDS and BMQ alternative CPU schedulers.  Enable with **CONFIG_SCHED_ALT**.  Liquorix uses PDS.
* **X.Y/bbr3**: BBRv3 TCP congestion control.  Enable with **CONFIG_TCP_CONG_BBR3**.
* **X.Y/zen-sauce**: small enhancements, such as ACS override (`pcie_acs_override=`), the VHBA driver for CD/DVD emulation, and **CONFIG_OPTIMIZE_FOR_PERFORMANCE_O3**.

Other branches come and go between releases.  To list the branches merged into a release:

    git log --merges --oneline vX.Y..X.Y/main

To list every Zen patch:

    git log --oneline --no-merges --grep='^ZEN:' vX.Y..X.Y/main

# Who maintains it?

Zen Kernel is maintained by [Jan Steffens - @heftig](https://github.com/heftig) and [Steven Barrett - @damentz](https://github.com/damentz).

# Where can I get it?

### [linux-zen](https://archlinux.org/packages/extra/x86_64/linux-zen/) (Arch)
The closest to "official" distribution of Zen Kernel is [@heftig](https://github.com/heftig)'s [build in Arch's extra repository](https://archlinux.org/packages/extra/x86_64/linux-zen/).  It closely tracks [Arch's linux package](https://archlinux.org/packages/core/x86_64/linux/) configuration and deviates where Zen Kernel recommends better defaults.

### [Liquorix](https://liquorix.net) (Arch, Debian, Ubuntu)
Maintained by [@damentz](https://github.com/damentz/), [Liquorix](https://liquorix.net) is a distribution of Zen Kernel with an alternative configuration, trading power consumption for higher performance.

### IRC / Matrix
The Zen Kernel's IRC channel is [#zen-kernel @ irc.oftc.net](irc://irc.oftc.net/zen-kernel)

You can also reach us through our Matrix channel, bridged to our IRC: https://matrix.to/#/#zen-kernel:matrix.org
