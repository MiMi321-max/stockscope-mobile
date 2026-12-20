# StockScope mobile

Aplikacja na telefon i komputer (instalowana z Chrome), która pokazuje oceny StockScope dla Twojej listy spółek.
GitHub sprawdza rynek dwa razy w każdy dzień roboczy rano i wysyła jedno powiadomienie do aplikacji ntfy.
Nic nie działa na Twoim komputerze. Transakcje są zapisane tylko na Twoim urządzeniu.

## Co jest w aplikacji

- **Rynek:** przełącznik USA / UE, wyszukiwarka, suwak maksymalnej ceny akcji i sześć zakładek: Najbliższe 48 h,
  Swing 1-mies. (szybkie obroty), Średni termin, Długi termin (z sortowaniem), Wybuchowe (nietypowe zainteresowanie
  z oceną: wybicie czy pompowanie, razem z dzisiejszymi największymi ruchami) i Przegląd (ocena ogólna).
  Obserwowane spółki są zawsze na górze.
- **Szczegóły spółki:** szansa wzrostu w ok. 1, 3 i 6 miesięcy, wszystkie oceny z uzasadnieniem, wykres 90 sesji,
  ocena ryzyka, szanse procentowe i wiadomości.
- **Wyszukiwanie:** wpisz dowolny symbol lub nazwę spółki z USA albo Europy i naciśnij Analizuj. Wynik po ok. 2 minutach.
- **Odświeżanie:** ↻ (prawy górny róg) zleca GitHubowi świeże sprawdzenie (bez powiadomienia), aplikacja odświeża się
  sama po ok. 2 minutach. Wyszukiwanie i odświeżanie wymagają jednorazowo klucza GitHub: Więcej → Wyszukiwanie i odświeżanie.
- **Alerty:** wszystko, co sprawdzenia wykryły w obserwowanych spółkach.
- **Transakcje:** Twoje transakcje z XTB, otwarte pozycje, wynik niezrealizowany i zrealizowany.

## Na co dzień

- Od poniedziałku do piątku ok. 7:30 i 13:30 (zimą; latem 8:30 i 14:30) przychodzi powiadomienie: przed otwarciem
  w Europie i przed otwarciem w USA. Naciśnij je, żeby otworzyć aplikację.
- Zmiana listy spółek: w aplikacji **Więcej → Edytuj listę na GitHubie**. Dopisz `!` przed symbolem, żeby dostawać alerty.
- Zapisuj transakcje z XTB w zakładce **Transakcje** i co jakiś czas rób kopię zapasową (**Więcej**).
- Opcjonalnie lepsze wiadomości: dodaj sekret `FINNHUB_API_KEY` z darmowym kluczem z https://finnhub.io/register

Sygnały wyłącznie edukacyjne. To nie jest porada finansowa.
