Podstawowa funkcjonalność:
* 2 rodzaje kont użytkowników
  * opiekun
  * starsza osoba


Przy zakladaniu konta wybieramy role i przypisujemy sobie starszą osobe/opiekuna(wielu do wielu)

U opiekuna funkcjonalność: 
* Sprawdzenie lokalizacji starszej osoby
* wysłanie punktu planu do kalendarza
* kontakt do starszej osoby

U starszej osoby
* monitoring upadków
* monitoring lokalizacji
* wyświetlanie powiadomień i jakiś dashboard z nimi
* możliwość szybkiego kontaktu
* obsługa dla niedowidzących
* kalendarz: wizyty u lekarzy + harmonogram przyjmowania leków - tutaj powiadomienie wyskakujące w telefonie


Aspekty techniczne:
* Backend z wykorzystaniem firebase
* Frontend Kotlin na platforme android
* Wykorzystanie api androidowych do:
  * Dzwonienia
  * Czujnika ruchu
  * Kalendarza