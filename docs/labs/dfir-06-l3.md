# DFIR-06-L3 — Image Carving

## Cel ćwiczenia

Poznać carving i wykrywanie plików ukrytych wewnątrz innych.

## Środowisko i przygotowanie

Pracuj na własnym środowisku laboratoryjnym lub autoryzowanej kopii dowodu. Zachowaj oryginał, odnotuj wersje narzędzi i czas, a wyniki zapisz w katalogu sprawy.

## Procedura praktyczna

> Opracowanie procedury na podstawie dostępnej teorii i przykładów; pełna oryginalna karta zadania i odpowiedzi nie jest dostępna.

1. Zabezpiecz obraz i hash.
2. Sprawdź typ, header/footer i offsety w HxD/xxd.
3. Uruchom Binwalk i PhotoRec na kopii.
4. Zweryfikuj odzyskane pliki, hash i metadane, bez wykonywania.

## Polecenia

```bash
file image.bin
xxd -l 128 image.bin
binwalk image.bin
photorec image.bin
```

## Wynik i weryfikacja

Lista sygnatur i odzyskanych artefaktów; brak konkretnej próbki.

## Powiązana wiedza

- [Teoria i polecenia](../06-windows-dead/ads-carving.md)
- [Wszystkie laboratoria](index.md)
