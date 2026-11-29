# Threat Hunting, Threat Intelligence, IOC, TIP i TLP

Threat hunting zakłada, że część zagrożeń mogła ominąć ochronę. Analizuje endpoint i sieć, aby odnaleźć niewykryte foothold, persistence, lateral movement i wyciek. Threat intelligence gromadzi, przetwarza, wzbogaca metadanymi i udostępnia informacje w postaci raportów i rekomendacji. CVE identyfikuje publicznie znane podatności; znajomość CVE pomaga szukać śladów w logach, nie potwierdza sama eksploatacji.

| IOC | Przykład |
|---|---|
| Atomic | IP, domena, URL |
| Calculated | hash pliku |
| Behavioral | nietypowa relacja procesów i połączenie z siecią |

TIP (Threat Intelligence Platform / Threat Exchange) agreguje feedy, koreluje wewnętrzne logi i informacje zewnętrzne, wzbogaca wskaźnik o kontekst. Integracja z SOAR wspiera decyzje o blokadzie, eskalacji i dalszym badaniu. Przykłady: ThreatConnect (wyszukiwanie IOC i raportów o narzędziach), AlienVault OTX, IBM X-Force, CrowdStrike. Cykl hunt zmienia okresowo obiekt analizy: endpoint, procesy, DNS/sieć, konta, pliki. Ustal hipotezę, scope i baseline; znajdź dowody za/przeciw, zbuduj detekcję i raport.

TLP (Traffic Light Protocol) określa zasady dystrybucji informacji. Uzupełnienie techniczne TLP 2.0: RED — tylko adresaci; AMBER — need-to-know w organizacji oraz u klientów, AMBER+STRICT — tylko organizacja; GREEN — społeczność, nie publicznie; CLEAR — publicznie. Nie umieszczaj materiałów prywatnych w GitHub. [CISA — TLP](https://www.cisa.gov/news-events/news/traffic-light-protocol-tlp-definitions-and-usage).

Narzędzia/źródła: AbuseIPDB (reputacja IP), Broadcom/Blue Coat Site Review (kategoryzacja URL), VirusTotal (hash/reputacja), TweetFeed, vx-underground, THOR/THOR Lite i LOKI (IOC scanning). Wyniki reputacji zależą od czasu, współdzielonych adresów IP i źródła.


## Nawigacja

- [Spis wiedzy](../index.md)
- [Laboratoria](../labs/index.md)
- [Polecenia](../reference/commands.md)
