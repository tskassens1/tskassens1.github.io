---
icon: fas fa-folder-open
order: 4
---



## Home Lab Project (In Progress)

- Designing and building a home lab with a Proxmox cluster (ThinkPad T14s and a ThinkStation P330), an OPNsense firewall, a Cisco Catalyst switch, and a RAID 1 NAS for backups.
- Deployed OPNsense as the edge firewall with the ISP router in bridge mode, and designed a segmented network of VLANs grouped by trust level and by which devices need to communicate with each other.
- Building toward a security lab with Active Directory, Kali Linux, a SIEM, and an IDS to practice attacks and detection, documenting each phase on my [blog](/posts/home-lab-kickoff/).

## Virtual Pentesting Lab
 
- Built an isolated VirtualBox environment with Kali Linux, Windows Server, Ubuntu, Metasploit, and Windows desktop VMs for practicing penetration-testing techniques.
- Simulated USB-based attacks and reverse-shell payloads and practiced exploitation techniques including EternalBlue within the isolated lab environment.
 
## Raspberry Pi Photo Booth
 
- Developed a Python-based photo booth on a Raspberry Pi, integrating a digital camera through gphoto2 with a network-connected Canon SELPHY printer through CUPS.
- Automated photo capture, file management, image processing, custom overlays, and printing using Python, Pillow, and Linux services.
- Troubleshot camera, image-scaling, filesystem, and network-printing issues to produce properly formatted 4×6 photographs.

## Proxmox Virtualization & TrueNAS Cluster
 
- Built and managed a Proxmox server cluster backed by TrueNAS, deploying multiple virtual machines in a paravirtualized environment.
- Configured VM networking, VLANs, and cluster high-availability parameters to maintain service availability during server or power failures.
 
## TrueNAS Multi-Node Infrastructure
 
- Built a two-node infrastructure environment backed by centralized TrueNAS SCALE, using NFS for web application files and iSCSI block storage for a database server.
- Deployed a PHP application with Apache and MariaDB, mounting application files over NFS and connecting the database server to a ZFS volume over iSCSI.
- Tested failure recovery and compared NFS and iSCSI performance through isolation tests, storage-server reboots, and throughput benchmarks.
 
## Kubernetes Web Application Deployment
 
- Collaborated with another student to containerize and deploy a multi-tier web application using Kubernetes
- Deployed frontend and backend components in separate pods and configured networking between application services.
 
## DNS & Server Infrastructure
 
- Configured a DNS environment with master and slave servers, including DNS records and replication between servers.
- Connected a web server to a database server and worked with services including BIND, Apache, and SQL Server.
 
## Raspberry Pi Pi-hole DNS Server
 
- Configured a Raspberry Pi as a network-wide Pi-hole DNS server with a DHCP-reserved IP address and Cloudflare as a backup DNS provider.
- Integrated the Pi-hole with a home router and configured access-control rules to filter unwanted traffic while maintaining device connectivity.
 
