# Trening Push/Pull: instalacja i aktualizacje

Aplikacja działa w całości w telefonie Łukasza. Wyniki są zapisane tylko tam, bez konta i bez internetu.

## 1. Pierwsza instalacja (jeden raz)

iPhone instaluje aplikacje webowe tylko z adresu `https://`, więc te pliki trzeba raz wrzucić na darmowy hosting:
`index.html`, `sw.js`, `manifest.webmanifest`, `icon-180.png`, `icon-512.png`.

Najprościej przez **GitHub Pages**:
1. Na github.com załóż nowe repozytorium (np. `trening`) i wgraj do niego te 5 plików („Add file → Upload files”).
2. Settings → Pages → Source: „Deploy from a branch”, branch `main`, folder `/ (root)` → Save.
3. Po minucie strona będzie pod adresem `https://TWOJ-LOGIN.github.io/trening/`.

Działa też Netlify (app.netlify.com → „Deploy manually” → przeciągnij folder).

**Na iPhonie Łukasza:**
1. Otwórz ten adres w **Safari** (nie w Chrome ani Messengerze).
2. Przycisk Udostępnij (kwadrat ze strzałką) → **Do ekranu początkowego** → Dodaj.
3. Od teraz uruchamia „Trening” z ikony. Działa też bez zasięgu na siłowni.

## 2. Aktualizacja plikiem

1. W pliku `index.html` zwiększ numer w linii `const APP_VERSION = 1;` (np. na `2`). **Bez tego aplikacja odrzuci plik.**
2. Wyślij Łukaszowi plik `index.html` (Messenger, WhatsApp, mail, AirDrop).
3. Łukasz: zapisuje plik w aplikacji **Pliki** (przytrzymaj plik → Zapisz w Plikach).
4. W aplikacji: **Ustawienia → Wgraj aktualizację z pliku** → wybiera plik → Zainstaluj.

Wyniki, waga, zamienione ćwiczenia i rozpoczęty trening zostają. Jeśli nowa wersja 3 razy z rzędu się nie uruchomi, aplikacja sama wraca do poprzedniej.

Możesz też po prostu podmienić `index.html` na hostingu (też z wyższym `APP_VERSION`). Telefon pobierze nową wersję przy następnym uruchomieniu z internetem.

## 3. Kopia zapasowa

Ustawienia → **Zapisz kopię wyników** tworzy plik `trening-kopia-DATA.json` (do Plików albo wysłania sobie).
**Wczytaj kopię wyników** przywraca go, np. na nowym telefonie.
Usunięcie ikony z ekranu kasuje dane, więc warto raz w miesiącu zrobić kopię.

## Co jest w środku (z „Programu Genetycy”)

- **Plan nr 4**, 4× w tygodniu: Push A · Pull A · Push B · Pull B (np. pon, wt, czw, pt).
- **Cel na dziś** przy każdym ćwiczeniu, wyliczany z zasady „stały ciężar + 1 powtórzenie”. Po górze zakresu we wszystkich seriach: +2,5–5 kg.
- **Serie wstępne** wyliczone z ciężaru (50/70/90% przy pierwszym ćwiczeniu wielostawowym, 70/90% przy kolejnych).
- **Minutnik przerwy** startuje po odhaczeniu serii (2–3 min / 2 min / 1–1,5 min).
- **Zamienniki ⇄** tylko z tej samej grupy konfiguratora, z dozwolonymi zakresami powtórzeń i liczbą serii.
- **Zastój** jest wykrywany po 2+ tygodniach bez progresu, razem z kolejnością kroków.
- **Deload**: przypomnienie co 8–12 tyg. (masa) lub 6–8 tyg. (redukcja), 7 dni na 50% ciężaru.
- **Postęp**: wykres ciężaru dla każdego ćwiczenia, historia treningów, średnia tygodniowa wagi.
- **Zasady**: cała ściągawka treningowa z e-booka.
