# TrascriptorForYT

[English version](README.md) · [Wersja polska](README_PL.md)

**Od linku z YouTube do transkryptu w pliku TXT.**

TrascriptorForYT zapisuje transkrypty filmów z YouTube w plikach TXT. Wystarczy skopiować link i uruchomić program. Aplikacja najpierw próbuje pobrać napisy. Jeśli nie może ich użyć, pobiera dźwięk i rozpoznaje mowę na Twoim komputerze.

[Pobierz TrascriptorForYT](https://github.com/janekfed/TrascriptorForYT/releases/latest)

## Szybki start

1. Pobierz `TrascriptorForYT_v1.1_PL.zip` z sekcji **Assets** i rozpakuj całe archiwum do folderu, w którym chcesz trzymać program.
2. Uruchom `Utwórz skrót z ikoną.cmd`. Plik utworzy skrót **TrascriptorForYT** w folderze programu i na Pulpicie, po czym sam się usunie.
3. Skopiuj link do filmu z YouTube i otwórz skrót. Program rozpocznie pracę automatycznie.
4. Jeśli aplikacja już czeka na link, skopiuj go i naciśnij **Enter** w oknie programu.

Gotowe pliki znajdziesz w `Pobrane\TrascriptorForYT`. Program wykrywa bieżącą lokalizację folderu Pobrane, także po jego przeniesieniu.

## Okno aplikacji

![Podgląd polskiego okna TrascriptorForYT](docs/screenshots/main-pl.png)

*Podgląd przygotowany na podstawie układu aplikacji.*

| Element | Co pokazuje |
| --- | --- |
| Status | Bieżący etap pracy lub prośbę o skopiowanie linku. |
| Pasek postępu | Trwającą pracę, a gdy da się ją zmierzyć, także postęp. |
| Przewijane szczegóły | Komunikaty z przebiegu działania i szczegóły błędów, które można skopiować. |

Okno zawsze używa ciemnego motywu. Po udanym zapisie program otwiera folder wyników i się zamyka. W razie błędu okno pozostaje otwarte z jego szczegółami.

## Napisy i lokalna transkrypcja

Aplikacja próbuje pobrać napisy dodane przez twórcę lub wygenerowane automatycznie. Jeśli nie uda się pobrać użytecznych napisów, uruchamia model Whisper `small` na procesorze za pomocą faster-whisper. Wersje PL i EN określają język interfejsu. Tekst pozostaje w języku pobranych napisów lub rozpoznanej mowy.

Każdy transkrypt jest zapisywany jako plik TXT w UTF-8, bez znaczników czasu. Nazwa pliku pochodzi z tytułu filmu. Jeśli nazwa jest już zajęta, program dopisuje numer.

## Konfiguracja i wymagania

64-bitowy Windows 10 lub 11, Windows PowerShell 5.1, [64-bitowy Python 3.12 z Tkinterem](https://www.python.org/downloads/windows/) i dostęp do internetu. Jeśli brakuje Pythona, zainstaluj go przed uruchomieniem programu. TrascriptorForYT sam przygotowuje środowisko Pythona i instaluje yt-dlp. Faster-whisper, PyAV i model Whisper pobiera, gdy pierwszy raz potrzebuje lokalnej transkrypcji. Rozpoznawanie mowy odbywa się na Twoim komputerze, a plik TXT jest zapisywany lokalnie.

Po rozpakowaniu ZIP pozostaw folder `TrascriptorForYT_Data` obok pliku tworzącego skrót. Jeśli później przeniesiesz aplikację, uruchom wersjonowany plik CMD z folderu `TrascriptorForYT_Data` w nowej lokalizacji, aby odświeżyć skróty.

## Zgłaszanie problemów

Podaj wersję Windows i Pythona, wersję TrascriptorForYT oraz treść błędu w [zgłoszeniu na GitHubie](https://github.com/janekfed/TrascriptorForYT/issues).

## ☕ Wsparcie

Jeśli TrascriptorForYT jest dla Ciebie przydatny, możesz wesprzeć jego rozwój, stawiając mi kawę!

[![Na kofeinę](https://img.buymeacoffee.com/button-api/?text=Na%20kofein%C4%99&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/janfedorowicz)
