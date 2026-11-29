# DFIR-01-L1 — Detecting Startup Programs

## Cel ćwiczenia

Pozyskać dowody dotyczące programów uruchamianych przy starcie komputera.

## Środowisko i przygotowanie

Pracuj na własnym środowisku laboratoryjnym lub autoryzowanej kopii dowodu. Zachowaj oryginał, odnotuj wersje narzędzi i czas, a wyniki zapisz w katalogu sprawy.

## Procedura praktyczna

> Opracowanie procedury na podstawie dostępnej teorii i przykładów; pełna oryginalna karta zadania i odpowiedzi nie jest dostępna.

1. Uruchom Autoruns na maszynie testowej i zapisz stan wszystkich wpisów.
2. Sprawdź zakładki Logon, Services, Scheduled Tasks i Drivers; odnotuj ścieżki, publisher, podpis oraz status.
3. Porównaj z katalogami Startup i kluczami Run/RunOnce; sprawdź różnice i brakujące pliki.
4. Wyeksportuj listę i odnotuj, które wpisy wymagają weryfikacji.

## Polecenia

```powershell
Get-CimInstance Win32_StartupCommand | Select-Object Name,Command,Location,User
```

## Wynik i weryfikacja

Lista auto-startów z lokalizacją, hashem i uzasadnieniem; konkretne wpisy zależą od hosta.

## Powiązana wiedza

- [Teoria i polecenia](../13-dynamic-malware/monitoring.md)
- [Wszystkie laboratoria](index.md)
