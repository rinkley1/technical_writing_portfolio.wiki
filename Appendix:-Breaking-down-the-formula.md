Let's go through what each part of the function does, and why we do it. For this we'll use an example with a "Usual price" of $4.99 and a "Price difference" of $0.45.

The goal: divide one number by another.
| Step #1 | The reason |
| --- | --- |
| `divide` | Function with two inputs, with the first divided by the second |

"% difference" value after step #1: 9.0180360721%

The problem: division can leave us with a whole load of decimal points
| Step #2 | The reason |
| --- | --- |
| `round` | Function that rounds a number to the nearest integer |

Value after step #2: 0%

The problem: everything rounds to 0% or 100% 
| Step #3 | The reason |
| --- | --- |
| *10000 | Multiplying the value of step #1 by 10000 creates a higher number to round in step #2 |

Value after step #3: 90200%

New problem: now everything rounds to 0% or 100% 
| Step #4 | The reason |
| --- | --- |
| /10000 | Dividing the rounded number by 10000 brings it back to its true value, but now rounded to two decimal places |

Value after step #4: 9.02%