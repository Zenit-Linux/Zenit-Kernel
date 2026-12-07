# Własne patche Zenit

Tu trafiają patche nakładane na jądro **po** łatkach openSUSE. Kolejność i opcjonalność opisuje plik `series`
(format w jego nagłówku).

## Dodawanie patcha (zalecane)

```sh
zsi scripts/build.zsharp --until tree        # drzewo: łatki SUSE + dotychczasowa seria (bez kompilacji)
zsi scripts/patch.zsharp new                 # git-baseline w drzewie (work/tree)
$EDITOR ~/.cache/zenit-kernel/tree/kernel/sched/fair.c     # edytuj dowolne pliki
zsi scripts/patch.zsharp save "krotka nazwa" -m "Co i dlaczego"   # => patches/0001-krotka-nazwa.patch + wpis w series
```

`save` bierze `git diff` względem baseline, zapisuje `patches/NNNN-nazwa.patch`, dopisuje wpis do `series` i przesuwa
baseline, więc kolejne patche układają się jeden na drugim. **Rób to przed kompilacją** (artefakty budowy zaśmiecają `git status`).

## Zasady

* Format: zwykły unified diff, poziom `-p1` (`a/…`, `b/…`). Bez plików binarnych.
* Patche do jądra są pracami pochodnymi GPL-2.0 — zachowaj nagłówki licencyjne plików i dodawaj `Signed-off-by`.
* Każdy patch jest sprawdzany `patch --dry-run` przed nałożeniem; błąd zatrzymuje budowę z fragmentem raportu.
  Patch zależny od wersji jądra oznacz `?` w `series` — przy nowym wydaniu, na które się nie nakłada, zostanie pominięty
  z ostrzeżeniem zamiast blokować aktualizację.
* Po zmianie jądra bazowego (nowy `SRCVERSION`) przejrzyj patche: konteksty diffów się przesuwają.
