# 0001 — Format pliku z notatkami

## Kontekst

Notatnik z Budowy 2 miał przechowywać krótkie wpisy w pojedynczym, łatwo zrozumiałym pliku, który można otworzyć i poprawić w każdym edytorze. Najbardziej czytelny okazał się prosty format Markdown z osobnym nagłówkiem dla każdej notatki.

## Decyzja

Notatki zapisujemy w jednym pliku `notatki.md`. Każda notatka zaczyna się nagłówkiem `##` zawierającym datę, godzinę i tytuł; treść jest umieszczona pod nagłówkiem. Nowe wpisy dodajemy na początku pliku, więc najnowsza notatka jest zawsze widoczna jako pierwsza.

## Odrzucone

- JSON — nadaje się do automatycznego przetwarzania, ale mniej wygodnie się go czyta i poprawia w zwykłym edytorze.
- Jeden plik na notatkę — przy wielu wpisach folder szybko staje się trudno przeglądany i trudniej wykonać jednolity eksport.
- Przechowywanie w bazie danych — wymagałoby dodatkowej warstwy programu i plik nie byłby natychmiast czytelny w edytorze.

## Skutki

Format można sprawdzić i naprawić ręcznie, a zapisanie treści w jednym pliku upraszcza kopię zapasową. Dodanie nowej notatki wymaga przepisania kolejności istniejących wpisów lub bezpiecznego wstawienia tekstu na początku pliku; operację zapisania należy zaprojektować tak, by nie utracić danych i zachować pełną treść dotychczasowego pliku.
