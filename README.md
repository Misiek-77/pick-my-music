<p align="center">
  <img src="grafiki/udostepnij.jpg" alt="Pick My Music" width="720">
</p>

# Pick My Music

Imprezowa gra muzyczna w przeglądarce: **posłuchaj fragmentu utworu, zgadnij, kiedy wyszedł, i ułóż swoją oś czasu.**

## Jak grać

1. Wybierz tryb gry, wpisz graczy (jeden na linię) albo drużyny i zaznacz jedną lub kilka talii.
2. W swojej turze kliknij płytę — usłyszysz 30-sekundowy fragment (tytuł jest ukryty).
3. Wybierz miejsce na swojej osi czasu: przed, po albo między kartami, które już masz.
4. Trafisz — karta zostaje u ciebie. Pomylisz się — przepada.
5. Wygrywa ten, kto pierwszy zbierze ustaloną liczbę kart (5, 7 albo 10).

### Tryb z żetonami

Każdy zaczyna z 2 żetonami (najwyżej 5). Podasz na głos tytuł i wykonawcę przed odsłonięciem — dostajesz żeton. Żetony wydajesz na:

- **pominięcie** utworu (1 żeton),
- **przejęcie** — wskazujesz inne miejsce na osi rywala; jeśli on się myli, a ty masz rację, karta jest twoja (1 żeton),
- **kupno karty** — obecny utwór od razu ląduje na twojej osi (3 żetony).

### Solo: seria

Grasz sam. Układasz kolejne karty na swojej osi, aż się pomylisz — wynik to liczba trafionych kart z rzędu. Gra zapamiętuje rekord (osobno dla trybu łatwego). Działa też z limitem czasu na turę.

### Wyzwanie dnia

Codziennie 10 utworów z Mixu, takich samych dla wszystkich. Pudło nie kończy gry, liczy się wynik na 10. Na koniec wynik w kwadracikach (🟩🟥…) do wysłania znajomym. Raz dziennie, z licznikiem dni z rzędu.

### Drużyny

Zaznacz „Gramy w drużynach” i wpisz np. `Czerwoni: Ania, Bartek`. W każdej turze drużyny odpowiada kolejna osoba ze składu.

## Talie

| Talia | Utworów |
|---|---|
| Mix: wszystkie talie razem | 2438 |
| Polskie hity | 218 |
| Lata 60. | 72 |
| Lata 70. | 129 |
| Lata 80. | 184 |
| Lata 90. | 193 |
| Lata 2000. | 199 |
| Lata 2010. | 197 |
| Lata 2020. | 362 |
| Rock | 251 |
| Polski rock | 107 |
| Rap i trap USA | 172 |
| Rap i trap PL | 208 |
| Disco polo | 92 |
| Eurowizja | 46 |
| Hity wakacyjne | 54 |
| Ballady | 50 |
| Soundtracki filmowe | 50 |
| Bajki i seriale | 32 |

Lata wydania zostały sprawdzone w MusicBrainz, Deezerze i iTunes — szczegóły w [audyt-talii.md](audyt-talii.md).
Opcjonalnie można wygenerować własną talię na dowolny motyw przez Gemini (wymaga własnego klucza API, który zostaje tylko w przeglądarce).

## Funkcje

- Kilka talii naraz (np. Polskie hity + Rap PL) — bez powtórzeń utworów.
- Gra pamięta zagrane utwory i w kolejnych rozgrywkach najpierw losuje nowe.
- Przycisk „Zły rok?” przy odsłoniętym utworze — zgłoszone utwory nie wracają, a listę można skopiować i odesłać do poprawki.
- Nowoczesny ciemny wygląd z płynącym tłem; zwycięzca pojawia się na karcie, a pod nią ranking wszystkich graczy.
- Odsłonięcie: karta obraca się i pokazuje okładkę oraz rok; linki do całego utworu w Spotify i na YouTube.
- Przerwana gra (odświeżenie, zamknięta karta) czeka na ekranie startowym — „Wróć do gry”.
- Lektor: każda talia ma własnego prowadzącego (jeden głos na najwyżej dwie talie), który mówi w klimacie epoki albo gatunku — od gramofonu w latach 60. po „douze points” w Eurowizji. Mix, wyzwanie dnia i kilka talii naraz mają wspólnego lektora. Wyłącza się go w opcjach albo przyciskiem 🎙 w trakcie gry.
- Intro na start gry: okładka i nazwa talii oraz krótki dżingiel w klimacie talii (kliknięcie pomija).
- Samouczek pierwszej tury, wibracje na Androidzie, nagrane efekty dźwiękowe (z syntezą w przeglądarce jako zapasem).
- Czas na turę (30, 60 albo 90 s) i tryb łatwy: wystarczy trafić dekadę, a rozmyta okładka podpowiada.
- W trybie z żetonami dodatkowy żeton za rok co do joty.
- Klawiatura i pilot TV: Spacja odtwarza, ← → wybierają miejsce, Enter zatwierdza, M wycisza.
- Statystyki graczy w przeglądarce: rozegrane gry, wygrane, trafność, najdłuższa seria, lata co do joty, najlepsza talia i skuteczność w każdej dekadzie (wykres), a do tego podsumowanie: przejęcia, rekord solo, średnia i seria w wyzwaniu dnia.
- 18 osiągnięć do zdobycia (np. „Passa”, „Retro ucho”, „Perfekcja”, „Kolekcjoner”), z dymkiem w chwili odblokowania.
- Instalacja jak aplikacja (PWA): na telefonie „Dodaj do ekranu początkowego” daje pełny ekran i własną ikonę.
- Dźwięk z iTunes, a gdy nie odpowiada — z Deezera (tylko oryginalne nagrania, bez coverów i wersji live).
- Układ dopasowany do telefonu i telewizora (tryb TV powiększa grę na dużym ekranie, nawigacja pilotem).

## Uruchomienie

To jedna strona bez serwera i bez instalacji:

- **Online:** wrzuć cały folder (razem z `grafiki/`) na GitHub Pages lub Netlify.
- **Lokalnie:** w folderze projektu uruchom `python -m http.server 8765` i otwórz `http://localhost:8765`.
  (Samo otwarcie pliku dwuklikiem może blokować pobieranie fragmentów audio.)

## Uwagi

- Fragmenty utworów to 30-sekundowe podglądy udostępniane publicznie przez iTunes i Deezer — gra niczego nie przechowuje.
- Grafiki wygenerowano w Google Gemini.
- Efekty dźwiękowe, dżingle talii, głosy lektorów i muzykę w menu wygenerowano w ElevenLabs (Sound Effects, Text to Speech, Music).
