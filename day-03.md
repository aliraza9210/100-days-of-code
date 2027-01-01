# Day 03: Boundary Value Analysis

Boundary Value Analysis (BVA) means testing the edges of a range, because bugs mostly hide at the boundaries, not in the middle.

Example: if a field accepts 1 to 100, test 0, 1, 2, 99, 100 and 101.

Real case from my testing: a login email field had a 74 character limit. The boundary values to test are 73, 74 and 75 characters.

Tomorrow: equivalence partitioning.
