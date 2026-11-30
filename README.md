# Daily Day Organizer – instrukcja wdrożenia

Pliki: `index.html` (aplikacja), `manifest.webmanifest`, `sw.js` (praca offline i powiadomienia), `icon-192.png`, `icon-512.png`.
Wszystkie pliki muszą leżeć w jednym folderze (na serwerze obok siebie).

## 1. Hosting (GitHub Pages)
1. Załóż publiczne repozytorium na GitHubie (np. `daily-day-organizer`).
2. Wgraj wszystkie pliki z tego folderu (Add file → Upload files).
3. Settings → Pages → Source: „Deploy from a branch”, branch `main`, folder `/ (root)`.
4. Po minucie strona działa pod adresem `https://TWOJ-LOGIN.github.io/daily-day-organizer/`.

Alternatywa bez gita: przeciągnij cały folder na https://app.netlify.com/drop.

## 2. Przeniesienie danych ze starej wersji
1. W starej aplikacji (na claude.ai): Ustawienia → Eksportuj dane (skopiuj JSON z pola lub zapisz plik).
2. W nowej: Ustawienia → wklej JSON albo wybierz plik → Importuj.

## 3. Instalacja jako aplikacja
Chrome lub Edge: ikona instalacji w pasku adresu → Zainstaluj. Dostaniesz własne okno i skrót w Menu Start.

## 4. Autostart (Windows)
- Edge: `edge://apps` → aplikacja → „Uruchom aplikację przy logowaniu”.
- Dowolna przeglądarka: Win+R → `shell:programs` → znajdź skrót aplikacji (Chrome: folder „Chrome Apps”) → skopiuj go do folderu otwieranego przez Win+R → `shell:startup`.

## 5. Powiadomienia
W aplikacji: Przypomnienia → „Włącz powiadomienia systemowe” → Zezwól.
Działają, gdy aplikacja jest uruchomiona (może być zminimalizowana). Po zamknięciu okna nic nie przyjdzie.
Sprawdź też ustawienia powiadomień systemu (tryb „Nie przeszkadzać”).

## Ograniczenia
- Dane są zapisywane lokalnie w przeglądarce na danym urządzeniu (bez synchronizacji między laptopem i telefonem). Rób kopie przez Eksport.
- Powiadomienia przy zamkniętej aplikacji wymagałyby serwera push.
