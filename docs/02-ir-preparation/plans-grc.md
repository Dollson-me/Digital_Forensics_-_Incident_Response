# Incident Response Plan, DRP, GRC i jump kit

## Plan IR: NIST SP 800-61 Rev. 2 / SANS

| NIST (model historyczny) | SANS | Działania |
|---|---|---|
| Preparation | Preparation | zdefiniuj incydenty krytyczne, ryzyko, aktywa, role, logowanie i kopie |
| Detection & Analysis | Identification | monitoring, odchylenia, decyzja event → incident |
| Containment, Eradication & Recovery | Containment | izoluj hosty i segmenty, ogranicz szkody |
| jw. | Eradication | usuń malware, napraw root cause |
| jw. | Recovery | odtwórz usługi, obserwuj działanie |
| Post-Incident Activity | Lessons Learned | raport, timeline, przegląd i poprawki |

Przykład zero-day: plan powstaje wcześniej; przygotuj kopie, listy IOC, system zapisujący czynności zespołu. Po identyfikacji uruchom właściwy plan; izoluj i ogranicz ruch zainfekowanych stacji; usuń przyczynę i odtwórz; przeprowadź analizę po zdarzeniu. Polityka IR ustala standardy, baseline i procedury. Ćwiczenia purple team oraz pentesty pozwalają odkryć słabości procesu.

**Jump kit**: laptop do uruchamiania VM i snapshotów, packet sniffer, śrubokręty/pęseta/latarka, USB z write blockerem lub RO, puste nośniki, kable, hub i TAP. Przygotuj narzędzia do odczytu bloków, VM analityczną, miejsce na dowody.

## Business continuity

- MEF — Mission Essential Functions: funkcje do odtworzenia w lokalizacji zastępczej.
- DRP — Disaster Recovery Plan: odtworzenie głównej lokalizacji.
- ISCP — Information System Contingency Plan: odtworzenie systemów w dowolnej lokalizacji.
- Hot site — działa stale, gotowa do szybkiego przejęcia; warm site — częściowo przygotowana; cold site — najtańsza, bez pełnego wyposażenia.

## Governance, Risk & Compliance

GRC zapewnia świadomość ryzyka i zgodność. Policy: obowiązkowa dyrektywa kierownictwa; standard: konkretne wymagania; procedure: obowiązkowe kroki; guideline: zalecenia. IR dostarcza informacji do governance. GDPR (UE 2016/679) — ochrona danych osobowych; SOX — ochrona inwestorów przed oszustwem finansowym; HIPAA/HITECH — dane medyczne w USA; PCI DSS — standard branży płatności kartowych. Zakres stosowania zależy od organizacji i jurysdykcji.


## Nawigacja

- [Spis wiedzy](../index.md)
- [Laboratoria](../labs/index.md)
- [Polecenia](../reference/commands.md)
