# 02. Model logiczny hurtowni danych

## Architektura modelu

Hurtownia danych zostanie zaprojektowana jako schemat gwiazdy. Centralna tabela faktow `factSales` przechowuje mierzalne zdarzenia sprzedazowe, a otaczajace ja wymiary opisuja kontekst analityczny.

## Tabela faktow

Tabela faktow: `factSales`

Granularnosc: jedna pozycja zamowienia, czyli pojedynczy rekord z tabeli OLTP `order_items`.

Taki poziom szczegolowosci pozwala analizowac dane zarowno na poziomie produktu, jak i po agregacji na poziomie zamowienia, klienta, sklepu, regionu lub czasu.

## Miary biznesowe

| Miara | Opis | Sposob obliczenia |
| --- | --- | --- |
| `quantity` | Liczba sprzedanych sztuk | Wartosc z pozycji zamowienia |
| `grossRevenue` | Przychod brutto przed rabatem | `quantity * unitPrice` |
| `discountAmount` | Wartosc rabatu | `quantity * unitPrice * discountRate` |
| `revenue` | Przychod po rabacie | `grossRevenue - discountAmount` |
| `costAmount` | Koszt sprzedanych produktow | `quantity * unitCost` |
| `profit` | Zysk | `revenue - costAmount` |
| `orderCount` | Licznik pozycji lub zamowien | Zwykle `1` dla pozycji faktu |

## Wymiary analityczne

### `dimDate`

Wymiar czasu umozliwia analizy dzienne, miesieczne, kwartalne i roczne.

Hierarchia:

`year -> quarter -> month -> day`

Najwazniejsze atrybuty:

- `dateKey`,
- `fullDate`,
- `dayOfMonth`,
- `dayName`,
- `monthNumber`,
- `monthName`,
- `quarterNumber`,
- `yearNumber`,
- `isWeekend`.

### `dimCustomer`

Wymiar klienta pozwala analizowac sprzedaz wedlug profilu klienta i lokalizacji.

Hierarchie:

- `country -> region -> city`,
- `loyaltySegment -> customer`.

Najwazniejsze atrybuty:

- `customerKey`,
- `customerId`,
- `firstName`,
- `lastName`,
- `gender`,
- `birthDate`,
- `ageGroup`,
- `loyaltySegment`,
- `country`,
- `region`,
- `city`.

### `dimProduct`

Wymiar produktu pozwala analizowac asortyment, kategorie i rentownosc produktow.

Hierarchia:

`category -> subcategory -> product`

Najwazniejsze atrybuty:

- `productKey`,
- `productId`,
- `productName`,
- `categoryName`,
- `previousCategoryName`,
- `subcategoryName`,
- `brandName`,
- `currentUnitPrice`,
- `currentUnitCost`.

### `dimStore`

Wymiar sklepu pozwala analizowac sprzedaz wedlug placowek i regionow.

Hierarchia:

`country -> region -> city -> store`

Najwazniejsze atrybuty:

- `storeKey`,
- `storeId`,
- `storeName`,
- `storeType`,
- `country`,
- `region`,
- `city`.

## Diagram tekstowy

```text
                      dimDate
                         |
dimCustomer -------- factSales -------- dimProduct
                         |
                      dimStore
```

## Relacje

| Tabela faktow | Klucz obcy | Wymiar | Klucz glowny |
| --- | --- | --- | --- |
| `factSales` | `dateKey` | `dimDate` | `dateKey` |
| `factSales` | `customerKey` | `dimCustomer` | `customerKey` |
| `factSales` | `productKey` | `dimProduct` | `productKey` |
| `factSales` | `storeKey` | `dimStore` | `storeKey` |

## Uzasadnienie modelu

Schemat gwiazdy jest czytelny dla analitykow i dobrze wspiera zapytania agregujace. Denormalizacja wymiarow ogranicza liczbe polaczen w zapytaniach, co jest korzystne dla hurtowni danych i raportowania.
