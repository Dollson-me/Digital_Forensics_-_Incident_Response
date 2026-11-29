# Assets, CIA, SOC i zarządzanie ryzykiem

**Asset** — zasób fizyczny (ludzie, maszyny, sieci) lub niematerialny (dane, własność intelektualna, funkcje, procesy, usługi, software). Atrybuty: wartość, krytyczność, wpływ na cele biznesowe. Risk management identyfikuje zagrożenia i podatności i pozwala ograniczyć ryzyko do akceptowalnego poziomu. Nie istnieje gwarancja 100% bezpieczeństwa.

| Zasada | Definicja | Przykład naruszenia |
|---|---|---|
| Confidentiality | dostęp wyłącznie upoważnionych | wykradzenie bazy kont |
| Integrity | dane wiarygodne i niezmienione bez uprawnienia | manipulacja wartościami akcji przez SQLi |
| Availability | dostęp w wymaganym czasie | Mirai DDoS na dostawcę DNS |
| Privacy | poufność i przetwarzanie zgodne z przepisami i polityką | ujawnienie danych osobowych |

Dane mogą być at rest, in transit lub in use. Błędy pracowników również naruszają CIA. Integralność wymaga uwzględnienia zmian, na których polegają inni użytkownicy.

## Security Operations Center

SOC monitoruje krytyczne zasoby, wykrywa, analizuje i odpowiada na zdarzenia. Model top-down: kierownictwo wyznacza politykę i decyzje; bottom-up: obserwacje specjalistów wpływają na kierownictwo. SOC może być wewnętrzny, zewnętrzny lub hybrydowy (lokalne osoby znają zasoby i wdrażają mitigację, zewnętrzny zespół dostarcza analizę).

| Rola | Odpowiedzialność |
|---|---|
| Tier 1 | triage alarmów, eskalacja |
| Tier 2 | śledzenie incydentu, containment, eradication; kursowy przykład 3–5 lat doświadczenia |
| Tier 3 | złożone dochodzenia DFIR, mentoring; przykład 5+ lat |
| SOC Manager | operacje, komunikacja, personel, raport do CISO |
| CISO | program security, ryzyko, podatności, IR |
| CEO / Board | ryzyko i decyzje strategiczne |
| PR / Public Affairs | komunikaty zewnętrzne |
| IT / System / Network / NOC | infrastruktura, logi, odtworzenie, obserwacja anomalii |
| Help Desk | pierwsze zgłoszenia i skala problemu |
| Legal / HR / Information Assurance | zgodność, insider threat, polityki |
| BCP/DR / Physical Security / konsultanci | ciągłość, ćwiczenia i specjalistyczne wsparcie |

RACI: Responsible (wykonuje), Accountable (odpowiada za rezultat), Consulted (konsultowany), Informed (informowany). Macierz obejmuje m.in. identyfikację, priorytet, eskalację, incydent poważny i recovery. W modelu SOC uwzględnij dostępność 24/7, budżet, rekrutację, szkolenia, retencję i playbooki. Zapobieganie wypaleniu: mentoring Tier 3, treningi, ćwiczenia CTF.


## Nawigacja

- [Spis wiedzy](../index.md)
- [Laboratoria](../labs/index.md)
- [Polecenia](../reference/commands.md)
