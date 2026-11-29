# Zeek Network Security Monitor — instalacja, logi i DNS tunneling

Zeek (dawniej Bro) to open-source NSM, analizuje protokoły i zachowania, tworzy strukturalne logi z live traffic lub PCAP. Wspiera sygnatury i analizę semantyczną/anomalie. Skrypty policy rozszerzają detekcję. ZeekControl zarządza konfiguracją live (`zeekctl install`, `start`, `deploy`, `status`). Logi zwykle w `/usr/local/zeek/logs/current/` zależnie od instalacji; offline zapisuje w katalogu roboczym.

## Instalacja ze źródeł — polecenia zajęciowe

```bash
sudo apt-get install cmake make gcc g++ flex libfl-dev bison libpcap-dev libssl-dev python3 python3-dev swig zlib1g-dev
sudo apt-get install python3-git python3-semantic-version
git clone --recurse-submodules https://github.com/zeek/zeek
cd zeek
./configure
make
sudo make install
export PATH=/usr/local/zeek/bin:$PATH
zeek --version
```

Historyczne zależności mogą się różnić. Wersja projektu: Zeek 7.0.0-dev.380. Oficjalna instrukcja: https://docs.zeek.org/en/master/install.html. Sprawdź źródło i wersję przed kompilacją.

```bash
mkdir -p investigation
mv investigate_me.pcap investigation/
cd investigation
zeek -r investigate_me.pcap
zeek -Cr investigate_me.pcap policy/frameworks/files/hash-all-files.zeek
```

`-r` odczyt PCAP; `-C` ignoruje checksum (np. checksum offload, odnotuj tę decyzję). W projekcie używano też pełnej ścieżki `/home/hakka/zeek/scripts/policy/frameworks/files/hash-all-files.zeek`; lokalizacja zależy od instalacji. Log `files.log` po włączeniu policy może zawierać MD5/SHA1/SHA256, zależnie od ustawień.

| Log | Pola i interpretacja |
|---|---|
| conn.log | ts, uid, id.orig_h/p, id.resp_h/p, proto, service, duration, orig_bytes, resp_bytes, conn_state, history, missed_bytes, pakiety |
| dns.log | query, qtype, rcode, answers, origin/responder |
| http.log | host, uri, method, status_code, user_agent |
| files.log | fuid, conn_uids, tx_hosts, rx_hosts, mime_type, md5, sha1, sha256 |
| ssl.log | TLS, server_name, cert i parametry sesji zależnie od wersji |
| tunnel.log | tunnel_type, action, IP/port, DISCOVER/CLOSE |
| weird.log, notice.log, reporter.log | anomalie, notices, komunikaty |
| known_hosts.log, loaded_scripts.log, stats.log, packet_filter.log | kontekst |

TSV nagłówki `#separator`, `#set_separator`, `#empty_field`, `#unset_field`, `#path`, `#open`, `#fields`, `#types`, `#close` określają format. `zeek-cut` wybiera kolumny, `-d` formatuje timestamp. `sort -k2,2` sortuje drugą kolumnę, `sort -uk3,3` deduplikuje wg trzeciego pola, więc może ukryć wiele różnych plików o tym samym polu — najpierw zachowaj pełny wynik.

```bash
cat dns.log | zeek-cut ts id.resp_h query | sort -k2,2
zeek-cut ts service resp_bytes id.resp_h < conn.log | awk '$2=="ssl" && $3>1000 {print $4}'
zeek-cut -d ts rx_hosts tx_hosts mime_type md5 < files.log
zeek-cut -d ts rx_hosts tx_hosts mime_type md5 < files.log | grep -i 'dos'
```

**DNS tunneling** — przenoszenie danych przez zapytania/odpowiedzi DNS (np. zakodowane etykiety, nietypowe TXT, wiele długich losowych subdomen). Podejrzane są częstotliwość, długość, entropia i nietypowa domena, lecz nie dowodzą same ataku. Koreluj query, odpowiedź, host, czasy, przepływy i proces. Teredo to tunelowanie IPv6 przez UDP (3544), nie to samo co DNS tunneling. `tunnel.log` wskazuje typ i moment wykrycia/zamknięcia tunelu; nie zakładaj automatycznie złośliwości.


## Nawigacja

- [Spis wiedzy](../index.md)
- [Laboratoria](../labs/index.md)
- [Polecenia](../reference/commands.md)

## Oryginalny zapis poleceń z zajęć

Poniższy zapis zachowuje również historyczną składnię i literówki. Nie jest skryptem do wykonania w całości. Zobacz [pełny rejestr oraz oddzielne uwagi techniczne](../reference/original-commands.md).

### Zeek — instalacja i analiza DNS

```text
sudo apt-get install cmake make gcc g++ flex libfl-dev bison libpcap-dev libssl-dev python3 python3-dev swig zlib1g-dev
sudo apt-get install python3-git python3-semantic-version
git clone --recurse-submodules [https://github.com/zeek/zeek](https://github.com/zeek/zeek)
./configure
make
make install
export PATH=/usr/local/zeek/bin:$PATH
cat dns.log | zeek-cut ts id.resp_h query | sort -k2,2
```
