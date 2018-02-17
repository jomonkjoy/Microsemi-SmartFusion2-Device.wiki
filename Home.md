Welcome to the Microsemi-SmartFusion2-Device wiki!
### Root Causes of Timing Issues
1. A large number of paths with a high number of logic levels
2. A large number of high fanout nets
3. High congestion
4. A large number of busses
5. A large number of clock domains
6. A large number of embedded memory blocks
7. Poor synthesis, poor placement and/or poor routing
8. User options and constraints settings

### RTL Coding Rules
| Original | Code |
| --- | --- |
| A when A >= 0 else –A | Not A + 1 when A(31) else A |
| A + 1 when EN = ‘1’ else A | A + EN |
| X < 0 | X(X’HIGH) |
| X – Y = 0 | X=Y |
| X * 9 | X SHL 3 + X |
| X * 15 | X SHL 4 – X |

