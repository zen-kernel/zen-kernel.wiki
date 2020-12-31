# What is Zen Kernel?

Zen Kernel is a fork of Linux that applies out-of-tree features, early backports, and fixes, that impact desktop usage of Linux.  Many of the features that change system behavior are hidden behind **CONFIG_ZEN_INTERACTIVE**, while many others are always available or configurable (such as **CONFIG_MUQSS**), for custom builds and distributions of Zen Kernel.

Below is a general guide to branches that are merged to master:
* Major kernel out-of-tree features get their own branch.
* Small and/or trivial enhancements are added to X.Y/zen-sauce.
* Bug fixes that apply to both [Arch's kernel](https://archlinux.org/packages/core/x86_64/linux/) and Zen Kernel go in X.Y/fixes.
* Stable updates from Greg Kroah-Hartman go in X.Y/upstream-updates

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