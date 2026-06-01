# Projekt hurtowni danych - e-commerce

Dokumentacja opisuje projekt hurtowni danych dla analizy sprzedazy w srodowisku e-commerce. Zakres odpowiada wymaganiom z `projekt_opis.pdf`: analiza biznesowa, model wielowymiarowy, implementacja fizyczna, ETL/ELT, analizy SQL oraz optymalizacja.

## Zawartosc

1. [Analiza wymagan](01_analiza_wymagan.md)
2. [Model logiczny](02_model_logiczny.md)
3. [Slowly Changing Dimensions](03_scd.md)
4. [Model fizyczny i SQL](04_model_fizyczny_sql.md)
5. [ETL/ELT i SQL](05_etl_elt_sql.md)
6. [Analizy SQL](06_analizy_sql.md)
7. [Optymalizacja](07_optymalizacja.md)
8. [Raport koncowy](08_raport_koncowy.md)

## Przyjete zalozenia

- Dziedzina: sprzedaz internetowa i sklepy regionalne.
- Architektura: schemat gwiazdy.
- Baza docelowa: Oracle Database.
- Glowna tabela faktow: `factSales`.
- Granularnosc: pojedyncza pozycja zamowienia.
- Wymiary: `dimDate`, `dimCustomer`, `dimProduct`, `dimStore`.
- Strategie SCD: typ 2 dla klienta, typ 3 dla produktu, typ 1 dla sklepu.

## Rezultat projektu

Rezultatem jest kompletna dokumentacja hurtowni danych, zawierajaca schemat logiczny, projekt fizyczny, przykladowe skrypty SQL, proces ETL/ELT, zapytania analityczne oraz opis optymalizacji wydajnosci.
# bazydanych
