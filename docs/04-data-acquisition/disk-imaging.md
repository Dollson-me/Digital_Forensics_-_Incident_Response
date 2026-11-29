# Pozyskiwanie dysków, formaty i integralność

**Data acquisition** — zabezpieczanie stanu systemu w formie pozwalającej powtarzać badanie. Dowód powinien być istotny, zrozumiały i wiarygodny. OOV (Order of Volatility) określa kolejność: najpierw najbardziej ulotne rejestry/cache CPU, RAM, routing i stan procesów/połączeń, następnie dyski i archiwa. Kolejność zależy od sytuacji; izolacja i bezpieczeństwo mogą wymagać szybszego działania. Obraz stanu nie pokazuje wszystkich zmian między momentami pozyskania; zaszyfrowany obraz bez klucza bywa niedostępny.

## Urządzenia blokowe i klonowanie

Sektor to jednostka adresowania blokowego; partycja to wydzielony zakres dysku. Pełny klon bitowy obejmuje także nieprzydzielone obszary, slack i metadane. Klon częściowy ogranicza zakres i czas, ale może pominąć ślady. Narzędzia: dd, Clonezilla, FTK Imager, Acronis (backup/restore). Live media startuje z zewnętrznego nośnika; hardware write blocker uniemożliwia zapisy na dowodzie, a montowanie RO ogranicza ryzyko zapisu programowego.

| Format | Charakterystyka |
|---|---|
| RAW (.dd/.001) | kopia bajtowa bez rozbudowanych metadanych |
| ISO | obraz nośnika optycznego |
| EWF/E01 | segmenty, metadane, indeksowanie, kompresja |
| AFF | rozszerzalny format z metadanymi |

## dd — ćwiczenie akwizycji

Polecenia zajęciowe (urządzenia przykładowe; sprawdź je przed wykonaniem). `if` to wejście, `of` wyjście, `bs=4096` ustala blok 4096 bajtów, `conv=noerror,sync` kontynuuje po błędzie odczytu i dopełnia blok. W notatkach zapisano `cpnv` — literówka. Zamiana `if` i `of` może zniszczyć dowód.

```bash
lsblk
mkdir -p /mnt/F
sudo mount /dev/sdc1 /mnt/F
sudo dd if=/dev/sdb of=/mnt/F/capture.dd bs=4096 conv=sync,noerror
sha256sum /mnt/F/capture.dd
```

Dysk `/dev/sdb` ma być wyłącznie źródłem; `/dev/sdc1` to osobny nośnik docelowy. Zapisz błędy odczytu, rozmiar i skrót. Przykład `dd if=system.img of=/dev/sdc bs=4096 conv=noerror` to odwrotny kierunek — **odtwarzanie obrazu na urządzenie**, nie akwizycja; nie wykonuj na dowodzie.

Clonezilla: device-image (do pliku lokalnego), device-device (na inny dysk/partycję), remote-source (zdalne klonowanie). FTK Imager: File → Create Disk Image → Physical Drive lub Logical Drive → wybierz źródło → Add → typ obrazu → informacje o sprawie → katalog i nazwa → fragmentacja/kompresja → verify images after creation → Start. Weryfikacja MD5/SHA1 w starszym GUI; dodatkowo SHA-256. Fragmentacja pozwala dzielić duży obraz na mniejsze pliki.

## Badanie obrazu

OSFMount: dodaj obraz, wybierz partycję, zaznacz read-only i zamontuj. Windows Mount-DiskImage obsługuje VHD/ISO. Linux loop devices umożliwiają szybki dostęp RO. Autopsy: New Case → Add Data Source → Disk Image or VM File → wybór obrazu → moduły ingest → analizuj system plików, deleted files, timeline i carving. Wirtualizacja kopii obrazu pozwala badać działanie, ale zmienia stan kopii.

## Dyski wirtualne

Hypervisor typu 1 działa bezpośrednio na sprzęcie, typu 2 na OS hosta. Dysk wirtualny składa się z danych i metadanych, może mieć dynamiczny rozmiar lub kilka segmentów. VHD/VHDX — Microsoft Virtual PC/Hyper-V, VMDK — VMware, VDI — VirtualBox. QEMU-img wspiera konwersję. Pracuj na pełnej kopii wraz z zależnymi snapshotami.

```bash
qemu-img info evidence.vmdk
qemu-img convert -f vmdk -O raw evidence.vmdk evidence.dd
```


## Nawigacja

- [Spis wiedzy](../index.md)
- [Laboratoria](../labs/index.md)
- [Polecenia](../reference/commands.md)

## Oryginalny zapis poleceń z zajęć

Poniższy zapis zachowuje również historyczną składnię i literówki. Nie jest skryptem do wykonania w całości. Zobacz [pełny rejestr oraz oddzielne uwagi techniczne](../reference/original-commands.md).

### Akwizycja dysku

```text
lsblk
mkdir /mnt/F
sudo su
mount /dev/sdc1 /mnt/F
dd if=/dev/sdb of=/mnt/F/capture.dd bs=4096 cpnv=sync,noerror
```
