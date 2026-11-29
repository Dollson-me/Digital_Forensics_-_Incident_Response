# Short Practices — Swap, WannaCry i Traffic Capture

## Swap Inspection

Cel: przeanalizować swap i wydobyć użyteczne artefakty. 1. Sprawdź zawartość swap przez Swap Digger w kontrolowanym środowisku. 2. Ustal lokalizację (`swapon -s`). 3. Zabezpiecz obraz swap/dysku do analizy offline. 4. Porównaj wyniki z obrazu i stanu live. Zapisz typy artefaktów, nie publikuj sekretów. [Linux RAM](../08-linux-forensics/memory-process.md).

## Malware Investigation — WannaCry

Cel: analiza WannaCry w Cuckoo Sandbox. Oryginalny przebieg: zlokalizowanie próbki w theZoo, konfiguracja Cuckoo, przekazanie próbki do sandboxa, analiza raportu. Próbki nie są częścią wiki. Nie wykonuj ich na systemie produkcyjnym. Zapisz drzewo procesów, modyfikacje FS/registry i sieć; sprawdź IOC. [Sandbox](../13-dynamic-malware/sandbox.md).

## Traffic Capture

1. Uruchom tcpdump na interfejsie izolowanej sieci labowej.
2. Wykonaj skan własnej VM.
3. Zatrzymaj capture i przeanalizuj pakiety, SYN/SYN-ACK/RST i odpowiedzi usług.

```bash
sudo tcpdump -i eth0 -nn -w traffic.pcap
# w drugim terminalu, wyłącznie własna VM:
nmap -sT 192.168.56.101
# po zakończeniu tcpdump:
tcpdump -nn -r traffic.pcap
```

[Network Forensics](../14-network-forensics/pcap-proxy.md) · [Laboratoria](index.md)
