# ProxMox-VM
A self-hosted cybersecurity homelab built on Proxmox VE, featuring vulnerable target practice, an Active Directory attack lab, and detection/logging.
# Overview
This lab runs on "luna", a repurposed Lenovo Flex 14 (8th-gen i5, 8GB RAM) running Proxmox VE bare-metal. The goal is hands on cybersecurity experience, actively building, breaking, and documenting a real environment.
# Phase I - ProxMox Installation and Network Foundation
"luna" connects to the home network over WiFi (wlp1s0, DHCP on 192.168.1.x). VMs sit on an internal NAT network (vmbr0, 10.10.10.0/24), with dnsmasq handing out DHCP inside that range. Since WiFi adapters can't be bridged directly, NAT was the only real option for getting VMs online.
# Build Log (I)
The installation proccess needed packages the machine could not reach yet, the fix consisted of manuially sideloading .deb files through a USB. 
WiFi adapters can't be bridged the way a wired NIC can, so the VM network had to be NAT'd through vmbr0 instead. This became the core networking model for the whole lab.
Generic wpa_supplicant mode wouldn't hold the connection right. Had to run it in per-interface systemd template mode (wpa_supplicant@wlp1s0) instead — small syntax difference, big functional difference.
After getting WiFi manually configured, the machine had an IP but no way out. Turned out the default route never got added.
Forgot "luna" root login and had no saved credentials or open session to fall back on, used GRUB single-user mode to to reboot, highlighted the Proxmox kernal, found the linux line and appended init=/bin/bash, remoiunted root as writeable (mount -o remount rw /), and reset the password using "passwd root"
