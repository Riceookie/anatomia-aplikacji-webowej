# Anatomia aplikacji webowej

Krótki opis własnymi słowami: z jakich warstw składa się aplikacja internetowa
i co się dzieje po kliknięciu **„Wyślij zadanie do recenzji"** w StażystApp.

## Trzy warstwy

Każdą aplikację webową można rozłożyć na trzy współpracujące warstwy:

**1. Frontend (klient).** To wszystko, co widzę i klikam w przeglądarce: strony,
formularze, przyciski, kolory. Zbudowany z HTML (treść), CSS (wygląd) i JavaScriptu
(zachowanie). Frontend działa na moim urządzeniu i jego głównym zadaniem jest zebrać
dane od użytkownika, ładnie je pokazać i wysłać do serwera — ale sam niczego trwale
nie przechowuje ani nie decyduje o uprawnieniach.

**2. Backend (serwer).** To „mózg" aplikacji, działający na zdalnym serwerze, którego
użytkownik nie widzi. Przyjmuje żądania z frontendu, sprawdza kto je wysłał i czy ma do
tego prawo, waliduje dane, wykonuje logikę (liczy, porównuje, decyduje) i rozmawia z bazą
danych. To backend jest jedynym miejscem, któremu można zaufać, bo użytkownik nie ma nad
nim kontroli.

**3. Baza danych.** Magazyn, w którym dane są zapisane **na stałe** — konta, zadania,
wiadomości. Kiedy zamknę przeglądarkę albo serwer się zrestartuje, dane dalej tam są.
Baza sama z siebie nic nie decyduje — odpowiada tylko na zapytania, które śle jej backend.

**Analogia (restauracja):** frontend to **kelner** (rozmawia ze mną), backend to
**kuchnia** (przygotowuje zamówienie według zasad), a baza danych to **magazyn/lodówka**
(trzyma składniki). Nie wchodzę do kuchni ani do magazynu — mówię kelnerowi, czego chcę,
a on organizuje resztę i wraca z wynikiem.

## Przepływ: „Wyślij zadanie do recenzji" w StażystApp

Krok po kroku, co się dzieje po kliknięciu przycisku:

1. **Frontend zbiera dane.** Wpisuję URL działającej aplikacji i notatkę, po czym klikam
   „Wyślij do recenzji". JavaScript w przeglądarce pakuje te dane razem z identyfikatorem
   zadania i **wysyła żądanie sieciowe** (HTTP) do backendu, dołączając mój token logowania,
   żeby serwer wiedział, kim jestem.
2. **Backend sprawdza uprawnienia.** Serwer odbiera żądanie i weryfikuje token: czy jestem
   zalogowany i czy to zadanie **należy do mnie**. Sprawdza też, czy dane są sensowne
   (np. czy URL nie jest pusty). Gdyby coś było nie tak — odsyła błąd.
3. **Backend pyta bazę danych.** Jeśli wszystko się zgadza, backend wysyła do bazy polecenie:
   zmień status tego zadania na „w recenzji" oraz zapisz podany URL, notatkę i czas wysłania.
4. **Baza zapisuje i potwierdza.** Baza trwale zapisuje zmianę i **odsyła potwierdzenie** do
   backendu (albo błąd, jeśli zapis się nie powiódł).
5. **Backend odpowiada frontendowi.** Serwer odsyła wynik — „sukces" wraz z nowym stanem
   zadania — z powrotem do przeglądarki.
6. **Frontend pokazuje efekt.** Interfejs aktualizuje się bez przeładowania: zadanie dostaje
   status **„w recenzji"** i widzę potwierdzenie. Dane są już bezpieczne w bazie, więc
   przetrwają zamknięcie przeglądarki i czekają na recenzenta.

## Sprawdź, czy rozumiesz — odpowiedzi

- **Która warstwa sprawdza hasło i dlaczego nie frontend?** Hasło sprawdza **backend**.
  Frontend działa na urządzeniu użytkownika, który może podejrzeć i zmienić jego kod — więc
  nie można mu ufać w kwestii uprawnień. Backend jest pod kontrolą właściciela aplikacji,
  dlatego to on jest „strażnikiem".
- **Gdzie „mieszka" lista zadań po zamknięciu przeglądarki?** W **bazie danych** na serwerze.
  Frontend tylko ją pobiera i wyświetla; sam niczego trwale nie trzyma.
- **Dlaczego frontend nie rozmawia wprost z bazą?** Bo to byłoby niebezpieczne — każdy mógłby
  wtedy czytać i zmieniać cudze dane. Backend stoi „pomiędzy" i pilnuje reguł: sprawdza, kto
  pyta i czy ma prawo do danej operacji.
