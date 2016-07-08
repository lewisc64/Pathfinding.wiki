I calculate the heuristic using the Manhattan method. This is because it cannot travel diagonally, it would not work properly otherwise.

|A|||||||||||||
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|#|||||||||||||
|#|||||||||||||
|#|||||||||||||
|#|#|#|#|#|#|#|#|#|#|#|#|**B**|

`HCost = (difference in y + difference in x) * cost to move 1 tile`

Multiplying by the move cost makes sure it is in scale with the GCost. In my code, the moveCost is 1, so I do not bother with doing this.