# 03. Slowly Changing Dimensions

## Cel SCD

Wolno zmieniajace sie wymiary pozwalaja kontrolowac sposob przechowywania zmian atrybutow opisowych. W projekcie zastosowano trzy strategie: SCD Typ 1, SCD Typ 2 i SCD Typ 3.

## `dimCustomer` - SCD Typ 2

Wymiar klienta przechowuje historie zmian. Dotyczy to danych, ktore moga miec znaczenie analityczne w czasie, np. segment lojalnosciowy, miasto lub region.

Kolumny techniczne:

- `validFrom`,
- `validTo`,
- `isCurrent`.

Zasada dzialania:

- jezeli klient pojawia sie po raz pierwszy, tworzony jest nowy rekord,
- jezeli zmieni sie istotny atrybut, stary rekord otrzymuje `validTo` i `isCurrent = 'N'`,
- nowa wersja klienta otrzymuje `validFrom`, `validTo = NULL` i `isCurrent = 'Y'`.

Uzasadnienie:

Historia klienta jest istotna, poniewaz raporty powinny pokazywac sprzedaz zgodnie ze stanem klienta obowiazujacym w momencie transakcji.

## `dimProduct` - SCD Typ 3

Wymiar produktu przechowuje wartosc biezaca i poprzednia dla wybranego atrybutu, np. kategorii produktu.

Kolumny:

- `categoryName`,
- `previousCategoryName`.

Zasada dzialania:

- przy zmianie kategorii dotychczasowa wartosc `categoryName` jest przenoszona do `previousCategoryName`,
- `categoryName` otrzymuje nowa wartosc,
- nie powstaje nowy rekord wymiaru.

Uzasadnienie:

Dla produktu wymagana jest tylko ograniczona historia zmiany kategorii. SCD Typ 3 pozwala porownac biezaca i poprzednia klasyfikacje bez zwiekszania liczby rekordow.

## `dimStore` - SCD Typ 1

Wymiar sklepu jest nadpisywany bez przechowywania historii.

Zasada dzialania:

- jezeli sklep pojawia sie po raz pierwszy, tworzony jest nowy rekord,
- jezeli zmieni sie nazwa sklepu, typ sklepu lub dane adresowe, rekord jest aktualizowany.

Uzasadnienie:

Dane sklepu maja charakter korekcyjny. W projekcie przyjeto, ze biezaca nazwa i lokalizacja sklepu sa wystarczajace do raportowania.

## Podsumowanie strategii

| Wymiar | Typ SCD | Zakres historii |
| --- | --- | --- |
| `dimCustomer` | Typ 2 | Pelna historia wersji klienta |
| `dimProduct` | Typ 3 | Biezaca i poprzednia wartosc kategorii |
| `dimStore` | Typ 1 | Brak historii, nadpisywanie |
