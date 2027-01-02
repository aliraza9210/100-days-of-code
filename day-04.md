# Day 04: Equivalence Partitioning

Equivalence Partitioning is a black-box testing technique. I divide all possible inputs into groups (partitions) where the system should behave the same way, then test just one value from each group instead of testing everything.

Example (LunchApp): suppose an employee can order 1 to 5 meals in one order.

| Partition | Values | Test value | Expected result |
|---|---|---|---|
| Below range | 0 and less | 0 | Rejected |
| Valid range | 1 to 5 | 3 | Accepted |
| Above range | 6 and more | 8 | Rejected |

If 3 meals works, 2 and 4 should also work, because they are in the same partition. Testing one value per partition gives good coverage with very few test cases.

Key point: Equivalence Partitioning picks the groups, and Boundary Value Analysis (Day 03) checks the edges of those groups. Together they cover a field properly without exhaustive testing.

Tomorrow: MongoDB basics - documents and collections.
