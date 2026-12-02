# TrascriptorForYT

[English version](README.md) · [Wersja polska](README_PL.md)

**Od linku z YouTube do transkryptu w pliku TXT.**

TrascriptorForYT to aplikacja dla Windows, która tworzy transkrypty filmów z YouTube. Skopiuj link i uruchom program. Aplikacja najpierw korzysta z dostępnych napisów. Jeśli nie może ich pobrać, rozpoznaje mowę lokalnie.

[Pobierz TrascriptorForYT](https://github.com/janekfed/TrascriptorForYT/releases/latest)

## Szybki start

1. Pobierz `TrascriptorForYT_v1.0_PL.zip` lub `TrascriptorForYT_v1.0_EN.zip` z sekcji **Assets** i rozpakuj całe archiwum.
2. Skopiuj link do filmu z YouTube do schowka.
3. W rozpakowanym folderze uruchom `TrascriptorForYT_v1.0_PL.cmd` dla wersji polskiej lub `TrascriptorForYT_v1.0_EN.cmd` dla angielskiej.
4. Transkrypcja rozpocznie się automatycznie. Jeśli w schowku brakuje poprawnego linku, skopiuj go i naciśnij **Enter** w oknie programu.

Gotowe transkrypty znajdziesz w `Pobrane\TrascriptorForYT`. Jeśli folder Pobrane został przeniesiony lub przekierowany, aplikacja użyje jego aktualnej lokalizacji.

## Najważniejsze funkcje

- Automatyczny start po odczytaniu linku do filmu ze schowka.
- Pobieranie dostępnych napisów lub tworzenie transkryptu przez lokalne rozpoznawanie mowy.
- Zapis transkryptów jako plików tekstowych TXT.
- Automatyczne wykrywanie folderu Pobrane i dodawanie numeru do nazwy, gdy plik już istnieje.
- Informacje o postępie w oknie o zmiennym rozmiarze i szczegóły w razie błędu.
- Polska i angielska wersja programu.

## Jak działa program

TrascriptorForYT korzysta z yt-dlp do pobierania napisów i, w razie potrzeby, dźwięku. Przy pierwszym użyciu aplikacja przygotowuje środowisko Pythona dla potrzebnych bibliotek. Jeśli nie uda się pobrać napisów, program pobiera dźwięk i rozpoznaje mowę lokalnie za pomocą faster-whisper. Model Whisper jest pobierany przy pierwszej lokalnej transkrypcji i zostaje na komputerze.

Po zapisaniu pliku TXT aplikacja otwiera folder wyników i zamyka się. Jeśli przetwarzanie się nie powiedzie, okno pozostaje otwarte z informacją o błędzie.

## Prywatność i jakość transkrypcji

Aplikacja łączy się z YouTube, aby pobrać napisy lub dźwięk. Korzysta też z internetu, gdy potrzebuje pobrać biblioteki i model. Rozpoznawanie mowy odbywa się na Twoim komputerze, a plik TXT jest zapisywany lokalnie.

Jakość transkryptu zależy od dostępnych napisów lub wyrazistości nagrania. Plik TXT zawiera tekst bez znaczników czasu. Wersje PL i EN określają język interfejsu. Aplikacja nie tłumaczy transkryptów.

## Wymagania

- 64-bitowy Windows 10 lub Windows 11.
- 64-bitowy [Python 3.12](https://www.python.org/downloads/windows/) z Tkinterem.
- Internet do pobrania napisów lub dźwięku oraz do pierwszego pobrania bibliotek i modelu.

## Oprogramowanie zewnętrzne

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) pobiera napisy i dźwięk.
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) lokalnie rozpoznaje mowę.
- Tkinter, dołączany do Pythona, obsługuje interfejs okienkowy.

## Zgłaszanie problemów

Jeśli transkrypcja się nie powiedzie, podaj wersję Windows, wersję TrascriptorForYT i treść błędu w [zgłoszeniu na GitHubie](https://github.com/janekfed/TrascriptorForYT/issues/new).

## ☕ Wsparcie

Jeśli TrascriptorForYT jest dla Ciebie przydatny, możesz wesprzeć jego rozwój, stawiając mi kawę!

[![Na kofeinę](https://img.buymeacoffee.com/button-api/?text=Na%20kofein%C4%99&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/janfedorowicz)
