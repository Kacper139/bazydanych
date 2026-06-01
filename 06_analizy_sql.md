# 06. Analizy SQL

## Klasyczne agregacje

Sprzedaz wedlug roku:

```sql
SELECT
    d.yearNumber,
    SUM(f.revenue) AS revenue,
    SUM(f.profit) AS profit,
    SUM(f.quantity) AS quantity,
    COUNT(DISTINCT f.orderId) AS orders
FROM factSales f
JOIN dimDate d ON d.dateKey = f.dateKey
GROUP BY d.yearNumber
ORDER BY d.yearNumber;
```

Srednia wartosc pozycji zamowienia wedlug segmentu klienta:

```sql
SELECT
    c.loyaltySegment,
    AVG(f.revenue) AS avgLineRevenue,
    SUM(f.revenue) AS totalRevenue
FROM factSales f
JOIN dimCustomer c ON c.customerKey = f.customerKey
GROUP BY c.loyaltySegment
ORDER BY totalRevenue DESC;
```

## ROLLUP

Sprzedaz w hierarchii rok -> kwartal -> miesiac:

```sql
SELECT
    d.yearNumber,
    d.quarterNumber,
    d.monthNumber,
    SUM(f.revenue) AS revenue
FROM factSales f
JOIN dimDate d ON d.dateKey = f.dateKey
GROUP BY ROLLUP (d.yearNumber, d.quarterNumber, d.monthNumber)
ORDER BY d.yearNumber, d.quarterNumber, d.monthNumber;
```

## CUBE

Sprzedaz wedlug kategorii produktu i regionu sklepu:

```sql
SELECT
    p.categoryName,
    s.region,
    SUM(f.revenue) AS revenue,
    SUM(f.profit) AS profit
FROM factSales f
JOIN dimProduct p ON p.productKey = f.productKey
JOIN dimStore s ON s.storeKey = f.storeKey
GROUP BY CUBE (p.categoryName, s.region)
ORDER BY p.categoryName, s.region;
```

## GROUPING SETS

Porownanie agregacji wedlug czasu, produktu i regionu:

```sql
SELECT
    d.yearNumber,
    p.categoryName,
    s.region,
    SUM(f.revenue) AS revenue
FROM factSales f
JOIN dimDate d ON d.dateKey = f.dateKey
JOIN dimProduct p ON p.productKey = f.productKey
JOIN dimStore s ON s.storeKey = f.storeKey
GROUP BY GROUPING SETS (
    (d.yearNumber),
    (d.yearNumber, p.categoryName),
    (d.yearNumber, s.region),
    (d.yearNumber, p.categoryName, s.region)
)
ORDER BY d.yearNumber, p.categoryName, s.region;
```

## Ranking produktow

```sql
SELECT
    yearNumber,
    productName,
    revenue,
    RANK() OVER (
        PARTITION BY yearNumber
        ORDER BY revenue DESC
    ) AS revenueRank
FROM (
    SELECT
        d.yearNumber,
        p.productName,
        SUM(f.revenue) AS revenue
    FROM factSales f
    JOIN dimDate d ON d.dateKey = f.dateKey
    JOIN dimProduct p ON p.productKey = f.productKey
    GROUP BY d.yearNumber, p.productName
)
ORDER BY yearNumber, revenueRank;
```

## Sprzedaz skumulowana

```sql
SELECT
    d.yearNumber,
    d.monthNumber,
    SUM(f.revenue) AS monthlyRevenue,
    SUM(SUM(f.revenue)) OVER (
        PARTITION BY d.yearNumber
        ORDER BY d.monthNumber
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS cumulativeRevenue
FROM factSales f
JOIN dimDate d ON d.dateKey = f.dateKey
GROUP BY d.yearNumber, d.monthNumber
ORDER BY d.yearNumber, d.monthNumber;
```

## Udzial procentowy w sprzedazy globalnej

```sql
SELECT
    p.categoryName,
    SUM(f.revenue) AS categoryRevenue,
    ROUND(
        100 * SUM(f.revenue) / SUM(SUM(f.revenue)) OVER (),
        2
    ) AS revenueSharePct
FROM factSales f
JOIN dimProduct p ON p.productKey = f.productKey
GROUP BY p.categoryName
ORDER BY categoryRevenue DESC;
```

## Month-over-Month

```sql
SELECT
    yearNumber,
    monthNumber,
    revenue,
    LAG(revenue) OVER (ORDER BY yearNumber, monthNumber) AS previousMonthRevenue,
    ROUND(
        100 * (revenue - LAG(revenue) OVER (ORDER BY yearNumber, monthNumber))
        / NULLIF(LAG(revenue) OVER (ORDER BY yearNumber, monthNumber), 0),
        2
    ) AS momGrowthPct
FROM (
    SELECT
        d.yearNumber,
        d.monthNumber,
        SUM(f.revenue) AS revenue
    FROM factSales f
    JOIN dimDate d ON d.dateKey = f.dateKey
    GROUP BY d.yearNumber, d.monthNumber
)
ORDER BY yearNumber, monthNumber;
```

## Year-over-Year

```sql
SELECT
    yearNumber,
    revenue,
    LAG(revenue) OVER (ORDER BY yearNumber) AS previousYearRevenue,
    ROUND(
        100 * (revenue - LAG(revenue) OVER (ORDER BY yearNumber))
        / NULLIF(LAG(revenue) OVER (ORDER BY yearNumber), 0),
        2
    ) AS yoyGrowthPct
FROM (
    SELECT
        d.yearNumber,
        SUM(f.revenue) AS revenue
    FROM factSales f
    JOIN dimDate d ON d.dateKey = f.dateKey
    GROUP BY d.yearNumber
)
ORDER BY yearNumber;
```

## Wykrywanie anomalii sprzedazowych

```sql
SELECT
    yearNumber,
    monthNumber,
    revenue,
    avgRevenue,
    stdRevenue,
    CASE
        WHEN ABS(revenue - avgRevenue) > 2 * stdRevenue THEN 'Anomaly'
        ELSE 'Normal'
    END AS anomalyFlag
FROM (
    SELECT
        yearNumber,
        monthNumber,
        revenue,
        AVG(revenue) OVER () AS avgRevenue,
        STDDEV(revenue) OVER () AS stdRevenue
    FROM (
        SELECT
            d.yearNumber,
            d.monthNumber,
            SUM(f.revenue) AS revenue
        FROM factSales f
        JOIN dimDate d ON d.dateKey = f.dateKey
        GROUP BY d.yearNumber, d.monthNumber
    )
)
ORDER BY yearNumber, monthNumber;
```
