# DFIR & Threat Hunting 

Baza wiedzy technicznej do Digital Forensics, Incident Response, Threat Hunting i malware analysis.

## Learning Path

[Learning Path](LEARNING-PATH.md) 

## Knowledge Base 

### 1. Introduction

- [Digital Forensics, Incident Response i Threat Hunting](docs/01-introduction/dfir-process.md)
- [Narzędzia i środowiska forensic](docs/01-introduction/toolsets-environments.md)

#### Lab
- [DFIR-01-L1 — Detecting Startup Programs](dfir-01-l1.md)
- [DFIR-01-L2 — Data Leak Investigation](dfir-01-l2.md)
- [DFIR-01-L3 — DFIR Incidents Overview](dfir-01-l3.md)
- [DFIR-01-L4 — DFIR Methodology Quiz](dfir-01-l4.md)


### 2. Ir Preparation

- [Assets, CIA, SOC i zarządzanie ryzykiem](docs/02-ir-preparation/assets-soc-cia.md)
- [Incident Response Plan, DRP, GRC i jump kit](docs/02-ir-preparation/plans-grc.md)

#### Lab
- [DFIR-02-L1 — Network Assets](dfir-02-l1.md)
- [DFIR-02-L2 — CIA Triad Scenarios](dfir-02-l2.md)
- [DFIR-02-L3 — Incident Response Plan](dfir-02-l3.md)
- [DFIR-02-L4 — FLARE Installation](dfir-02-l4.md)

### 3. Ir Implementation

- [Triage, scoping, containment i eradication](docs/03-ir-implementation/triage-containment.md)
- [Chain of Custody i dokumentacja dowodów](docs/03-ir-implementation/chain-of-custody.md)

#### Lab
- [DFIR-03-L1 — Identification and Scoping](dfir-03-l1.md)
- [DFIR-03-L2 — Containing an Attack](dfir-03-l2.md)

### 4. Data Acquisition

- [Pozyskiwanie dysków, formaty i integralność](docs/04-data-acquisition/disk-imaging.md)
- [Pozyskiwanie pamięci RAM i maszyn wirtualnych](docs/04-data-acquisition/memory-capture.md)

#### Lab
- [DFIR-04-L1 — Drive Capture](dfir-04-l1.md)
- [DFIR-04-L2 — Advanced Drive Capture](dfir-04-l2.md)
- [DFIR-04-L3 — Memory Capture](dfir-04-l3.md)
- [DFIR-04-L4 — Built-in Memory Capture](dfir-04-l4.md)

### 5. Windows Live

- [Windows Live — USB, DNS i przeglądarki](docs/05-windows-live/usb-browser-dns.md)
- [Procesy, Prefetch, MRU, Shimcache i Jump Lists](docs/05-windows-live/process-registry-prefetch.md)

#### Lab
- [DFIR-05-L1 — DNS Cache and USB History](dfir-05-l1.md)
- [DFIR-05-L2 — Browser Investigation](dfir-05-l2.md)
- [DFIR-05-L3 — Prefetch Investigation](dfir-05-l3.md)
- [DFIR-05-L4 — VM Investigation](dfir-05-l4.md)

### 6. Windows Dead

- [Windows Dead — MBR, GPT, NTFS, MFT i PowerForensics](docs/06-windows-dead/ntfs-mft.md)
- [ADS, MFT extraction, file carving i magic numbers](docs/06-windows-dead/ads-carving.md)

#### Lab
- [DFIR-06-L1 — PowerForensics](dfir-06-l1.md)
- [DFIR-06-L2 — Alternate Data Stream (ADS) Forensics](dfir-06-l2.md)
- [DFIR-06-L3 — Image Carving](dfir-06-l3.md)
  
### 7. Memory Analysis

- [Memory forensics — Volatility, procesy, sieć, injection i dump](docs/07-memory-analysis/volatility.md)

#### Lab
- [DFIR-07-L1 — WannaCry](dfir-07-l1.md)
- [DFIR-07-L2 — Stuxnet](dfir-07-l2.md)
- [DFIR-07-L3 — Zeus](dfir-07-l3.md)
  
### 8. Linux Forensics

- [Linux Live Forensics — statyczne binaria, netcat i akwizycja](docs/08-linux-forensics/live-acquisition.md)
- [Linux FS — ext4, inodes, journal i TSK](docs/08-linux-forensics/filesystem.md)
- [Linux RAM, swap i /proc](docs/08-linux-forensics/memory-process.md)
  
#### Lab
- [DFIR-08-L1 — Forensic Acquisition](dfir-08-l1.md)
- [DFIR-08-L2 — Server Investigation](dfir-08-l2.md)
- [DFIR-08-L3 — Process Investigation](dfir-08-l3.md)

### 9. Log Analysis

- [Log Analysis — Windows, Linux i timeline](docs/09-log-analysis/windows-linux-logs.md)

#### Lab
- [DFIR-09-L1 — Event Viewer Investigation](dfir-09-l1.md)
- [DFIR-09-L2 — Event Viewer Tools](dfir-09-l2.md)
- [DFIR-09-L3 — Manipulate Log Files](dfir-09-l3.md)

### 10. Dfir Simulation

- [DFIR Simulation — Capture the Flag](docs/10-dfir-simulation/investigation-ctf.md)

#### Lab
- [DFIR-10-L1 — CTF: DFIR Investigation](dfir-10-l1.md)

### 11. Threat Hunting

- [Threat Hunting, Threat Intelligence, IOC, TIP i TLP](docs/11-threat-hunting/threat-intelligence.md)
- [Malware forensics, persistence hunting i process hollowing](docs/11-threat-hunting/malware-forensics.md)

#### Lab
- [DFIR-11-L1 — IOC Research](dfir-11-l1.md)
- [DFIR-11-L2 — Exploit Hunting](dfir-11-l2.md)
- [DFIR-11-L3 — Persistence Hunting](dfir-11-l3.md)

### 12. Static Malware

- [Static Malware Analysis — typy malware, hash i narzędzia](docs/12-static-malware/static-analysis.md)
- [Portable Executable (PE), DLL, importy i zasoby](docs/12-static-malware/pe-dll.md)

#### Lab
- [DFIR-12-L1 — Malware Investigation](dfir-12-l1.md)
- [DFIR-12-L2 — Malware Sample Investigation](dfir-12-l2.md)
- [DFIR-12-L3 — Static Malware Investigation](dfir-12-l3.md)
- [DFIR-12-L4 — Malware DLL Function Investigation](dfir-12-l4.md)

### 13. Dynamic Malware

- [Dynamic Malware Analysis — izolacja, Cuckoo, FLARE VM](docs/13-dynamic-malware/sandbox.md)
- [System Monitoring — Autoruns, Process Explorer, Procmon, Regshot](docs/13-dynamic-malware/monitoring.md)

#### Lab
- [DFIR-13-L1 — Cuckoo Installation and Investigation](dfir-13-l1.md)
- [DFIR-13-L2 — Malware Investigation](dfir-13-l2.md)
- [DFIR-13-L3 — Network Investigation](dfir-13-l3.md)

### 14. Network Forensics

- [Network Forensics — tcpdump, Wireshark, proxy i metodologia](docs/14-network-forensics/pcap-proxy.md)
- [Zeek Network Security Monitor — instalacja, logi i DNS tunneling](docs/14-network-forensics/zeek.md)

#### Lab
- [DFIR-14-L1 — Proxy Investigation](dfir-14-l1.md)
- [DFIR-14-L2 — DNS Tunnel Investigation](dfir-14-l2.md)
- [DFIR-14-L3 — Malware Investigation](dfir-14-l3.md)

### 15. Malware Defense

- [APT, persistence, anti-forensics i reverse engineering](docs/15-malware-defense/apt-anti-forensics.md)

#### Lab
- [DFIR-15-L1 — APT Investigation](dfir-15-l1.md)
- [DFIR-15-L2 — Advanced APT Investigation](dfir-15-l2.md)

## [Laboratories](docs/labs/index.md)

## Final Project

[Investigation Project](docs/projects/final-project.md)


## References

- [Command Reference](docs/reference/commands.md)
- [Original Commands](docs/reference/original-commands.md)
- [Glossary](docs/reference/glossary.md)
- [Protocols & Ports](docs/reference/protocols-ports.md)
- [Tools & Software](docs/reference/tools.md)
- [Resources](docs/reference/resources.md)


## Tools & Software

| Kategoria | Programy i technologie |
|---|---|
| Środowiska i wirtualizacja | SIFT Workstation, CAINE Live, REMnux, FLARE VM, Kali Linux, Ubuntu, Windows 7/10, VirtualBox, VMware, Hyper-V, RescueCD, NirSoft Launcher |
| Akwizycja i dyski | dd, Clonezilla, FTK Imager, FTK, EnCase, Acronis, OSFMount, QEMU-img, Autopsy, The Sleuth Kit, ewfmount, mmls, icat, ils, ffind, jls, jcat, fsstat, debugfs, analyzeMFT.py, PowerForensics, PhotoRec, Bulk Extractor, ExifTool, HxD, xxd, Binwalk, zsteg, WinRAR, unrar |
| RAM i host | DumpIt, FastDump, WinPmem, Volatility, Rekall, Redline, Fmem, LiME, LiMEaide, Swap Digger, BusyBox, static-binaries-i386, Netcat, lsof, netstat, Sysinternals Suite (Autoruns, Process Explorer, Procmon, Strings, Sigcheck, TCPView), Regshot, USBDeview, BrowsingHistoryView, WinPrefetchView, Magnet AXIOM, Event Viewer, Regedit, PowerShell, PSCP/PuTTY, Microsoft Log Parser 2.2, Log Parser Lizard |
| Malware analysis | PEview, PE-Bear, PEiD, Resource Hacker, Dependency Walker, UPX, IDA, OllyDbg, NASM, TASM, Cuckoo, FakeNet-NG, INetSim, Hybrid Analysis, ANY.RUN, Triage, Yomi, Joe Sandbox, theZoo, Metasploit/MSFvenom (omówienie), Mimikatz (artefakty), DNSCat2 (artefakty) |
| Sieć, SOC i hunting | Wireshark, NetworkMiner, mailsnarf, ssldump, tcpdump, Tcpreplay, Nmap, Burp Suite, Squid, Squid Cache Extractor, Zeek/zeek-cut/ZeekControl, Snort, Suricata, Lansweeper, T-Pot, THOR, THOR Lite, LOKI, ThreatConnect, AlienVault OTX, IBM X-Force, CrowdStrike, VirusTotal, AbuseIPDB, SiteReview, TweetFeed, SIEM, SOAR, EDR |

