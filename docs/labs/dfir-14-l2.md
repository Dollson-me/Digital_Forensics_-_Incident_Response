# DFIR-14-L2 — DNS Tunnel Investigation

## Cel ćwiczenia

Zainstalować i skonfigurować Zeek do wykrycia i badania DNS tunnel.

## Środowisko i przygotowanie

Pracuj na własnym środowisku laboratoryjnym lub autoryzowanej kopii dowodu. Zachowaj oryginał, odnotuj wersje narzędzi i czas, a wyniki zapisz w katalogu sprawy.

## Procedura praktyczna

> Opracowanie procedury na podstawie dostępnej teorii i przykładów; pełna oryginalna karta zadania i odpowiedzi nie jest dostępna.

1. Zainstaluj Zeek (polecenia w teorii), sprawdź wersję.
2. W osobnym katalogu odczytaj dostarczony PCAP.
3. Wyodrębnij ts, responder i query z dns.log; szukaj długich/losowych etykiet i częstości.
4. Skoreluj z conn.log, files.log, tunnel.log; sprawdź host i protokół.
5. Zapisz IOC, wniosek i ograniczenia.

## Polecenia

```bash
zeek -r capture.pcap
cat dns.log | zeek-cut ts id.resp_h query | sort -k2,2
zeek-cut id.orig_h query < dns.log | sort | uniq -c | sort -nr
```

## Wynik i weryfikacja

Wyniki zależą od PCAP; odrębny Final Project potwierdza Teredo i DNSCat2.

## Powiązana wiedza

- [Teoria i polecenia](../14-network-forensics/zeek.md)
- [Wszystkie laboratoria](index.md)
