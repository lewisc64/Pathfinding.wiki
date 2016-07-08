I calculate the heuristic using the Manhattan method. This is because it cannot travel diagonally, it would not work properly otherwise.

|A|||||||||||||
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|#|||||||||||||
|#|||||||||||||
|#|||||||||||||
|#|#|#|#|#|#|#|#|#|#|#|#|**B**|

Above is the shortest path from **A** to **B**, if diagonals are not allowed. This is what the Manhattan method calculates ignoring any obstacles.

|A|||||||||||||
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|#|#|#|||||||||||
|||#|#|#|||||||||
|||||#|#|#|||||||
|||||||#|#|#|#|#|#|**B**|

The second path is the same length as the first path, so it is also the shortest route. Manhattan works for both.

`hCost = (difference in y + difference in x) * cost to move 1 tile`

Multiplying by the move cost makes sure it is in scale with the gCost. In my code, the moveCost is 1, so I do not bother with doing this.