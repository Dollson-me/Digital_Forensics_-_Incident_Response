# DFIR & Threat Hunting — Knowledge Base

Samodzielna baza wiedzy technicznej do nauki Digital Forensics, Incident Response, Threat Hunting i malware analysis.

[Learning Path](LEARNING-PATH.md) · [Spis wiedzy](docs/index.md) · [Laboratoria](docs/labs/index.md) · [Final Project](docs/projects/final-project.md)

## 01 Introduction

- [Digital Forensics, Incident Response i Threat Hunting](docs/01-introduction/dfir-process.md)
- [Narzędzia i środowiska forensic](docs/01-introduction/toolsets-environments.md)

## 02 Ir Preparation

- [Assets, CIA, SOC i zarządzanie ryzykiem](docs/02-ir-preparation/assets-soc-cia.md)
- [Incident Response Plan, DRP, GRC i jump kit](docs/02-ir-preparation/plans-grc.md)

## 03 Ir Implementation

- [Triage, scoping, containment i eradication](docs/03-ir-implementation/triage-containment.md)
- [Chain of Custody i dokumentacja dowodów](docs/03-ir-implementation/chain-of-custody.md)

## 04 Data Acquisition

- [Pozyskiwanie dysków, formaty i integralność](docs/04-data-acquisition/disk-imaging.md)
- [Pozyskiwanie pamięci RAM i maszyn wirtualnych](docs/04-data-acquisition/memory-capture.md)

## 05 Windows Live

- [Windows Live — USB, DNS i przeglądarki](docs/05-windows-live/usb-browser-dns.md)
- [Procesy, Prefetch, MRU, Shimcache i Jump Lists](docs/05-windows-live/process-registry-prefetch.md)

## 06 Windows Dead

- [Windows Dead — MBR, GPT, NTFS, MFT i PowerForensics](docs/06-windows-dead/ntfs-mft.md)
- [ADS, MFT extraction, file carving i magic numbers](docs/06-windows-dead/ads-carving.md)

## 07 Memory Analysis

- [Memory forensics — Volatility, procesy, sieć, injection i dump](docs/07-memory-analysis/volatility.md)

## 08 Linux Forensics

- [Linux Live Forensics — statyczne binaria, netcat i akwizycja](docs/08-linux-forensics/live-acquisition.md)
- [Linux FS — ext4, inodes, journal i TSK](docs/08-linux-forensics/filesystem.md)
- [Linux RAM, swap i /proc](docs/08-linux-forensics/memory-process.md)

## 09 Log Analysis

- [Log Analysis — Windows, Linux i timeline](docs/09-log-analysis/windows-linux-logs.md)

## 10 Dfir Simulation

- [DFIR Simulation — Capture the Flag](docs/10-dfir-simulation/investigation-ctf.md)

## 11 Threat Hunting

- [Threat Hunting, Threat Intelligence, IOC, TIP i TLP](docs/11-threat-hunting/threat-intelligence.md)
- [Malware forensics, persistence hunting i process hollowing](docs/11-threat-hunting/malware-forensics.md)

## 12 Static Malware

- [Static Malware Analysis — typy malware, hash i narzędzia](docs/12-static-malware/static-analysis.md)
- [Portable Executable (PE), DLL, importy i zasoby](docs/12-static-malware/pe-dll.md)

## 13 Dynamic Malware

- [Dynamic Malware Analysis — izolacja, Cuckoo, FLARE VM](docs/13-dynamic-malware/sandbox.md)
- [System Monitoring — Autoruns, Process Explorer, Procmon, Regshot](docs/13-dynamic-malware/monitoring.md)

## 14 Network Forensics

- [Network Forensics — tcpdump, Wireshark, proxy i metodologia](docs/14-network-forensics/pcap-proxy.md)
- [Zeek Network Security Monitor — instalacja, logi i DNS tunneling](docs/14-network-forensics/zeek.md)

## 15 Malware Defense

- [APT, persistence, anti-forensics i reverse engineering](docs/15-malware-defense/apt-anti-forensics.md)

## Praktyka i reference

- [Laboratoria](docs/labs/index.md)
- [Final Project](docs/projects/final-project.md)
- [Command Reference](docs/reference/commands.md)
- [Programy](docs/reference/tools.md)
- [Protokoły i porty](docs/reference/protocols-ports.md)
- [Glossary](docs/reference/glossary.md)
- [Zasoby](docs/reference/resources.md)

## Programy i narzędzia

| Kategoria | Programy i technologie |
|---|---|
| Środowiska i wirtualizacja | SIFT Workstation, CAINE Live, REMnux, FLARE VM, Kali Linux, Ubuntu, Windows 7/10, VirtualBox, VMware, Hyper-V, RescueCD, NirSoft Launcher |
| Akwizycja i dyski | dd, Clonezilla, FTK Imager, FTK, EnCase, Acronis, OSFMount, QEMU-img, Autopsy, The Sleuth Kit, ewfmount, mmls, icat, ils, ffind, jls, jcat, fsstat, debugfs, analyzeMFT.py, PowerForensics, PhotoRec, Bulk Extractor, ExifTool, HxD, xxd, Binwalk, zsteg, WinRAR, unrar |
| RAM i host | DumpIt, FastDump, WinPmem, Volatility, Rekall, Redline, Fmem, LiME, LiMEaide, Swap Digger, BusyBox, static-binaries-i386, Netcat, lsof, netstat, Sysinternals Suite (Autoruns, Process Explorer, Procmon, Strings, Sigcheck, TCPView), Regshot, USBDeview, BrowsingHistoryView, WinPrefetchView, Magnet AXIOM, Event Viewer, Regedit, PowerShell, PSCP/PuTTY, Microsoft Log Parser 2.2, Log Parser Lizard |
| Malware analysis | PEview, PE-Bear, PEiD, Resource Hacker, Dependency Walker, UPX, IDA, OllyDbg, NASM, TASM, Cuckoo, FakeNet-NG, INetSim, Hybrid Analysis, ANY.RUN, Triage, Yomi, Joe Sandbox, theZoo, Metasploit/MSFvenom (omówienie), Mimikatz (artefakty), DNSCat2 (artefakty) |
| Sieć, SOC i hunting | Wireshark, NetworkMiner, mailsnarf, ssldump, tcpdump, Tcpreplay, Nmap, Burp Suite, Squid, Squid Cache Extractor, Zeek/zeek-cut/ZeekControl, Snort, Suricata, Lansweeper, T-Pot, THOR, THOR Lite, LOKI, ThreatConnect, AlienVault OTX, IBM X-Force, CrowdStrike, VirusTotal, AbuseIPDB, SiteReview, TweetFeed, SIEM, SOAR, EDR |

## Linki z zajęć i dokumentacja

- <https://www.lansweeper.com/>
- <https://pranx.com/hacker/>
- <https://www.caine-live.net/page5/page5.html>
- <https://deb.parrot.sh/direct/parrot/iso/caine/caine13.0.iso>
- <https://www.sans.org/tools/sift-workstation/>
- <https://nofluffjobs.com/>
- <https://github.com/telekom-security/tpotce>
- <https://ithardware.pl/aktualnosci/szyfrowanie_bitlockerem_zlamane_w_43_s_przy_uzyciu_sprzetu_za_niecale_10_usd-31493.html>
- <https://caine.mirror.garr.it/caine/caine11.0.iso>
- <https://cfitaly.net/caine/caine11.0.iso>
- <http://ftp.halifax.rwth-aachen.de/caine/caine11.0.iso>
- <https://www.theverge.com/2024/4/1/24117929/google-incognito-browsing-data-delete-class-action-settlement>
- <https://sekurak.pl/alternate-data-streams-ads/>
- <https://kapitanhack.pl/2020/07/31/nieskategoryzowane/nowe-sposoby-na-posrednie-uruchomienie-programow-w-windows/>
- <https://www.autopsy.com/download/>
- <https://www.sharepointdiary.com/2020/12/how-to-sign-powershell-script.html>
- <https://niebezpiecznik.pl/post/jak-wykryc-fotomontaz/>
- <https://mh-nexus.de/en/hxd/>
- <https://toolstud.io/photo/filesize.php>
- <https://github.com/static-linux/static-binaries-i386>
- <https://lizard-labs.com/log_parser_lizard.aspx>
- <https://en.wikipedia.org/wiki/List_of_file_signatures>
- <https://www.nirsoft.net/utils/browsing_history_view.html>
- <https://pagedout.institute/>
- <https://twitter.com/vxunderground/status/1553448238694408192>
- <https://tweetfeed.live/>
- <https://www.cisa.gov/news-events/news/traffic-light-protocol-tlp-definitions-and-usage>
- <https://www.youtube.com/watch?v=5IyGiEajltM>
- <https://www.nextron-systems.com/thor/>
- <https://github.com/Neo23x0/Loki>
- <https://www.nextron-systems.com/thor-lite/>
- <https://cybersecuritynews.com/rozena-backdoor-malware/>
- <https://www.humblebundle.com/books/cybersecurity-pearson-books?hmb_source=&hmb_medium=product_tile&hmb_campaign=mosaic_section_1_layout_index_2_layout_type_threes_tile_index_3_c_cybersecuritypearson_bookbundle&_gl=1*o7fg61*_up*MQ..&gclid=Cj0KCQjwmMayBhDuARIsAM9HM8fhCZLLGtaXQujOTlXLTq0dt2a_WnqB3fG91-4quudx8Yj-r4GrZ7saAuJmEALw_wcB>
- <https://cuckoo.cert.ee/>
- <https://tria.ge/dashboard>
- <https://www.hybrid-analysis.com/>
- <https://yomi.yoroi.company/upload>
- <https://any.run/>
- <https://www.abuseipdb.com/>
- <https://sitereview.bluecoat.com/>
- <https://github.com/ytisf/theZoo>
- <https://docs.zeek.org/en/master/install.html>
- <https://github.com/zeek/zeek>
- <https://learn.microsoft.com/pl-pl/security/privileged-access-workstations/privileged-access-access-model>
- <https://allegro.pl/oferta/adapter-przejsciowka-pcie-x16-m-2-ssd-nvme-15160952860?utm_feed=aa34192d-eee2-4419-9a9a-de66b9dfae24&utm_source=google&utm_medium=cpc&utm_campaign=_elktrk_komputery_akcesoria_pla_pmax&ev_campaign_id=17966335850&gad_source=1&gclid=Cj0KCQjwu8uyBhC6ARIsAKwBGpS0K-f-g5W92z-n-Nut01G8OWW9rab7XY_eJ7ef7qrSmDXikJVgDpoaAsTZEALw_wcB>
- <https://www.cgsecurity.org/>
- <https://winpmem.velocidex.com/docs/usage/>
- <https://aka.ms/pscore6>
- <http://nmap.org>
- <https://www.sleuthkit.org/autopsy/>
- <https://powerforensics.readthedocs.io/en/latest/>
- <https://github.com/volatilityfoundation/volatility/wiki/Command-Reference>
- <https://www.hackingnote.com/en/linux/module/>
- <http://www.geeks3d.com/forums/index.php/topic,5243.0.html>
- <https://www.computerhope.com/jargon/l/loop-device.htm>
- <https://www.ultimatewindowssecurity.com>
- <https://hackernewsdog.com/how-to-use-resource-hacker-static-malware-analysis/>
- <https://cuckoosandbox.org/>
- <https://www.joesandbox.com/>
- <https://www.varonis.com/blog/what-is-a-proxy-server/>
- <https://wiki.wireshark.org/Statistics>

Linki do paczek z ograniczonym dostępem przechowuj osobno. Szczegóły brakujących kart laboratoriów zaznaczono w konkretnych ćwiczeniach.

- [Oryginalne polecenia z zajęć — pełny rejestr](docs/reference/original-commands.md)
