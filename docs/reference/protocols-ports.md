# Protokoły i porty

| Protokół | Typowy port | Kontekst forensic |
|---|---|---|
| SSH/SCP | TCP 22 | transfer dowodów |
| HTTP | TCP 80 | export HTTP objects |
| HTTPS/TLS | TCP 443 | szyfrowane przepływy |
| DNS | UDP/TCP 53 | query, tunneling |
| mDNS | UDP 5353 | multicast discovery |
| Teredo | UDP 3544 | IPv6 over UDP |
| FTP | TCP 21 | scenariusz brute force |
| SMTP | TCP 25 | poczta, INetSim |
| SNMP | UDP 161/162 | odczyt/trap |
| Syslog | UDP/TCP 514 | kolekcja logów |
| NTP | UDP 123 | synchronizacja czasu |
| SMB | TCP 445 | dostęp do plików |
| RDP | TCP/UDP 3389 | LogonType 10 |
| IRC | TCP 6667 | emulowana usługa |
| TFTP | UDP 69 | emulowana usługa |
| ident | TCP 113 | emulowana usługa |
| time | TCP 37 | emulowana usługa |
| echo | TCP 7 | emulowana usługa |
| daytime | TCP 13 | emulowana usługa |
| Netcat | TCP 1337 (lab) | transfer artefaktów, nie standardowy port usługi |

[Spis wiedzy](../index.md)
