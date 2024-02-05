Welcome to the ssbi wiki!

## Use the inactive relationship
CALCULATE(SUM())

## Error handling
ERROR()
ISERROR()
IFERROR() - en förenkling av ISERROR() funktionen
## Time intelligence
- Dateadd
	- Visa sales previous week
	- Gör measure som tar diff på nuvarande med sales previous week
	- Färga staplar i diagram där vi går över eller under

```
    CALCULATE(
        [Total Sales],
        DATEADD(
            'Calendar'[Date],
            -7,
            DAY
        )
    )
```

- Datediff



- Sameperiodlastyear
```
CALCULATE(
        [Sum Line Total],
        SAMEPERIODLASTYEAR('Date'[Date])
    )
```

- Parallellperiod

```
   CALCULATE(
        [Sum Line Total],
        PARALLELPERIOD(
            'Date'[Date],
            -1,
            MONTH
        )
    )
```
## Bridge table
Används ibland för att skapa en sorts dimensionstabeller, eller snarare den första bryggan mellan fakta och dimensioner. De har fördelar genom att de enkelt kan sätta ihop innehåll från flera tabeller i en enda fråga och få ut unika värden.
```
Bridge table = DISTINCT(
    UNION(
        ALLNOBLANKROW('Vårdkostnad'[År]),
        ALLNOBLANKROW('Skatteintäkter'[År]),
        ALLNOBLANKROW('Folkmängd'[År]
        )
    ))
```

## Ranking
- Ranka produkter och kunder
- Behöver ske utifrån specifika kategorier
- Går att använda i filter för aktuell visualisering

```
    RANKX(
        ALL('DimProduct'),
        [Sum Line Total]
    )
```
```
RANKX(ALL(DimProduct[Name]), 
[Qty By Order Date], , ASC, Dense)
```

## RANK
RANKX visar ibland felaktiga värden när man visar det i en hierarki där rankingen inte gäller på en viss nivå. RANKX brukar visa 1 på alla rader då. För att hantera det finns det en nyare funktion RANK som hanterar det felet.

```
RANK =
VAR SourceTable =
    ADDCOLUMNS ( ALLSELECTED ( Product[Brand] ), "@Amt", [Rounded Sales] )
VAR Result =
    RANK (
        DENSE,
        SourceTable,
        ORDERBY ( [@Amt], DESC, Product[Brand], ASC )
    )
RETURN
    Result
```

## Skapa egna tabeller
- DATATABLE

```
DataTable("CategoryID", STRING,  
    "Category", STRING  
    ,{  
            {"1","Bikes"},  
            {"2","Parts"},  
            {"3","Clothes"},  
            {"4","Accessories"}
    }  
)
```

- SUMMARIZE

```    
SUMMARIZE(
	'DimCity',
	'DimCity'[City],
	"Sales Sum", [Qty],
	"Number of products", DISTINCTCOUNT(FactSale[Stock Item Key])
)
```

## Moving och Rolling Sums & Averages

- Accumulated sum

```
CALCULATE(
    SUM('FactSale'[Quantity]),
    FILTER(
        ALLSELECTED(DimDate[Date]),
        DimDate[Date] <= MAX(DimDate[Date])
    )
)
```

```
    VAR mindate = STARTOFMONTH('DimDate'[Date])
    VAR maxdate = MAX('DimDate'[Date])
    RETURN
        CALCULATE(
            SUM('FactSale'[Quantity]),
            FILTER(
                ALL('DimDate'[Date]),
                'DimDate'[Date] >= mindate && 'DimDate'[Date] <= maxdate
            )
        )
```