First of all, adding more powerful CPUs or memory is not in the scope of discussion.
we just focus on solving the problem with the same resources.

1. SELECT fields instead of using SELECT *
1. Avoid SELECT DISTINCT
1. Create joins with INNER JOIN (not WHERE)
1. Use WHERE instead of HAVING to define filters
1. Index

# Index type
## B-tree

B-tree index can be used for column comparisons in expressions that use the =, >, >=, <, <=, or BETWEEN operators. 

## Hash

They are used only for equality comparisons that use the =, in, or <=> operators (but are very fast). They are not used for comparison operators such as < that find a range of values.

> Correct index type will improve the performance of what kind of query we are using.

# Query Analyzer
using query analyzer to improve the SQL performance, focus on these two columns Type & Extra

![](https://github.com/jockhuang/javadoc/blob/main/img/Screenshot%202024-01-25%20at%205.40.26%E2%80%AFPM.png?raw=true)

* The performance of type
system > const > eq_ref > ref > fulltext > ref_or_null > index_merge > unique_subquery > index_subquery > range > index > ALL

> If the Type is Index or ALL and the records of the table are huge, we need to improve the SQL or create an index.

* if the Extra column shows Using filesort or Using temporary that also means we need optimization.

# These situations will cause index failure
* !=, <>, NOT IN, NOT EXISTS, NOT LIKE
* Type conversion
* LIKE “%abc%” (LIKE “abc% will use index)
* Any calculations on index column
* OR 

**The following two queries yield the same result; however, the first query took significantly longer to execute.**

![](https://github.com/jockhuang/javadoc/blob/main/img/Screenshot%202024-02-07%20at%206.20.15%E2%80%AFPM.png?raw=true)

![](https://github.com/jockhuang/javadoc/blob/main/img/Screenshot%202024-02-07%20at%206.20.22%E2%80%AFPM.png?raw=true)

**The next two queries serve the same purpose; however, only the second one utilizes an index.**
![](https://github.com/jockhuang/javadoc/blob/main/img/Screenshot%202024-02-07%20at%206.21.25%E2%80%AFPM.png?raw=true)

![](https://github.com/jockhuang/javadoc/blob/main/img/Screenshot%202024-02-07%20at%206.21.35%E2%80%AFPM.png?raw=true)

# Composite index
index(a,b,c)

|   condition	| Using index |
| -------- | ------- |
| where a=3	| Yes, only using a |
| where a=3 and b=5	| Yes, using a,b |
| where a=3 and b=5 and c=4	| Yes, using a,b,c |
| where a=3 and b=5 order by c	| Yes, using a,b,c |
| where b=3 or where c=4	| No |
| where a=3 and c=4	| Yes, only using a |
| where a=3 and b>10 and c=7 | Yes, using a,b |
| where a=3 and b like 'xx%' and c=7	| Yes, using a,b |

# Exceptions
> Sometimes MySQL will give up using index if it thinks full table scan is faster.
* The table is so small that it is faster to perform a table scan than to bother with a key lookup. This is common for tables with fewer than 10 rows and a short row length.

* There are no usable restrictions in the ON or WHERE clause for indexed columns.

* You are comparing indexed columns with constant values and MySQL has calculated (based on the index tree) that the constants cover too large a part of the table and that a table scan would be faster. 

* You are using a key with low cardinality (many rows match the key value) through another column. In this case, MySQL assumes that by using the key it is likely to perform many key lookups and that a table scan would be faster.


# Others

* using ISNULL() to check whether an expression is NULL or not

`null <> null is null, not false`

`null=null is null, not true,`

`Null<>1 is null`

* Add a unique index if the business logic does not allow duplicate values 

* update method only update those fields that want to be changed