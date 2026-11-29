# Wygląd „Ciemna zorza” — plan wykonania

**Cel:** nowy wygląd z płynącym tłem i spokojny ekran zwycięzcy zamiast ceremonii.
**Spec:** `docs/superpowers/specs/2026-11-29-wyglad-zorza-design.md`
**Wykonanie:** w tej sesji (jeden plik `index.html` + drobne pliki PWA); bez testów automatycznych w projekcie — weryfikacja w podglądzie.

## Zadania
1. **Usunięcie ceremonii** (`index.html`): sekcje JS „świętowanie zwycięzcy”, „ceremonia zwycięstwa”, „piosenka zwycięzcy”;
   HTML `#confetti`, `#curtain`, `#flash`, `#winMusicBtn`; wywołania w `startBtn`/`againBtn`/`endGame`.
   `endGame` gra `sfx.win()`. Usunięcie `dzwieki/fanfara.mp3` i wpisu w README.
   Sprawdzenie: `grep -E "winCeremony|confetti\(|WIN_SONG|fanfar" index.html` nic nie zwraca; brak błędów w konsoli po końcu gry.
2. **Ekran zwycięzcy**: karta z koroną (SVG), etykieta „Wygrywa / Wygrywa drużyna / Remis”, imię, ranking `#ranking`
   (miejsce, nazwa, karty, żetony, trafienia, seria) wchodzący po kolei; animacje wyłączone przy „ogranicz ruch”.
3. **Nowy CSS**: tokeny kolorów zorzy, Inter + Space Grotesk, warstwa `.aurora` (gradienty radialne + `transform`,
   bez `filter`), panele-szkło z zapasem bez `backdrop-filter`, biały przycisk główny, turkusowe wybrane miejsce.
   Zachowane wszystkie klasy, układ telefonu (≤640 px) i TV (zoom).
4. **PWA**: `theme-color`/`manifest` na `#07080f`, `sw.js` cache `pmm-v2`, bez `tlo.jpg`/`zwyciezca.jpg` w SHELL.
5. **Weryfikacja** w podglądzie: ekran startu, tura, odsłonięcie, koniec gry — komputer i 375 px.

## Na co uważać
- Remis i koniec gry przyciskiem „Zakończ grę” (z powodem) — ranking i etykieta poprawne.
- Drużyny: nazwa drużyny w rankingu.
- Długie imię zwycięzcy nie rozpycha karty na telefonie.
- Włączone „ogranicz ruch”: tło stoi, karta pojawia się bez animacji.
- Ponowna gra: ekran zwycięzcy animuje się znowu.
