# DFIR & Threat Hunting 

Baza wiedzy technicznej do Digital Forensics, Incident Response, Threat Hunting i malware analysis.

## Learning Path

[Learning Path](LEARNING-PATH.md) 

## Knowledge Base 

### 01 Introduction

- [Digital Forensics, Incident Response i Threat Hunting](docs/01-introduction/dfir-process.md)
- [Narzędzia i środowiska forensic](docs/01-introduction/toolsets-environments.md)

### 02 Ir Preparation

- [Assets, CIA, SOC i zarządzanie ryzykiem](docs/02-ir-preparation/assets-soc-cia.md)
- [Incident Response Plan, DRP, GRC i jump kit](docs/02-ir-preparation/plans-grc.md)

### 03 Ir Implementation

- [Triage, scoping, containment i eradication](docs/03-ir-implementation/triage-containment.md)
- [Chain of Custody i dokumentacja dowodów](docs/03-ir-implementation/chain-of-custody.md)

### 04 Data Acquisition

- [Pozyskiwanie dysków, formaty i integralność](docs/04-data-acquisition/disk-imaging.md)
- [Pozyskiwanie pamięci RAM i maszyn wirtualnych](docs/04-data-acquisition/memory-capture.md)

### 05 Windows Live

- [Windows Live — USB, DNS i przeglądarki](docs/05-windows-live/usb-browser-dns.md)
- [Procesy, Prefetch, MRU, Shimcache i Jump Lists](docs/05-windows-live/process-registry-prefetch.md)

### 06 Windows Dead

- [Windows Dead — MBR, GPT, NTFS, MFT i PowerForensics](docs/06-windows-dead/ntfs-mft.md)
- [ADS, MFT extraction, file carving i magic numbers](docs/06-windows-dead/ads-carving.md)

### 07 Memory Analysis

- [Memory forensics — Volatility, procesy, sieć, injection i dump](docs/07-memory-analysis/volatility.md)

### 08 Linux Forensics

- [Linux Live Forensics — statyczne binaria, netcat i akwizycja](docs/08-linux-forensics/live-acquisition.md)
- [Linux FS — ext4, inodes, journal i TSK](docs/08-linux-forensics/filesystem.md)
- [Linux RAM, swap i /proc](docs/08-linux-forensics/memory-process.md)

### 09 Log Analysis

- [Log Analysis — Windows, Linux i timeline](docs/09-log-analysis/windows-linux-logs.md)

### 10 Dfir Simulation

- [DFIR Simulation — Capture the Flag](docs/10-dfir-simulation/investigation-ctf.md)

### 11 Threat Hunting

- [Threat Hunting, Threat Intelligence, IOC, TIP i TLP](docs/11-threat-hunting/threat-intelligence.md)
- [Malware forensics, persistence hunting i process hollowing](docs/11-threat-hunting/malware-forensics.md)

### 12 Static Malware

- [Static Malware Analysis — typy malware, hash i narzędzia](docs/12-static-malware/static-analysis.md)
- [Portable Executable (PE), DLL, importy i zasoby](docs/12-static-malware/pe-dll.md)

### 13 Dynamic Malware

- [Dynamic Malware Analysis — izolacja, Cuckoo, FLARE VM](docs/13-dynamic-malware/sandbox.md)
- [System Monitoring — Autoruns, Process Explorer, Procmon, Regshot](docs/13-dynamic-malware/monitoring.md)

### 14 Network Forensics

- [Network Forensics — tcpdump, Wireshark, proxy i metodologia](docs/14-network-forensics/pcap-proxy.md)
- [Zeek Network Security Monitor — instalacja, logi i DNS tunneling](docs/14-network-forensics/zeek.md)

### 15 Malware Defense

- [APT, persistence, anti-forensics i reverse engineering](docs/15-malware-defense/apt-anti-forensics.md)

## [Laboratories](docs/labs/index.md)

## Final Project

- [Investigation Project]docs/projects/final-project.md)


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

