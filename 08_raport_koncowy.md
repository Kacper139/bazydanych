# 08. Raport koncowy

## 1. Wprowadzenie

Celem projektu bylo zaprojektowanie hurtowni danych wspierajacej analize sprzedazy w srodowisku e-commerce. Hurtownia pozwala analizowac przychody, zysk, rabaty, liczbe sprzedanych sztuk oraz zmiany sprzedazy w czasie.

Projekt obejmuje analize wymagan biznesowych, modelowanie wielowymiarowe, implementacje fizyczna, proces ETL/ELT, analizy SQL oraz podstawowa optymalizacje wydajnosci.

## 2. Obszar analizy

Analizowany obszar obejmuje sprzedaz produktow w sklepach internetowych i regionalnych. Dane pochodza z systemu OLTP zawierajacego informacje o klientach, produktach, zamowieniach, pozycjach zamowien, platnosciach oraz sklepach.

Najwazniejsze pytania biznesowe:

- Jak zmienia sie sprzedaz w czasie?
- Ktore produkty i kategorie generuja najwiekszy przychod?
- Ktore regiony i sklepy osiagaja najlepsze wyniki?
- Jak segment klienta wplywa na wartosc sprzedazy?
- Jak zmienia sie marza i dynamika wzrostu?

## 3. Model logiczny

Zastosowano schemat gwiazdy. Centralna tabela faktow `factSales` przechowuje dane na poziomie pojedynczej pozycji zamowienia.

Wymiary:

- `dimDate`,
- `dimCustomer`,
- `dimProduct`,
- `dimStore`.

Miary:

- `quantity`,
- `grossRevenue`,
- `discountAmount`,
- `revenue`,
- `costAmount`,
- `profit`,
- `orderCount`.

## 4. Slowly Changing Dimensions

W projekcie zastosowano trzy strategie SCD:

| Wymiar | Strategia | Uzasadnienie |
| --- | --- | --- |
| `dimCustomer` | SCD Typ 2 | Zachowanie historii zmian segmentu i lokalizacji klienta |
| `dimProduct` | SCD Typ 3 | Przechowywanie biezacej i poprzedniej kategorii produktu |
| `dimStore` | SCD Typ 1 | Nadpisywanie danych korekcyjnych sklepu |

## 5. Implementacja fizyczna

Struktury bazy danych przygotowano w Oracle SQL. Zdefiniowano:

- tabele wymiarow,
- tabele faktow,
- klucze glowne i obce,
- ograniczenia `CHECK`,
- indeksy B-tree,
- indeksy bitmapowe,
- partycjonowanie tabeli `factSales` wedlug `dateKey`.

## 6. Proces ETL/ELT

Proces zasilania obejmuje:

1. zaladowanie wymiaru czasu,
2. zaladowanie wymiarow klienta, produktu i sklepu,
3. obsluge strategii SCD,
4. zamiane brakujacych wartosci na `Unknown`,
5. zaladowanie tabeli faktow,
6. kontrole jakosci danych.

Do obslugi zmian wykorzystano instrukcje `MERGE` oraz dodatkowe instrukcje `INSERT` dla nowych wersji rekordow SCD Typ 2.

## 7. Analiza wielowymiarowa

Przygotowano zapytania SQL obejmujace:

- klasyczne agregacje z `SUM`, `AVG`, `COUNT`,
- `GROUP BY`,
- `ROLLUP`,
- `CUBE`,
- `GROUPING SETS`,
- `RANK`,
- `SUM() OVER`,
- `LAG`,
- analize Month-over-Month,
- analize Year-over-Year,
- wykrywanie anomalii sprzedazowych.

## 8. Optymalizacja

Wydajnosc zapytan poprawiono przez:

- indeksy bitmapowe na kluczach obcych tabeli faktow,
- indeksy B-tree na kluczach biznesowych wymiarow,
- partycjonowanie `factSales` wedlug daty,
- analize planow wykonania za pomoca `EXPLAIN PLAN` i `DBMS_XPLAN.DISPLAY`.

Przykladowo zapytanie typu `CUBE` moze skorzystac z indeksow bitmapowych, a zapytania ograniczone do jednego roku moga skorzystac z eliminacji partycji.

## 9. Podsumowanie

Projekt spelnia wymagania hurtowni danych okreslone w specyfikacji. Zawiera model gwiazdy, jedna tabele faktow, cztery wymiary, strategie SCD, fizyczne struktury bazy danych, proces ETL/ELT, zapytania analityczne oraz opis optymalizacji.

Hurtownia pozwala wykonywac analizy sprzedazy wedlug czasu, produktu, klienta i sklepu oraz wspiera raportowanie przychodow, zyskow, rabatow i trendow sprzedazowych.
