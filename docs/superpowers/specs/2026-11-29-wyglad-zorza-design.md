# Nowy wygląd „Ciemna zorza” i spokojny ekran zwycięzcy

## Po co
Koniec gry (kurtyna, trąbka, „We Are the Champions”, fajerwerki, konfetti) wypada przesadnie, „cringe”.
Cała aplikacja ma wyglądać nowocześnie i schludnie, z klimatycznym tłem i porządnym układem.

## Cele
- Wygląd jak wariant A z makiety: prawie czarne granatowe tło z 2–3 rozmytymi, wolno płynącymi plamami koloru
  (fiolet, turkus, odrobina różu), panele jak matowe szkło, biały główny przycisk, akcent fiolet→turkus.
- Czcionki: Inter (tekst) i Space Grotesk (lata, nagłówki, imię zwycięzcy) zamiast Fraunces.
- Ekran zwycięzcy: karta z koroną, imieniem i krótkimi statystykami płynnie się wysuwa i powiększa, z lekką poświatą;
  pod nią po kolei wchodzi ranking; jeden krótki akord (istniejący syntezator `sfx.win`).
- Porządek: równe odstępy, jedna skala zaokrągleń i rozmiarów tekstu, mniej obramowań.

## Poza zakresem
- Logika gry, talie, tryby, statystyki, skróty klawiszowe zostają bez zmian.
- Grafiki talii zostają (pasują do ciemnego tła).

## Czego unikać
- Żadnych efektów „na pokaz”: brak konfetti, fajerwerków, wstrząsów, błysków, piosenki.
- Tło nie może przeszkadzać w czytaniu; na słabych telefonach i przy „ogranicz ruch” tło stoi w miejscu.

## Rozważone podejścia
- A. Ciemna zorza — wybrane przez użytkownika.
- B. Jasny minimalizm — schludny, ale mało klimatu i razi na TV w ciemnym pokoju.
- C. Ciemny motyw muzyczny (winyl, fala) — łatwiej przesadzić.

## Jak (moje decyzje)
- Przepisuję blok `<style>` w `index.html` na nowe tokeny kolorów; HTML zmieniam tylko tam, gdzie wymaga tego układ
  (warstwa tła z plamami, nowy ekran zwycięzcy z rankingiem).
- Usuwam: `#curtain`, `#flash`, płótno konfetti, `confetti()`, `trumpets()`, `synthTrumpets()`, `boom()`,
  `winCeremony()`/`endCeremony()`, cały kod piosenki zwycięzcy (`WIN_SONG`, `winAudio`, `prepareWinSong`,
  `unlockWinAudio`, `playWinSong`, `stopWinSong`, przycisk `winMusicBtn`) oraz plik `dzwieki/fanfara.mp3`
  (i wpis o nim w README).
- Plamy tła: elementy z `filter: blur` i animacją `transform` (tani rendering); przy `prefers-reduced-motion` bez ruchu.
  `backdrop-filter` na panelach z bezpiecznym zapasem (półprzezroczyste tło bez rozmycia, gdy brak wsparcia).
- Ikona i kolor motywu PWA (`theme_color`) dopasowane do nowego tła; wersja cache w `sw.js` podbita.

## Dla wykonawcy
Dokładne odcienie, odstępy i czasy animacji — dobrać tak, by wyglądało jak makieta; sprawdzić na szerokości telefonu
(≤640 px) i na komputerze.
