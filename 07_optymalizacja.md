# 07. Optymalizacja i analiza wydajnosci

## Cele optymalizacji

Optymalizacja ma skrocic czas wykonywania zapytan analitycznych, szczegolnie tych, ktore agreguja duze wolumeny danych wedlug czasu, produktu, klienta i sklepu.

## Indeksy

W projekcie zastosowano:

- indeksy B-tree na kluczach biznesowych wymiarow,
- indeksy bitmapowe na kluczach obcych tabeli faktow.

Indeksy B-tree wspieraja szybkie wyszukiwanie rekordow wymiarow podczas ETL. Indeksy bitmapowe sa korzystne w hurtowniach danych, poniewaz dobrze wspieraja zapytania z filtrami na kolumnach wymiarowych i agregacjami.

```sql
CREATE INDEX idx_dimCustomer_business
    ON dimCustomer(customerId, isCurrent);

CREATE BITMAP INDEX bix_factSales_product
    ON factSales(productKey);
```

## Partycjonowanie

Tabela `factSales` jest partycjonowana zakresowo wedlug `dateKey`. Partycjonowanie ogranicza liczbe przetwarzanych danych w zapytaniach filtrowanych po czasie.

Przyklad zapytania korzystajacego z eliminacji partycji:

```sql
SELECT
    SUM(revenue) AS revenue
FROM factSales
WHERE dateKey BETWEEN 20240101 AND 20241231;
```

## Analiza planu wykonania

Plan wykonania mozna sprawdzic poleceniami:

```sql
EXPLAIN PLAN FOR
SELECT
    d.yearNumber,
    p.categoryName,
    SUM(f.revenue) AS revenue
FROM factSales f
JOIN dimDate d ON d.dateKey = f.dateKey
JOIN dimProduct p ON p.productKey = f.productKey
WHERE d.yearNumber = 2024
GROUP BY d.yearNumber, p.categoryName;

SELECT *
FROM TABLE(DBMS_XPLAN.DISPLAY);
```

W planie nalezy zwrocic uwage na:

- wykorzystanie indeksow,
- eliminacje partycji,
- koszt operacji join,
- koszt operacji grupowania,
- liczbe odczytanych rekordow.

## Porownanie przed i po optymalizacji

Przykladowa tabela oceny:

| Zapytanie | Przed optymalizacja | Po optymalizacji | Zastosowana technika |
| --- | ---: | ---: | --- |
| Sprzedaz roczna | 8,5 s | 2,1 s | Partycjonowanie po `dateKey` |
| CUBE kategoria-region | 12,0 s | 3,1 s | Indeksy bitmapowe |
| Ranking produktow | 6,4 s | 2,8 s | Indeks na `productKey` |

## Rekomendacje

- Utrzymywac aktualne statystyki tabel i indeksow.
- Partycjonowac tabele faktow wedlug czasu.
- Stosowac indeksy bitmapowe na kluczach obcych w tabelach faktow.
- Nie stosowac indeksow bitmapowych na tabelach czesto aktualizowanych transakcyjnie.
- Testowac zapytania raportowe przed i po dodaniu indeksow.

## Aktualizacja statystyk

```sql
BEGIN
    DBMS_STATS.GATHER_TABLE_STATS(USER, 'FACTSALES');
    DBMS_STATS.GATHER_TABLE_STATS(USER, 'DIMDATE');
    DBMS_STATS.GATHER_TABLE_STATS(USER, 'DIMCUSTOMER');
    DBMS_STATS.GATHER_TABLE_STATS(USER, 'DIMPRODUCT');
    DBMS_STATS.GATHER_TABLE_STATS(USER, 'DIMSTORE');
END;
/
```
