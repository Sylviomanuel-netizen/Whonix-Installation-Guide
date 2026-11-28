# BlackArch / Arch Linux: KVM

## Read-only preflight

```bash
uname -m
lscpu | grep -E 'Virtualization|Architecture'
ls -l /dev/kvm
free -h
df -h .
command -v virsh virt-manager
virsh -c qemu:///system list --all
virsh -c qemu:///system net-list --all
```

Missing permissions or packages are not a reason to disable host security. On a fresh dedicated host follow the current Arch section of the [official KVM guide](https://www.whonix.org/wiki/KVM) and [ArchWiki libvirt](https://wiki.archlinux.org/title/Libvirt). Package installation, group changes and service activation modify the host; schedule them separately if existing VMs are running. Never perform a partial Arch upgrade.

Download the native KVM archive from the official guide, verify its signature, extract it into a new directory, and follow the official image placement and libvirt network/domain import steps. Check for existing names before defining networks or domains; stop on a collision. Do not replace existing images or network definitions. Start Gateway first, complete Tor setup, then start Workstation. Preserve the supplied isolated network layout.

This is a documentation preview, not a newly tested BlackArch deployment.
