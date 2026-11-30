# Home lab notes (VirtualBox)

Day 6 of my learning log. A home lab is just a couple of virtual machines you can break without consequences - it's where people practice Active Directory, networking, and (very carefully) looking at malware. Mine isn't built yet, this is the plan plus what I've picked up from docs and videos. I'll update it once it's actually running.

## The plan
- VirtualBox on my own machine (free, runs on windows)
- VM 1: Windows, using the free evaluation iso from microsoft's site
- VM 2: Ubuntu server
- both on an internal network so they can talk to each other
- build steps in `lab-checklist.md`

## VirtualBox networking, the part I had to read twice
- **NAT**: the VM reaches the internet through the host, but VMs can't see each other. default, fine for updates
- **host-only**: VMs see each other and the host, no internet
- **internal network**: VMs see each other only, not even the host. this is the lab one
- **bridged**: the VM appears on the real network like a physical machine. don't need it for a lab

## Safety rules (the actual important part)
- snapshot before anything risky - that's the whole point of doing this in VMs
- a malware/analysis VM gets NO internet. ever
- no signing into real accounts inside lab VMs, no real personal data in there
- keep virtualbox itself updated
- virtualization (VT-x / AMD-V) has to be enabled in the BIOS or nothing starts

## Resources
- 2 cores and 4GB ram per VM if you can, ubuntu server is fine with 2GB
- isos: microsoft evaluation center (windows), ubuntu.com (linux)

## What I learned
- the network mode IS the security boundary. internal vs NAT is a security decision, not just plumbing
- snapshots are the undo button that makes a lab worth having
- windows evaluation isos are free and legal for exactly this

## Interview answer I'd give
"I'd run VirtualBox with a Windows eval VM and a Linux VM on an internal network so they can talk to each other but not reach the internet, and snapshot before anything risky. anything malware-related stays off the network entirely."

Not covered: Proxmox and bare-metal hypervisors, nested virtualization, automating the build with Vagrant.
