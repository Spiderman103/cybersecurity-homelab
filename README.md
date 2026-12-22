Cybersecurity Home Lab

A virtual security lab I built on one laptop: a Kali Linux attacker, an Ubuntu server, and a target that's vulnerable on purpose, all on a network with no way out to the internet.

Network diagram

Why I built this

Every IT and cybersecurity person I talked to gave me the same advice: build a homelab. I understood why. Reading about scanning and network segmentation only gets you so far, and at some point you have to actually touch it. The problem was hardware. I don't have old desktops or a spare server sitting around. What I have is one laptop that dual-boots Windows and Arch Linux.

So the question became how to get a whole lab out of a single machine, and the answer was virtual machines. Everything here runs on the Arch side using KVM, QEMU, and libvirt, and I never touched my Windows install or the bootloader.

I'll be upfront about the other reason, too. A homelab looks good on a resume. But mostly I wanted a place where I could break things on purpose without worrying about breaking anything real.

What's in the lab
Virtual Machine	Role	Operating System	Networks
Kali Linux	Attacker	Kali Linux 2026.3 (prebuilt QEMU image)	default (NAT) and lab
Ubuntu Server	Normal server, future defender box	Ubuntu Server 26.04.1 LTS	lab, plus a NAT interface for installs and updates
Metasploitable 2	Intentionally vulnerable target	Metasploitable 2	lab only
Network	Type	Range	What it's for
default	NAT	192.168.122.0/24	Internet access through my laptop, for updates and downloads
lab	Isolated	192.168.100.0/24	Where the attacking and the target practice happens. No way out.

Host stack: Arch Linux, KVM, QEMU, libvirt 12.10.0, virt-manager, virsh, and dnsmasq for DHCP.

How the network works

The whole design comes down to one question: which machine gets to be on which network?

The default network is NAT. VMs on it can reach the internet through my laptop, the same way your phone reaches the internet through a home router, but nothing outside can start a connection back in. The lab network is isolated. It has no uplink at all, so the VMs on it can only talk to each other and the host.

Kali sits on both because it needs updates and it needs to reach the targets. Metasploitable sits on lab only. That's the point of the whole setup: the machine that's vulnerable on purpose never gets a way out.

Keeping it safe

This is the part I cared about most, since Metasploitable is packed with old, known vulnerabilities. I train karate, and the way I think about it is like sparring in the dojo. You can go at real speed because the space is controlled and everyone knows the rules. The lab is the same idea, just for networks.

Here's what that looks like in practice:

Metasploitable has one network interface, and it's on lab.
lab has no uplink. I checked with virsh net-dumpxml lab, and there's no <forward> element, which is what makes a libvirt network isolated.
Nothing is bridged to my real Wi-Fi or any other real network.
I only scan and attack addresses inside 192.168.100.0/24, and everything here is my own VMs.
Snapshots give me a clean state to roll back to after I break something.
How I set it up
Host: Checked that my CPU supports virtualization, installed the KVM/QEMU/libvirt stack, enabled libvirtd, and added my user to the libvirt group.
Networks: Turned on the built-in default NAT network and created the isolated lab network with DHCP.
Kali: Downloaded the official QEMU image, verified the SHA-256 checksum, extracted it, checked the disk with qemu-img info, and imported it with two network interfaces.
Ubuntu Server: Verified the LTS ISO, installed it onto a 20 GiB virtual disk, and added it to lab.
Metasploitable 2: Downloaded it from Rapid7, converted the VMDK disk to qcow2, and put it on lab only.

The commands and settings are in docs/setup-notes.md.

How I checked it worked
What I checked	Command	What I wanted to see
Both networks are running	virsh net-list --all	default and lab both active
The lab is isolated	virsh net-dumpxml lab	No <forward> element
The target is only on lab	virsh domiflist metasploitable2	One interface, source lab
Kali has both interfaces	ip -br a (in Kali)	One address in 192.168.122.x and one in 192.168.100.x
VMs can reach each other	ping -c 3 <lab IP> (from Kali)	Replies from Ubuntu Server
Target is reachable	nmap -sV <lab IP> (from Kali)	Host reported as up
What went wrong (and what I learned)

Nothing worked on the first try, and honestly that ended up being the best part. The one that taught me the most was Kali. The VM kept failing with "No bootable device," and my first guess was a firmware problem, BIOS vs UEFI. I spent a good while on that and I was wrong. When I finally ran qemu-img info and file on the disk, it turned out the "disk" was the downloaded 7-zip archive with a new name. I had moved the archive instead of the extracted image.

That changed how I work. Now I check what a file actually is before I trust its name.

Here's the rest of what broke:

Problem	What was actually going on	Fix
virsh showed no networks	It was connected to my user session instead of the system instance	Set LIBVIRT_DEFAULT_URI to qemu:///system
Kali disk disappeared	I deleted a VM with "Delete associated storage files" checked	Redownloaded and verified the image
Ubuntu checksum didn't match	The download had saved an empty file	Redownloaded and matched the published hash
Ubuntu installer found no disks	The wizard attached the installer ISO as the hard drive	Attached the ISO as a CD-ROM and added a 20 GiB disk
Metasploitable had no network card	The e1000e virtual NIC was most likely too new for its old kernel	Switched the model to e1000

The full write-up, with symptoms, diagnosis, and fixes, is in docs/troubleshooting-log.md.

A few honest opinions after going through all of this:

virt-manager is great, but it has traps. You can't change a VM's firmware after it's created, XML editing stays off until you turn it on in Preferences, and the delete dialog will happily take your disk with it. That last one cost me a redownload.
Metasploitable 2 dates back to 2012. It's great for learning the fundamentals, like scanning, service enumeration, and Metasploit, but it won't teach modern attack techniques.
Build the isolation first and prove it before you add anything dangerous. I made the isolated network, checked the config, and only then added the vulnerable VM.
Where it stands
[x] Virtualization stack installed and verified
[x] NAT and isolated networks created
[x] Kali deployed and updated
[x] Ubuntu Server deployed
[x] Metasploitable 2 deployed on the isolated network
[x] VM-to-VM connectivity verified
[x] Nmap run from Kali against Metasploitable, host confirmed up
[ ] Full service enumeration (nmap -sV -p-) and a write-up of what's exposed
[ ] Exploit one Metasploitable service from Kali and document it
[ ] Defender side: watch SSH and web logs on Ubuntu while Kali scans it
[ ] Add a Windows evaluation VM
What's in this repo
.
├── README.md
├── .gitignore
├── docs/
│   ├── network-diagram.png
│   ├── network-diagram.svg
│   ├── setup-notes.md
│   └── troubleshooting-log.md
└── screenshots/

Disk images, ISOs, and archives are blocked by .gitignore, so none of the big files live in this repo.

Screenshots
What it shows	Screenshot
All three VMs in virt-manager	VMs
Both virtual networks active	Networks
The lab network has no uplink	Isolation
Kali with both interfaces	Kali interfaces
Kali pinging Ubuntu across lab	Ping
Nmap scan of Metasploitable	Nmap
Disclaimer

This lab is for learning on my own machines only. The vulnerable VM should never be connected to a real network, and these tools shouldn't be used on anything you don't own or have permission to test.

References
Kali Linux: Import a Pre-Made QEMU VM and Downloads
Rapid7: Metasploitable 2 and the Exploitability Guide
Ubuntu: Server Download and Release Checksums
Arch Wiki: virt-manager
OWASP: Metasploitable 2 entry, which has guidance on keeping it away from hostile networks
