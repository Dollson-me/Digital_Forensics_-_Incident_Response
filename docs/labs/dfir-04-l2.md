# DFIR-04-L2 — Advanced Drive Capture

## Cel ćwiczenia

Przechwycić dysk FTK Imager i przeanalizować obraz w OSFMount.

## Środowisko i przygotowanie

Pracuj na własnym środowisku laboratoryjnym lub autoryzowanej kopii dowodu. Zachowaj oryginał, odnotuj wersje narzędzi i czas, a wyniki zapisz w katalogu sprawy.

## Procedura praktyczna

> Opracowanie procedury na podstawie dostępnej teorii i przykładów; pełna oryginalna karta zadania i odpowiedzi nie jest dostępna.

1. FTK Imager → File → Create Disk Image.
2. Wybierz Physical Drive/Logical Drive oraz właściwe źródło.
3. Dodaj cel E01 lub RAW, dane sprawy, kompresję/fragmentację i weryfikację.
4. Start, zapisz raport i hash.
5. W OSFMount zamontuj kopię obrazu read-only; sprawdź partycję i pliki.

## Wynik i weryfikacja

Obraz i raport weryfikacji, zamontowana kopia tylko do odczytu.

## Powiązana wiedza

- [Teoria i polecenia](../04-data-acquisition/disk-imaging.md)
- [Wszystkie laboratoria](index.md)
