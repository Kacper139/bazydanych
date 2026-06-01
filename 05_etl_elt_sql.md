# 05. Proces ETL/ELT i SQL

## Kolejnosc zasilania

1. Zaladowanie `dimDate`.
2. Zaladowanie i aktualizacja `dimCustomer`.
3. Zaladowanie i aktualizacja `dimProduct`.
4. Zaladowanie i aktualizacja `dimStore`.
5. Zaladowanie `factSales`.
6. Walidacja liczby rekordow, kluczy obcych i miar.

## Obsluga wartosci NULL

W procesie ETL wartosci tekstowe `NULL` sa zamieniane na `Unknown`, a brakujace klucze wymiarow na rekord techniczny o kluczu `0`.

Przyklad:

```sql
NVL(source.city, 'Unknown')
```

## SCD Typ 1 - `dimStore`

```sql
MERGE INTO dimStore d
USING (
    SELECT
        store_id AS storeId,
        NVL(store_name, 'Unknown') AS storeName,
        NVL(store_type, 'Unknown') AS storeType,
        NVL(country, 'Unknown') AS country,
        NVL(region, 'Unknown') AS region,
        NVL(city, 'Unknown') AS city
    FROM stores
) s
ON (d.storeId = s.storeId)
WHEN MATCHED THEN UPDATE SET
    d.storeName = s.storeName,
    d.storeType = s.storeType,
    d.country = s.country,
    d.region = s.region,
    d.city = s.city
WHEN NOT MATCHED THEN INSERT (
    storeId, storeName, storeType, country, region, city
) VALUES (
    s.storeId, s.storeName, s.storeType, s.country, s.region, s.city
);
```

## SCD Typ 3 - `dimProduct`

```sql
MERGE INTO dimProduct d
USING (
    SELECT
        p.product_id AS productId,
        NVL(p.product_name, 'Unknown') AS productName,
        NVL(c.category_name, 'Unknown') AS categoryName,
        NVL(c.subcategory_name, 'Unknown') AS subcategoryName,
        NVL(p.brand_name, 'Unknown') AS brandName,
        NVL(p.unit_price, 0) AS currentUnitPrice,
        NVL(p.unit_cost, 0) AS currentUnitCost
    FROM products p
    LEFT JOIN categories c ON c.category_id = p.category_id
) s
ON (d.productId = s.productId)
WHEN MATCHED THEN UPDATE SET
    d.productName = s.productName,
    d.previousCategoryName =
        CASE
            WHEN d.categoryName <> s.categoryName THEN d.categoryName
            ELSE d.previousCategoryName
        END,
    d.categoryName = s.categoryName,
    d.subcategoryName = s.subcategoryName,
    d.brandName = s.brandName,
    d.currentUnitPrice = s.currentUnitPrice,
    d.currentUnitCost = s.currentUnitCost
WHEN NOT MATCHED THEN INSERT (
    productId, productName, categoryName, previousCategoryName,
    subcategoryName, brandName, currentUnitPrice, currentUnitCost
) VALUES (
    s.productId, s.productName, s.categoryName, NULL,
    s.subcategoryName, s.brandName, s.currentUnitPrice, s.currentUnitCost
);
```

## SCD Typ 2 - `dimCustomer`

Zamkniecie poprzedniej wersji rekordu:

```sql
MERGE INTO dimCustomer d
USING (
    SELECT
        customer_id AS customerId,
        NVL(first_name, 'Unknown') AS firstName,
        NVL(last_name, 'Unknown') AS lastName,
        gender,
        birth_date AS birthDate,
        NVL(age_group, 'Unknown') AS ageGroup,
        NVL(loyalty_segment, 'Unknown') AS loyaltySegment,
        NVL(country, 'Unknown') AS country,
        NVL(region, 'Unknown') AS region,
        NVL(city, 'Unknown') AS city
    FROM customers
) s
ON (d.customerId = s.customerId AND d.isCurrent = 'Y')
WHEN MATCHED THEN UPDATE SET
    d.validTo = TRUNC(SYSDATE) - 1,
    d.isCurrent = 'N'
WHERE
    d.firstName <> s.firstName
    OR d.lastName <> s.lastName
    OR NVL(d.gender, 'Unknown') <> NVL(s.gender, 'Unknown')
    OR NVL(d.birthDate, DATE '1900-01-01') <> NVL(s.birthDate, DATE '1900-01-01')
    OR d.ageGroup <> s.ageGroup
    OR d.loyaltySegment <> s.loyaltySegment
    OR d.country <> s.country
    OR d.region <> s.region
    OR d.city <> s.city;
```

Dodanie nowych wersji klientow:

```sql
INSERT INTO dimCustomer (
    customerId, firstName, lastName, gender, birthDate, ageGroup,
    loyaltySegment, country, region, city, validFrom, validTo, isCurrent
)
SELECT
    s.customerId,
    s.firstName,
    s.lastName,
    s.gender,
    s.birthDate,
    s.ageGroup,
    s.loyaltySegment,
    s.country,
    s.region,
    s.city,
    TRUNC(SYSDATE),
    NULL,
    'Y'
FROM (
    SELECT
        customer_id AS customerId,
        NVL(first_name, 'Unknown') AS firstName,
        NVL(last_name, 'Unknown') AS lastName,
        gender,
        birth_date AS birthDate,
        NVL(age_group, 'Unknown') AS ageGroup,
        NVL(loyalty_segment, 'Unknown') AS loyaltySegment,
        NVL(country, 'Unknown') AS country,
        NVL(region, 'Unknown') AS region,
        NVL(city, 'Unknown') AS city
    FROM customers
) s
LEFT JOIN dimCustomer d
    ON d.customerId = s.customerId
   AND d.isCurrent = 'Y'
WHERE d.customerKey IS NULL;
```

## Ladowanie tabeli faktow

```sql
INSERT INTO factSales (
    orderId, orderItemId, dateKey, customerKey, productKey, storeKey,
    quantity, grossRevenue, discountAmount, revenue, costAmount, profit, orderCount
)
SELECT
    o.order_id AS orderId,
    oi.order_item_id AS orderItemId,
    TO_NUMBER(TO_CHAR(o.order_date, 'YYYYMMDD')) AS dateKey,
    NVL(dc.customerKey, 0) AS customerKey,
    NVL(dp.productKey, 0) AS productKey,
    NVL(ds.storeKey, 0) AS storeKey,
    oi.quantity,
    oi.quantity * oi.unit_price AS grossRevenue,
    oi.quantity * oi.unit_price * NVL(oi.discount_rate, 0) AS discountAmount,
    (oi.quantity * oi.unit_price) - (oi.quantity * oi.unit_price * NVL(oi.discount_rate, 0)) AS revenue,
    oi.quantity * NVL(oi.unit_cost, 0) AS costAmount,
    ((oi.quantity * oi.unit_price) - (oi.quantity * oi.unit_price * NVL(oi.discount_rate, 0)))
        - (oi.quantity * NVL(oi.unit_cost, 0)) AS profit,
    1 AS orderCount
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
LEFT JOIN dimCustomer dc
    ON dc.customerId = o.customer_id
   AND dc.isCurrent = 'Y'
LEFT JOIN dimProduct dp
    ON dp.productId = oi.product_id
LEFT JOIN dimStore ds
    ON ds.storeId = o.store_id
WHERE NOT EXISTS (
    SELECT 1
    FROM factSales f
    WHERE f.orderItemId = oi.order_item_id
);
```

## Kontrole jakosci

```sql
SELECT COUNT(*) AS factRows
FROM factSales;

SELECT COUNT(*) AS missingCustomerRows
FROM factSales
WHERE customerKey = 0;

SELECT COUNT(*) AS invalidRevenueRows
FROM factSales
WHERE revenue < 0 OR quantity <= 0;

SELECT dateKey, COUNT(*) AS rowsPerDate
FROM factSales
GROUP BY dateKey
ORDER BY dateKey;
```
