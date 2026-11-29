# Triage, scoping, containment i eradication

Playbook SOC prowadzi od walidacji alarmu do priorytetyzacji. Scenariusze: nośnik zewnętrzny, attrition/brute force, web XSS, e-mail phishing, impersonation/on-path, improper usage, kradzież urządzenia, szpiegostwo. Incydent może zgłosić zespół, dostawca zewnętrzny lub organy ścigania. SOAR agreguje alarmy, automatyzuje playbooki oraz odpowiedź z minimalną interakcją (np. usunięcie wiadomości złośliwej wg feedu i powiadomienie). Wykrywanie nieznanych zagrożeń wymaga baseline i analizy historycznej; kurs zaleca minimum trzy miesiące logów, faktyczna retencja zależy od ryzyka.

**FIR** — Function (wpływ na działanie), Information (wrażliwość danych), Recovery (trudność odzyskania). Wstępna analiza i priorytetyzacja to **triage**. Ustal hosty, konta, zakres czasu, wektor wejścia, dalszą propagację i skutki. Zapisz hipotezy, nie myl ich z potwierdzonymi faktami.

| Strategia containment | Działanie |
|---|---|
| Blocklist/allowlist | blokada/dopuszczenie obiektu, np. IP/domeny |
| Segmentation | oddzielenie zainfekowanych segmentów |
| IOC | aktualizacja reguł i blokad wg wskaźników |
| Black holing shunt | odrzucenie ruchu DDoS przed celem |
| Email filtering | reguły i sygnatury phishingu |
| Host isolation | odłączenie lub kwarantanna hosta |

Przed działaniem oceń możliwość zachowania dowodów i ryzyko dalszych szkód. Zaplanuj krótko- i długoterminową izolację, nie czekaj na pierwszy incydent. Honeypoty zbierają informacje o zachowaniach. **Eradication** usuwa zagrożenie po identyfikacji wszystkich zainfekowanych hostów i przyczyny pierwotnej. **Recovery** odtwarza systemy z czystych kopii, weryfikuje je i monitoruje nawroty.

## Intelligence gathering

IOC: IP C2, domena, URL, hash, temat wiadomości. TTP: tactics (cel wysokiego poziomu), techniques (metoda działania), procedures (konkretny wzorzec zachowania). Źródła: US-CERT, ISAC, NVD, PSIRT, badacze i dostawcy. Advisory to raport o podatnościach lub zagrożeniach, bulletin to krótkie powiadomienie. Threat intelligence report przetwarza dane na rekomendacje; konfiguracje narzędzi mogą obejmować reguły IDS/IPS, ACL i sposoby usuwania zagrożeń. Threat hunting: szukaj IOC, analizuj logi, porównuj z baseline i udostępniaj w dozwolonych kanałach.


## Nawigacja

- [Spis wiedzy](../index.md)
- [Laboratoria](../labs/index.md)
- [Polecenia](../reference/commands.md)
