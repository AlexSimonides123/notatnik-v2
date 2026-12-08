# Notatnik-v2

## Plik reguł

- Metoda nie może być dłuższa niż dwadzieścia linii.
- Nie zmieniaj plików, o które nie było prośby.

## Specyfikacja

- Kiedy tytuł notatki jest pusty, przycisk zapisu jest nieaktywny.
- Notatki sortujemy od najnowszej.
- Program uruchamia się w mniej niż dwie sekundy. Jest to wymóg konkretnej funkcji/edycji programu, chyba że zostanie wpisane jako niezłomny standard całego programu.

## Konstytucja

- Program nie wymaga połączenia z internetem. Jeśli oznacza to absolutny brak działania sieciowego dla wszystkich funkcji, należy ją potraktować jako punkt konstytucji; jeśli dotyczy tylko bieżącej wersji, trafia do specyfikacji.
- Program jest dla jednej osoby na jednym komputerze.
- Komunikaty o błędach są po polsku.
- Dane nigdy nie opuszczają komputera użytkownika.
- Wszystkie pliki w UTF-8.

## Zapis decyzji

- Wybraliśmy Markdown zamiast JSON, bo plik ma być czytelny w edytorze.
- Zrezygnowaliśmy z wyszukiwania w tej wersji, bo wydłużyłoby tydzień o drugi.

## Zasada narzędzia Spec Kit

Wzorzec konstytucji Spec Kit nakazuje traktować konstytucję jako nadrzędny zbiór zasad: specyfikacje i planowanie muszą być zgodne z jej artykułami, a zmiana konstytucji wymaga osobnej decyzji. Źródło: Spec Kit, `spec-driven.md` i `constitution-template.md`, odczytane 8 grudnia 2026. Dla Notatnika dziewięcioartykułowa konstytucja byłaby bez sensu, bo przy sześciu prostych, trwałych zasadach większy katalog tworzyłby ceremonialne ograniczenia zamiast rzeczywistego wsparcia projektu.
