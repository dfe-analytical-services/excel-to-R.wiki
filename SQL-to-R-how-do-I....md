The purpose of this page is to explain how to do SQL tasks in R. We focus on methods that can be applied to the R data frame, using the dplyr package for data manipulations.

dplyr logic focuses around the "pipe" %>% with shortcut ctrl+shift+m. Essentially everything on the left-hand side of %>% gets "piped" into the next argument. This avoids having long lines of code defining new outputs based on previous outputs.

REMEMBER: R is case sensitive, so all references to column names/entries need to be as-is in the dataset you are looking at. Functions exist that can translate all your columns to lower or snake case for ease!

## How to execute common SQL tasks in R


| **Common SQL Task** | **How to do in R (with dplyr)** |
|--|--|
|`SELECT * FROM TABLE`|`table %>% select()`|
|`SELECT ColA, ColB, ColC FROM TABLE`|`table %>% select(ColA, ColB, ColC)`|
|`SELECT DISTINCT ColA FROM TABLE` | `table %>% select(ColA) %>% distinct()`|
|`TABLE A LEFT JOIN (TABLE B) ON TABLEA.x = TABLEB.y`|`tableA %>% left_join(TableB, by = c(x = y))`|
|`CASE WHEN x = 1 THEN 1, WHEN x =2 THEN 2, ELSE 0 END AS New_column_name`|` %>% mutate (New_column_name =  case_when (x == 1 ~ 1, x == 2  ~ 2, TRUE ~ 0))`|
|`CONCAT(LEA, ESTAB) AS LAESTAB`|`%>% mutate(LAESTAB = paste0(LEA, ESTAB))`|
|`SELECT COUNT(*) FROM TABLE`|`table %>% nrow()`|
|`SELECT COUNT(ColA) FROM TABLE`|`table %>% count(colA)`|
|`SELECT Date_column = CONVERT(DATE, Date_column) FROM TABLE`|`table %>% mutate(Date_column = as.Date(Date_column))`|
|`SELECT Number_column = CONVERT(INT, Number_column ) FROM TABLE`|`table %>% mutate(Number_column = as.numeric(Number_column))`|
|`SELECT String_column = CONVERT(VARCHAR, String_column ) FROM TABLE`|`table %>% mutate(String_column = as.character(String_column))`|
|`DROP TableA` | `rm(TableA)`|


## SQL filters in R

| **Common SQL WHERE clause** | **How to do in R (with dplyr)** |
|--|--|
|`WHERE ColA IS NULL`|`%>% filter(is.na(ColA))`|
|`WHERE ColB IS NOT NULL`|`%>% filter(!is.na(ColB))`|
|`WHERE ColA = x OR ColB = y`|`%>% filter (ColA == x \| ColB ==y)`|
|`WHERE ColA = x AND ColB = y`|`%>% filter (ColA == x & ColB ==y)`|
|`WHERE ColA <> x AND ColB <> y`|`%>% subset(!(ColA == x & ColB ==y))`|
|`WHERE ColA in ('x', 'y', 'z')`|`%>% filter(ColA %in% c("x","y","z")`|


## Cube and rollup in R

Using the data.table package, we can recreate cube and rollup SQL commands in R.

[This blog](https://www.r-bloggers.com/2019/03/creating-blazing-fast-pivot-tables-from-r-with-data-table-now-with-subtotals-using-grouping-sets/) has some great examples on how you can do this in R.







