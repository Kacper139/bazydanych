# 01. Analiza wymagan biznesowych

## Obszar analizy

Celem projektu jest zaprojektowanie hurtowni danych wspierajacej analize sprzedazy w srodowisku e-commerce. Hurtownia pozwala analizowac zamowienia, przychody, marze, rabaty, klientow, produkty, sklepy oraz zmiany sprzedazy w czasie.

Rozwiazanie jest przeznaczone dla:

- kierownictwa sprzedazy,
- analitykow biznesowych,
- dzialu marketingu,
- menedzerow regionalnych,
- osob odpowiedzialnych za asortyment i rentownosc produktow.

## Pytania biznesowe

Hurtownia danych powinna odpowiadac na nastepujace pytania:

- Jak zmienia sie wartosc sprzedazy w ujeciu miesiecznym, kwartalnym i rocznym?
- Ktore kategorie, podkategorie i produkty generuja najwyzszy przychod?
- Ktore produkty maja najwyzsza marze?
- Jak sprzedaz rozklada sie wedlug regionow i sklepow?
- Jakie segmenty klientow generuja najwieksza wartosc zamowien?
- Jak zmienia sie srednia wartosc koszyka w czasie?
- Jak rabaty wplywaja na przychod i zysk?
- Czy wystepuja anomalie sprzedazowe, np. nietypowe spadki lub wzrosty?

## Raporty analityczne

Planowane raporty:

- raport sprzedazy wedlug hierarchii czasu: rok -> kwartal -> miesiac,
- raport sprzedazy wedlug kategorii, podkategorii i produktu,
- raport przychodow i liczby zamowien wedlug kraju, wojewodztwa, miasta i sklepu,
- raport sredniej wartosci zamowienia wedlug metody platnosci,
- raport marzy wedlug produktu i kategorii,
- ranking najlepiej sprzedajacych sie produktow,
- analiza dynamiki Month-over-Month i Year-over-Year.

## System zrodlowy OLTP

System zrodlowy jest transakcyjna baza e-commerce. Dane operacyjne sa przechowywane w postaci znormalizowanej, zoptymalizowanej pod obsluge zamowien.

Przykladowe tabele OLTP:

| Tabela | Opis |
| --- | --- |
| `customers` | Dane klientow, segment, data urodzenia, lokalizacja |
| `products` | Dane produktow, ceny, koszt, kategoria |
| `categories` | Kategorie i podkategorie produktow |
| `orders` | Naglowki zamowien, klient, sklep, data zamowienia |
| `order_items` | Pozycje zamowien, produkt, ilosc, cena, rabat |
| `payments` | Platnosci, metoda platnosci, status, kwota |
| `stores` | Sklepy, region, miasto, kraj |

## Dodatkowe zrodla danych

Opcjonalne zrodla wspierajace analize:

- plik CSV z planami sprzedazowymi dla sklepow,
- tabela kursow walut, jezeli sprzedaz odbywa sie w wielu walutach,
- slownik segmentow klientow z systemu CRM,
- dane kampanii marketingowych.

W podstawowym zakresie projektu hurtownia jest zasilana z systemu OLTP. Dodatkowe zrodla sa opisane jako mozliwe rozszerzenie.

## Wymagania funkcjonalne

- Zasilanie tabel wymiarow i tabeli faktow.
- Obsluga historii zmian wybranych wymiarow.
- Mozliwosc analiz wedlug czasu, klienta, produktu i sklepu.
- Obliczanie przychodu, zysku, rabatu i liczby sprzedanych sztuk.
- Wsparcie dla agregacji klasycznych i zaawansowanych.
- Wsparcie dla funkcji analitycznych SQL.

## Wymagania niefunkcjonalne

- Spojnosc danych przez klucze glowne i obce.
- Kontrola wartosci `NULL` przez rekordy techniczne typu `Unknown`.
- Wydajnosc zapytan analitycznych przez indeksy i partycjonowanie.
- Czytelnosc modelu przez zastosowanie schematu gwiazdy.
