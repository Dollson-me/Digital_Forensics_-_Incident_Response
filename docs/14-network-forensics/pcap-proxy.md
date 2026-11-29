# Network Forensics — tcpdump, Wireshark, proxy i metodologia

Źródła: full packet capture (pełne pakiety, koszt miejsca), logi urządzeń/IDS/proxy (wybrane dane), NetFlow (metadata przepływu: adresy, porty, protokół, czas, wolumen; bez pełnego payload). Przechwytywanie ze SPAN/TAP, hosta lub funkcji capture na urządzeniu sieciowym. Zakres musi być autoryzowany.

```bash
sudo tcpdump -D
sudo tcpdump -i eth0 -nn -s 0 -w traffic.pcap
sudo tcpdump -i eth0 -c 100 -v 'host 192.168.23.130 and port 80'
tcpdump -nn -r traffic.pcap
```

`-i` interfejs, `-c` liczba pakietów, `-v` verbose, `-w` zapis, `-r` odczyt, `host`/`port` filtr BPF, `src`/`dst` kierunek, `and/or/not` złożone wyrażenia. W urządzeniu sieciowym wybierz interfejs, limit, długość pakietu i filtr. Wireshark: Statistics → Protocol Hierarchy (udziały protokołów), Endpoints (hosty), Conversations (pary), I/O Graphs (czas), Follow TCP/HTTP Stream, File → Export Objects → HTTP. Filtry wyświetlania różnią się od BPF:

```text
ip.src == 192.168.23.130 && http
ip.addr == 192.168.23.129
http.request
dns || icmpv6
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

IDS (np. Snort/Suricata) dopasowuje sygnatury i daje kontekst (adresy, porty, klasyfikacja). Tcpreplay umożliwia odtworzenie PCAP w izolowanej sieci testowej z IDS; nigdy nie odtwarzaj nieznanego ruchu w sieci produkcyjnej. Offline IDS może analizować PCAP bez wysyłania pakietów. Alert to punkt startowy, nie dowód. Przykład historyczny alertu ETPRO SocEng/Gholish JS Web Inject Inbound: `166.62.111.64 → 172.16.4.205`.

## Proxy

Proxy pośredniczy między klientem a serwerem, wspiera filtrowanie, caching, kontrolę dostępu i inspekcję. Forward proxy działa w imieniu klienta; reverse proxy przed serwerem. Burp Proxy pozwala analizować żądania aplikacji. Squid to proxy cache (m.in. HTTP), logs `access.log` (żądania, status, czas, bajty, klient, URL, cache result), `cache.log` (błędy/debug). Cache zwykle `/var/spool/squid`, zależnie od konfiguracji. Squid Cache Extractor parsuje cache do JSON, który można indeksować w Elastic; carving może ujawnić zasoby. TLS ogranicza widoczność treści, jeśli nie ma autoryzowanego terminowania.

## Investigation Flow

1. Sprawdź sygnatury IDS.
2. Zidentyfikuj odchylenia w statystykach.
3. Ustal kluczowe stacje.
4. Filtruj wg IOC i zebranych informacji.
5. Analizuj dane protokołów i koreluj z hostem.


## Nawigacja

- [Spis wiedzy](../index.md)
- [Laboratoria](../labs/index.md)
- [Polecenia](../reference/commands.md)
