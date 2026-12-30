# Squeezing Soft Rock Tunnels Database
This repository accompanies the paper *A data-knowledge-driven risk assessment framework for squeezing tunnels based on a large-scale database* by Ruijia Li, Wenqi Ding, Haoyuan Li, Qingzhao Zhang, Chenzhen Qiao, and Fangyu Liu. (https://link.springer.com/article/10.1007/s00603-026-06173-9)

## 1. Literature cases
[Literature_Cases.xlsx] contains all 843 literature-derived cases used in the study. Appendix B, Table B1 provides examples from this portion of the database.
- `Data` contains the case records, with tunnel names, countries or regions, and rock types where available. It also includes tunnel depth, strength-to-stress ratio (SSR), modified rock mass basic quality index [BQ], rock mass quality index (Q), tunnel span, total support stiffness, and maximum relative deformation (ε).
- `References` contains 55 bibliographic entries. The `Data source (reference IDs)` column links each record to its sources by ID.

## 2. Field monitoring data
[Field_Monitoring_Data.xlsx] contains 1,200 publicly available field monitoring records from the project-derived portion of the database. Appendix B, Table B2 provides examples from this portion. The `Data` worksheet includes tunnel depth, SSR, [BQ], tunnel span, total support stiffness, and maximum relative deformation (ε).
At the project owner’s request, the public release omits some records and excludes tunnel names and chainage identifiers to protect project-specific construction information.
