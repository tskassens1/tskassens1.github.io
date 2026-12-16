---
title: "My Home Lab: The Plan and the Hardware"
date: 2026-12-15 03:46:17 -0700
categories: [Home Lab]
#image:
#  path: /assets/img/posts/test-photo.png
#  alt: A placeholder test photo
---

I'm excited to finally be getting started on my home lab. After the last month and a half of acquiring hardware and planning everything out, the semester is finally over, and I have time to start building.
 
The objective of this lab is to reinforce what I've learned at university through hands-on experimentation and documentation: building an environment that is secure, high functioning, and gives me the space to practice with enterprise tools and practices.
 
## Why I'm Building This
 
I'm studying Information Technology with a cybersecurity emphasis at Utah Tech University, and I've earned my CompTIA Security+ and CySA+. My classes have given me the foundational concepts, but there's a difference between completing a lab for an assignment and building an environment that I maintain, troubleshoot, and expand over time.

This lab is where I get to:
 
- Take what I learned in class and build it myself from the ground up
- Break things, fix them, and understand why they broke
- Gain hands-on experience with the tools and technologies used in enterprise environments
- Document everything meticulously so anyone could rebuild it
 
The goal is to graduate career ready, with more than a degree and some certs. I want to be able to show the world what I've built.
 
## The Hardware
 
I have acquired quite a bit of hardware for this project: some I already had, some new, and the vast majority used.
 
| Hardware | Role in the lab |
|---|---|
| HP EliteDesk 800 G3 SFF with an added Intel network card | Router and firewall, running OPNsense |
| Cisco Catalyst 2960-CX (WS-C2960CX-8TC-L) | Managed gigabit switch: VLANs and the trunk to the firewall |
| Asustor AS1202T Drivestor 2 Gen2 NAS | Central storage for backups, configs, and ISOs |
| 2× Seagate IronWolf 2TB (ST2000VN004) | Mirrored in RAID 1 inside the NAS |
| Lenovo ThinkStation P330, 64GB of RAM (please do not rob me) | The workhorse Proxmox node that will be used for security labs |
| 2× Lenovo ThinkPad T14 Gen 1 | Proxmox cluster nodes |
| TP-Link Deco mesh | Wi-Fi for my home |
| APC Back-UPS 600VA (BE600M1) | Battery backup for important devices |
| Belkin surge protector | Surge protection for everything else |
| Equipment shelf | Stores all devices nicely |
 
Acquiring the equipment has been one of the best parts so far. I scoured the internet with Claude to find the best prices and carefully sniped auction items on eBay. Being meticulous about it got me well under the price I estimated from general market research. Don't worry, I did not go broke for this project.
 
## How It Fits Together
 
- **The HP is the front door.** It runs OPNsense and replaces my ISP's router, which now sits in bridge mode. Everything going in or out of the network passes through it.
- **The Cisco switch splits the network into VLANs by trust level.** Firewall rules control communication between them, keeping the lab isolated from my home network and ensuring traffic between VLANs passes through OPNsense.
  - **Management:** the firewall, switch, Proxmox hosts, and NAS
  - **Home:** personal devices
  - **Services:** applications and services run on Proxmox
  - **Corp:** simulated corporate environment
  - **Vulnerable:** deliberately vulnerable targets
  - **Security:** SIEMs, IDS, and vulnerability scanners
  - **Attack:** Kali Linux and attack simulation

 
## The Roadmap

Instead of trying to build everything at once, I'm building this in phases. Each one gives the next a solid foundation, and I'll write a post or more for each phase.

- **Phase 1: Gather the hardware and plan.** Done, and that's what this post is about.
- **Phase 2: Build a secure network baseline.** Put the OPNsense router in place, get the home Wi-Fi running behind it, and set up the VLANs and firewall rules.
- **Phase 3: Stand up the Proxmox cluster.** Set up the ThinkPads and the P330 as Proxmox nodes, configure the laptops properly (like capping their battery charge), and make sure everything sits on the management network and works together.
- **Phase 4: Put the NAS to work.** Get it running in RAID 1 and configure scheduled backups for important configurations and virtual machines.
- **Phase 5: Add monitoring.** Set up monitoring tools to catch service failures and issues.
- **Phase 6: Run services and start automating.** Spin up my first services. Once they are stable, I'll automate their builds with Terraform and Ansible.
- **Phase 7: Build the security lab.** I will set up the machines and applications for my own security lab. This will include intentionally vulnerable operating systems and a simulated corporate environment with Active Directory, a SIEM, and an IDS. The goal is to practice both offensive and defensive security while understanding how the different components interact.

I am currently in the midst of working on Phase 2 and will post some details shortly. If you're building a home lab of your own or have suggestions for mine, feel free to reach out on LinkedIn. I'd love to hear from you.