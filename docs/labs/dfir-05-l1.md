# DFIR-05-L1 — DNS Cache and USB History

## Cel ćwiczenia

Zasymulować aktywność przeglądarki i USB i zbadać ślady.

## Środowisko i przygotowanie

Pracuj na własnym środowisku laboratoryjnym lub autoryzowanej kopii dowodu. Zachowaj oryginał, odnotuj wersje narzędzi i czas, a wyniki zapisz w katalogu sprawy.

## Procedura praktyczna

> Opracowanie procedury na podstawie dostępnej teorii i przykładów; pełna oryginalna karta zadania i odpowiedzi nie jest dostępna.

1. Otwórz znaną domenę w testowej przeglądarce i zapisz czas.
2. Wyświetl ipconfig /displaydns; sprawdź nazwę, TTL i rekord.
3. Podłącz własny testowy USB, zapisz serial i czas.
4. Sprawdź USBDeview oraz DriverFrameworks-UserMode/Operational.
5. Skoreluj czas i wykaż ograniczenia interpretacji.

## Polecenia

```cmd
ipconfig /displaydns
```

## Wynik i weryfikacja

Rekord DNS i historia USB zależne od konfiguracji.

## Powiązana wiedza

- [Teoria i polecenia](../05-windows-live/usb-browser-dns.md)
- [Wszystkie laboratoria](index.md)
