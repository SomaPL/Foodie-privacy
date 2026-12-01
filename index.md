---
title: Polityka prywatności — Foodie
lang: pl
---

# Polityka prywatności aplikacji Foodie

**Wersja 2 · obowiązuje od 1 grudnia 2026 r.**

Foodie to aplikacja do przechowywania przepisów, planowania posiłków
i tworzenia listy zakupów. Ta polityka wyjaśnia, jakie dane przetwarzamy,
po co, gdzie je przechowujemy i jakie masz prawa.

## Administrator danych

Administratorem Twoich danych osobowych jest **Jakub Kot**.
Kontakt we wszystkich sprawach dotyczących danych:
**jakub.kot.p@gmail.com**.

## Aplikacja bez konta

Konto jest dobrowolne. Bez niego wszystkie dane — przepisy, zdjęcia,
plany, listy zakupów, spiżarnia, cele i preferencje — są zapisane
**wyłącznie na Twoim urządzeniu** i nie trafiają do nas. Wyjątki, w których
aplikacja łączy się z internetem także bez konta, opisuje sekcja
„Usługi zewnętrzne”.

## Jakie dane przetwarzamy i po co

| Dane | Cel | Podstawa prawna |
| ---- | --- | --------------- |
| Adres e-mail i hasło (przechowywane wyłącznie jako skrót) | Konto i logowanie | wykonanie umowy — art. 6 ust. 1 lit. b RODO |
| Przepisy, zdjęcia przepisów, składniki, tagi, plany posiłków, lista zakupów, spiżarnia, cele kaloryczne, preferencje | Synchronizacja między Twoimi urządzeniami | wykonanie umowy — art. 6 ust. 1 lit. b RODO |
| Alergie i dieta | Pomijanie w planie posiłków, których nie możesz jeść | Twoja wyraźna zgoda — art. 9 ust. 2 lit. a RODO |
| Zdarzenia planowania posiłków i opinie (tylko uczestnicy badania) | Badanie do pracy magisterskiej | Twoja zgoda — art. 6 ust. 1 lit. a i art. 9 ust. 2 lit. a RODO |
| Treść opinii i przepisy przekazywane modelowi językowemu (tylko uczestnicy badania) | Odczytanie preferencji z opinii i ułożenie planu w badaniu | Twoja zgoda — art. 6 ust. 1 lit. a i art. 9 ust. 2 lit. a RODO |

**Alergie i dieta** to dane o zdrowiu. Pytamy o nie osobno i tylko
wtedy, gdy chcesz z nich skorzystać. Przy koncie są synchronizowane jak
pozostałe dane.

**Badanie** jest dobrowolne i wymaga osobnej zgody w Ustawieniach →
Udział w badaniu. Jej treść opisuje, co trafia do dziennika badawczego.
W dzienniku nie zapisujemy adresu e-mail ani listy alergii, a wyniki
analizujemy pod pseudonimem. Dane badania przechowujemy do 31 grudnia
2027 r.

## Usługi zewnętrzne

- **Supabase** — serwery w Unii Europejskiej (Irlandia). Przechowuje
  konto, zsynchronizowane dane i zdjęcia przepisów. Supabase Inc.
  przetwarza dane na nasze zlecenie, na podstawie umowy powierzenia
  ze standardowymi klauzulami umownymi.
- **Open Food Facts** — gdy zeskanujesz kod kreskowy produktu, aplikacja
  wysyła do openfoodfacts.org sam numer kodu, żeby pobrać nazwę
  i wartości odżywcze. Nie wysyła żadnych danych o Tobie.
- **Strony z przepisami** — gdy importujesz przepis z adresu strony,
  aplikacja pobiera tę stronę bezpośrednio z Twojego urządzenia. Strona
  widzi wtedy Twój adres IP, jak przy zwykłym otwarciu w przeglądarce.

Rozpoznawanie tekstu ze zdjęcia przepisu działa **na urządzeniu**
(Google ML Kit) — zdjęcie nie jest nigdzie wysyłane. Przypomnienia są
planowane lokalnie.

## Model językowy (AI)

W badaniu (Ustawienia → Udział w badaniu) Foodie korzysta z modelu
językowego do dwóch zadań:

- **odczytanie opinii** — z opinii tekstowej model wyciąga preferencje,
  np. „za ostre” albo „nie lubię grzybów”;
- **ułożenie planu** — w jednym z wariantów badania model wybiera posiłki
  spośród Twoich przepisów.

Do modelu trafia tylko to, czego wymaga zadanie: przy opinii — jej treść,
pora posiłku i nazwa przepisu; przy planie — nazwy przepisów z wartościami
odżywczymi, czasem przygotowania, tagami i głównymi składnikami, cel
kaloryczny, ostatnie posiłki i preferencje z Twojego profilu. Model nie
dostaje adresu e-mail, identyfikatora konta, listy alergii ani diety.
Przepisy, których nie możesz jeść, odrzucamy w aplikacji, zanim cokolwiek
trafi do modelu, i sprawdzamy plan ponownie po jego odpowiedzi.

Model działa **na komputerze badacza** (Ollama). Treść opinii nie trafia
do żadnej innej firmy.

Pośrednik między aplikacją a modelem nie zapisuje treści opinii ani
odpowiedzi modelu. Zapisuje dane techniczne — czas, nazwę modelu, liczbę
odczytanych preferencji i identyfikator konta (do dziennego limitu
zapytań).

Model działa tylko w badaniu, na komputerze badacza. Bez zgody badawczej
opinie nie trafiają do modelu, a aplikacja zainstalowana z GitHuba nie
łączy się z żadnym modelem.

## Czego nie robimy

- Nie wyświetlamy reklam.
- Nie używamy narzędzi analitycznych ani śledzących.
- Nie sprzedajemy ani nie udostępniamy danych innym firmom.
- Nie podejmujemy wobec Ciebie zautomatyzowanych decyzji wywołujących
  skutki prawne.

## Jak długo przechowujemy dane

- Dane konta i zsynchronizowane dane — do usunięcia konta.
- Dane badania — do wycofania zgody, najpóźniej do 31 grudnia 2027 r.
- Dane techniczne pośrednika AI — do końca badania, 31 grudnia 2027 r.
- Dane tylko na urządzeniu — do ich usunięcia albo odinstalowania
  aplikacji.

**Usunięcie konta** w aplikacji (Ustawienia → Konto → Usuń konto) kasuje
od razu konto, wszystkie zsynchronizowane dane, zdjęcia i wpisy
w dzienniku badawczym. Kopie zapasowe dostawcy znikają zgodnie z jego
cyklem rotacji.

## Twoje prawa

Masz prawo:

- dostępu do swoich danych i otrzymania ich kopii,
- ich sprostowania i usunięcia,
- ograniczenia przetwarzania i sprzeciwu,
- przenoszenia danych — w Ustawieniach → Eksportuj kopię zapasową
  zapiszesz wszystkie swoje dane w pliku JSON,
- wycofania zgody w dowolnym momencie, bez wpływu na zgodność
  z prawem przetwarzania przed jej wycofaniem,
- wniesienia skargi do Prezesa Urzędu Ochrony Danych Osobowych
  (ul. Stawki 2, 00-193 Warszawa, uodo.gov.pl).

W sprawie praw napisz na jakub.kot.p@gmail.com.

## Bezpieczeństwo

Połączenia z serwerem są szyfrowane (HTTPS). Każde konto widzi wyłącznie
własne dane — pilnują tego reguły dostępu w bazie. Zdjęcia przepisów
leżą w prywatnym magazynie, dostępnym tylko dla ich właściciela.

## Wiek

Aplikacja jest przeznaczona dla osób, które ukończyły 16 lat.

## Zmiany polityki

O istotnych zmianach poinformujemy w aplikacji. Aktualna wersja jest
zawsze dostępna z ekranu Ustawienia → Polityka prywatności.
