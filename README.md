# Kultura w Toruniu — demo portalu wydarzeń kulturalnych

Demo portalu, który zbiera ofertę kulturalną Torunia z wielu źródeł w jednym miejscu.
Przygotowane przez fundację Lucid Academy.

**Wersja pokazowa:** <https://lucid-academy.github.io/kultura-torun/>
Dla urzędu i instytucji najlepiej zacząć od strony „O portalu”: <https://lucid-academy.github.io/kultura-torun/#o-projekcie>

## Co zawiera

- **Odkrywaj** — wyszukiwarka zwykłym językiem (z poprawianiem literówek), wydarzenia na dziś i na weekend, miejsca czynne dziś, podpowiedzi „Dla Ciebie”.
- **Program** — wszystkie wydarzenia z filtrami (rodzaj, wiek, cena, dzielnica, instytucja, cykl, miesiąc).
- **Mapa** — wydarzenia i stałe miejsca na mapie Torunia, trasa zaplanowanego dnia.
- **Plan dnia** — planer, który łączy wydarzenia z godziną z muzeami i miejscami czynnymi przez cały dzień, liczy czas przejścia i pozwala podmieniać punkty.
- **Droga do biletu** — przycisk przy wydarzeniu prowadzi tam, gdzie sprzedaje organizator: do zakupu konkretnego terminu, do zapisów, do strony wydarzenia albo informuje o rezerwacji telefonicznej.
- **Dla instytucji** — formularz z kontrolą duplikatów (już po wpisaniu tytułu) i kolejka weryfikacji z prawdziwymi przypadkami z zebranych danych.
- **Kultura w liczbach (panel Wydziału Kultury)** — statystyki oferty, wieczory z konkurencją o widza, kompletność programów instytucji, szkic zapowiedzi „Weekend w Toruniu”.
- **Kalendarze** — subskrybowane pliki `.ics` w katalogu `feeds/` i otwarte dane w `dane/wydarzenia.json`.

## Dane

Dane zebrano 27.11.2026 i zaktualizowano 9.12.2026 ze stron instytucji, ich systemów biletowych
i publicznych kalendarzy (m.in. Teatr im. Wilama Horzycy, CKK Jordanki, Toruńska Orkiestra Symfoniczna,
Teatr Baj Pomorski, Centrum Kultury Dwór Artusa, Toruńska Agenda Kulturalna, Książnica Kopernikańska,
ACKiS Od Nowa, CSW „Znaki Czasu” — w tym repertuar Kina Centrum z publicznego API strony, Muzeum Okręgowe,
Muzeum Etnograficzne, Galeria Sztuki Wozownia, Planetarium, Młyn Wiedzy, Żywe Muzeum Piernika).
Okres: 9.12.2026 – 31.01.2027. Przy każdym źródle portal podaje dzień sprawdzenia; Żywe Muzeum Piernika,
Młyn Wiedzy i cenniki części instytucji pochodzą z 26–27.11.2026. Część instytucji nie opublikowała
jeszcze programu na cały okres — portal to pokazuje, zamiast udawać, że dane są pełne.

Przy każdym wydarzeniu i miejscu jest link do źródła. Godziny, ceny i dostępność biletów mogą się
zmienić — obowiązują informacje organizatora.

Podkład mapy: © współtwórcy OpenStreetMap.

Całość to jeden plik `index.html` bez zewnętrznych zależności (poza podkładem mapy).
Pliki `feeds/*.ics` i `dane/wydarzenia.json` są wygenerowane z danych zapisanych w `index.html`.
