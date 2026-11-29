# DFIR-01-L2 — Data Leak Investigation

## Cel ćwiczenia

Odzyskać pliki z podejrzanego obrazu USB i ustalić dowody użycia do kradzieży wrażliwych danych.

## Środowisko i przygotowanie

Pracuj na własnym środowisku laboratoryjnym lub autoryzowanej kopii dowodu. Zachowaj oryginał, odnotuj wersje narzędzi i czas, a wyniki zapisz w katalogu sprawy.

## Procedura praktyczna

> Opracowanie procedury na podstawie dostępnej teorii i przykładów; pełna oryginalna karta zadania i odpowiedzi nie jest dostępna.

1. Zabezpiecz obraz USB i hash.
2. W PhotoRec wybierz obraz i obszar wolny lub cały; ustaw folder odzysku na innym dysku.
3. Oceń odzyskane pliki, magic numbers i metadane ExifTool.
4. Porównaj skróty z autoryzowaną listą plików źródłowych; skoreluj czasy i historię USB.
5. Zbuduj raport z rozróżnieniem potwierdzonych faktów i hipotez.

## Polecenia

```bash
sha256sum usb.dd
photorec usb.dd
exiftool recovered.jpg
sha256sum recovered.jpg
```

## Wynik i weryfikacja

Bez obrazu USB nie można ustalić nazw plików ani potwierdzić wycieku.

## Powiązana wiedza

- [Teoria i polecenia](../01-introduction/toolsets-environments.md)
- [Wszystkie laboratoria](index.md)
