# Digital Forensics, Incident Response i Threat Hunting

## Definicje i cele

**Digital Forensics (DF)** — identyfikacja, pozyskiwanie, badanie i interpretacja danych cyfrowych z urządzeń oraz sieci z zachowaniem integralności i udokumentowanego łańcucha nadzoru. Artefakt to obiekt lub ślad uzyskany z danych, np. wpis rejestru, proces, rekord połączenia, plik lub metadane. Dowód to informacja pozwalająca wykazać określony fakt w sprawie. Nie każdy artefakt jest dowodem; istotność, pochodzenie i sposób zabezpieczenia muszą być ocenione.

Etapy DF: **collection** (terminowe gromadzenie i kategoryzowanie), **examination** (selekcja istotnego materiału z użyciem właściwych narzędzi), **analysis** (wyjaśnienie zdarzeń i korelacja), **reporting** (przedstawienie ustaleń odbiorcy). Raport sądowy wymaga udokumentowania dowodów, a wewnętrzny może skupiać się na naruszeniach polityki i procedur. Model bazuje na NIST SP 800-86.

**Incident Response (IR)** — zorganizowana odpowiedź na incydent: przygotowanie, wykrycie i analiza, ograniczenie, usunięcie przyczyny, odtworzenie i czynności po incydencie. Celem jest zapobieżenie dalszym szkodom. Źródła alarmów: firewall, IDS/IPS, AV, EDR, SIEM. Przykład: brute-force FTP wobec jednego konta może uzasadniać czasową blokadę konta; atak na wiele kont może wymagać izolacji usługi.

**DFIR** — równoległa realizacja IR i DF: ograniczenie zagrożenia oraz zabezpieczanie i analizowanie śladów w celu odtworzenia zdarzeń. Materiał pochodzi z logów, dysków, RAM i sieci; analityk z zespołem prawnym ocenia dowody, odtwarza sposób ataku i sporządza raport.

**Threat Hunting** — proaktywne, ciągłe poszukiwanie niewykrytych zagrożeń przez porównywanie zachowania systemu z baseline, stawianie hipotez oraz sprawdzanie artefaktów. **Threat Intelligence** dostarcza kontekst i informacje do podejmowania decyzji.

| Obszar | Kiedy (model kursowy) | Cel | Typowa rola |
|---|---|---|---|
| Digital Forensics | po ataku | dowody | Tier 3 |
| Incident Response | podczas ataku | ograniczenie szkód | Tier 2 |
| Threat Hunting | ciągle | zagrożenia niewykryte | Tier 3 |

Każdy z obszarów obejmuje host i sieć. W praktyce DF może zaczynać się już podczas IR.

```mermaid
flowchart LR
 A[Plan IR] --> B[Atak] --> C[Detekcja] --> D[Wykonanie planu IR] --> E[Dochodzenie DF]
 C --> F[Zabezpieczenie dowodów] --> E
```

## Analiza live i dead

- **Live/online**: system pracuje; dostępne są procesy, połączenia, RAM i zmiany w czasie rzeczywistym. Narzędzia same zmieniają stan systemu, dlatego zapisuje się ich wpływ.
- **Dead/offline**: analiza wyłączonego systemu lub zabezpieczonej kopii dysku, plików hibernacji, pagefile i zrzutów RAM. Umożliwia wielokrotne badanie w izolacji.
- **Host forensics**: pliki, procesy (PID), RAM, logi, cache (DNS, historia, cookies, MRU), nośniki USB, skrypty startowe.
- **Network forensics**: analiza PCAP i logów sieciowych, Wireshark, NetworkMiner, SIEM, mailsnarf, ssldump. Danych zaszyfrowanych nie należy interpretować jako jawnej zawartości.

## Scenariusze

**Phishing / social engineering**: sprawdź wiadomość, załączniki i URL bez uruchamiania; ustal czy użytkownik kliknął, jakie kontrolki zadziałały, ogranicz skutki i usuń zagrożenie. Pozyskaj logi bram pocztowych i kopię wiadomości; zbadaj linki/kod w izolacji. Poszukaj podobnych wiadomości u innych odbiorców. Honeypot i honeytoken mogą ujawnić dalsze zachowanie intruza.

**Defacement**: nieuprawniona modyfikacja serwera WWW. Ustal sposób modyfikacji, zabezpiecz obraz serwera, logi, RAM i dysk; odtwórz z zaufanej kopii tylko do odczytu po ustaleniu przyczyny. Rozważ trwały dostęp oraz insider threat.

**Trojan**: złośliwa funkcja ukryta w pozornie legalnym programie dostarczonym np. pocztą. Ustal źródło, czy plik wykonano, jakie kontrole zawiodły; izoluj, pozyskaj próbkę, przeprowadź analizę statyczną i dynamiczną, usuń przyczynę.


## Nawigacja

- [Spis wiedzy](../index.md)
- [Laboratoria](../labs/index.md)
- [Polecenia](../reference/commands.md)
