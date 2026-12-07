# Zenit-Kernel

Skrypty w **Z#** (uruchamiane przez `zsi`), które budują jądro Linuksa **z źródeł openSUSE** (`openSUSE/kernel-source`)
z **własnymi patchami** i **fragmentami configu** pod codzienną wydajność, a jednocześnie tak, żeby jądro startowało
na jak najszerszej gamie sprzętu — od starych komputerów po nowe.

## Założenia

| Cel | Jak jest zrealizowany |
|---|---|
| Baza = openSUSE | `scripts/sequence-patch` z `openSUSE/kernel-source` nakłada wszystkie łatki SUSE na kernel.org; start z `config/x86_64/default` (praktycznie wszystkie sterowniki jako moduły) |
| „Klasyczne” jądro v1, działa wszędzie | kompilacja dla bazowego x86-64 (**x86-64-v1**, bez `-march=native`); `[verify] forbidden = ["X86_NATIVE_CPU"]` zatrzymuje budowę, gdyby ktoś to włączył; lista `[verify] required` pilnuje sterowników dysków, USB, systemów plików, sieci i dźwięku; initrd **generic** (`dracut --no-hostonly`) |
| Optymalizacje na co dzień | `config/zenit.fragment`: MGLRU włączone, zswap + zstd, THP tylko `madvise`, autogroup, obraz jądra kompresowany zstd; opcjonalne `tuning/` (sysctl, harmonogram I/O wg typu nośnika) |
| Własne patche | `patches/series` + `scripts/patch.zsharp` (tworzenie patchy z edycji drzewa); każdy patch jest sprawdzany `--dry-run`, może być opcjonalny (`?`) |
| Bezpieczna instalacja | jądro obok istniejących, migawka snapper, odmowa nadpisania działającego jądra, test Secure Boot, usuwanie wg listy plików |

## Szybki start

```sh
# 0. zsi: curl -fsSL https://raw.githubusercontent.com/Zenit-Linux/Z-Sharp/main/scripts/Linux-Distributions/install.sh | sh -s -- --immutable zsi
git clone https://github.com/Zenit-Linux/Zenit-Kernel && cd Zenit-Kernel

zsi scripts/build.zsharp --install-deps --rpm   # zależności (zypper) + budowa => out/zenit-kernel-<wersja>.tar.zst i out/kernel-zenit-*.rpm
zsi scripts/install.zsharp                  # instalacja najnowszego archiwum (sudo, obok starych jąder)
# albo pakiet RPM:  sudo zypper install --allow-unsigned-rpm out/kernel-zenit-*.rpm
sudo reboot                                 # wybierz jądro „-zenit” w menu rozruchu

zsi scripts/update.zsharp --check           # czy openSUSE wydało nowe jądro? (kod 10 = tak)
zsi scripts/update.zsharp --install --prune # zbuduj, zainstaluj, zostaw 3 najnowsze
```

Budowanie robisz jako zwykły użytkownik. Potrzeba **~25 GiB** miejsca (z `config/nodebug.fragment` ok. 10 GiB) i kilku godzin
na słabszym sprzęcie; liczba zadań `make` jest automatycznie ograniczana do wolnego RAM-u (1,5 GiB na zadanie), żeby stary
komputer nie zabił kompilacji przez OOM.

## Skrypty

| Skrypt | Do czego |
|---|---|
| `scripts/build.zsharp` | potok: `deps → fetch → tree → config → compile → package → rpm` (`--rpm` dodaje etap rpm); `--from/--until/--only`, `--menuconfig`, `--dry-run` |
| `scripts/install.zsharp` | instalacja archiwum; podpolecenia `list`, `remove KREL`, `prune` |
| `scripts/update.zsharp` | wykrywa nowy commit w `kernel-source` albo zmianę patchy/configu, buduje i opcjonalnie instaluje |
| `scripts/patch.zsharp` | `new` / `save NAZWA -m "opis"` / `list` — własne patche |
| `scripts/zk/*.zsharp` | biblioteki (config, źródła, kconfig, serie patchy, kompilacja, pakowanie, instalator) |
| `tests/run.zsharp` | testy: jednostkowe + cały potok na atrapie kernel-source |

Każdy skrypt ma `--help`. Każdą opcję z `config.toml` można nadpisać: `-s source.branch=slowroll -s build.jobs=4`.

## Pakiet RPM (openSUSE)

`--rpm` (albo `--only rpm` po zwykłej budowie) składa z gotowego jądra pakiet **`kernel-zenit`** (`scripts/zk/Rpm.zsharp`, `rpmbuild` —
pakiet `rpm-build`). Pakiet nic nie kompiluje, tylko pakuje pliki z `work/stage`:

* `Provides: multiversion(kernel)` — na openSUSE kolejne wersje instalują się **obok siebie**, działające jądro nie jest kasowane,
* `%post`: `depmod`, initrd (`dracut`, domyślnie generyczny), odświeżenie menu rozruchu — zgodnie z `[install]` w `config.toml`,
* `%postun` (przy usunięciu): odświeżenie menu; initrd jest `%ghost`, znika z pakietem,
* Version = wersja jądra (`7.3.7`), Release = znacznik czasu budowy, więc kolejne budowy tego samego jądra są osobnymi wydaniami.

Pakiet jest **niepodpisany** (`--allow-unsigned-rpm` albo podpisz własnym kluczem GPG). Usuwanie: `sudo zypper rm kernel-zenit-<wersja>`
(przy multiversion: `zypper se -s kernel-zenit`, potem `zypper rm kernel-zenit=<wersja>-<release>`). Secure Boot i DKMS: te same
ograniczenia co w archiwum (patrz niżej).

## Workflow GitHub Actions (`.github/workflows/build.yml`)

* **test** — przy każdym pushu i PR: `zsi --check`, testy jednostkowe i potoku, w tym prawdziwy `rpmbuild` na atrapie jądra.
* **kernel** — ręcznie (*Actions → build → Run workflow*: gałąź `kernel-source`, `nodebug`, `localversion`) albo po tagu `v*`.
  W kontenerze `opensuse/tumbleweed` uruchamia `zsi scripts/build.zsharp --install-deps --rpm`, wysyła artefakty
  (`kernel-zenit-*.rpm`, `zenit-kernel-*.tar.*`, sumy SHA-256, config) i na tagach tworzy GitHub Release. Pełna budowa na darmowym
  runnerze trwa kilka godzin (limit zadania 6 h), więc domyślnie włączone jest `config/nodebug.fragment`; dla szybszych budowań
  użyj własnego runnera.

## Konfiguracja (`config.toml`)

* `[source] branch`: `stable` (jądro Tumbleweed, zalecane), `slowroll`, `SLE15-SP7` (konserwatywne). Gałąź `master` śledzi rc
  i nie ma tarballa na kernel.org — wymagałaby ręcznie dostarczonego `linux-X.Y-rcN.tar.xz` z podpisem.
* `[kernel] fragments`: kolejność = priorytet. Domyślnie `zenit` + `norust`. Dodaj `config/nodebug.fragment`, żeby skrócić
  budowę o połowę (kosztem BTF/eBPF CO-RE i sched_ext).
* `[install] bootloader`: `grub2-mkconfig` (domyślnie), `update-bootloader`, `kernel-install` (systemd-boot/BLS), `none`.
* `[sign]`: klucz i certyfikat Secure Boot (patrz niżej).

## Własne patche

```sh
zsi scripts/build.zsharp --until tree           # drzewo z łatkami SUSE
zsi scripts/patch.zsharp new
$EDITOR ~/.cache/zenit-kernel/tree/kernel/sched/fair.c
zsi scripts/patch.zsharp save "nazwa" -m "Co i dlaczego"      # => patches/0001-nazwa.patch + wpis w series
zsi scripts/build.zsharp --from tree            # przebuduj z patchem
```

Szczegóły i zasady (GPL-2.0, patche opcjonalne `?`): `patches/README.md`. **Seria jest na razie pusta** — repozytorium nie
zawiera gotowych patchy do kodu jądra, bo nie da się ich rzetelnie przygotować bez konkretnej wersji drzewa; wszystkie
optymalizacje są dziś w configu i w `tuning/`.

## Czego ten projekt NIE robi (uczciwie)

* **Secure Boot**: jądro jest domyślnie niepodpisane i nie wystartuje przy włączonym Secure Boot. Ustaw `[sign] key/cert`
  (wymaga `sbsigntools` i klucza zarejestrowanego w MOK) albo wyłącz Secure Boot. Instalator odmawia instalacji niepodpisanego
  jądra, gdy `mokutil` zgłasza Secure Boot.
* **Nagłówki/DKMS**: archiwum nie zawiera `/lib/modules/KREL/build`, więc sterowniki budowane zewnętrznie (np. NVIDIA przez DKMS)
  nie zbudują się dla tego jądra. Użyj sterowników nouveau/mesa albo dodaj pakiet nagłówków we własnym zakresie.
* **Moduły „unsupported” SUSE** i integracja z `kernel-default` (RPM): to jądro instaluje się z archiwum, nie jako pakiet RPM —
  pakiety zależne od `kernel-default` nie zobaczą go. Usuwanie robi `install.zsharp remove`.
* **Testowanie na prawdziwym sprzęcie**: logika (merge configu, patche, potok, pakowanie) jest przetestowana na atrapach i na
  prawdziwym `config/x86_64/default` z openSUSE 7.3.7; sama kompilacja jądra, `dracut` i rozruch zależą od Twojego komputera.
  Przy pierwszym użyciu zrób kopię zapasową i zostaw działające jądro w menu.
* **Znane ograniczenie zsi 0.3**: ten sam moduł importowany tą samą ścieżką przez moduł i jego zależność jest ładowany dwa
  razy. Stąd różne zapisy importu `Common` w `scripts/`, `scripts/zk/Pipeline.zsharp` i modułach-liściach (komentarz w Pipeline).

## Licencja

Skrypty: Apache-2.0 (plik `LICENSE`). Patche do jądra: GPL-2.0-only (jak kod jądra).
