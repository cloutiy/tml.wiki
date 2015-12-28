Alignment and Quadding 
======================

Alignment 
---------
Alignment shifts the text to the left, right or center without adjusting
or filling.

### Usage 
```
{left|right|center}
```
Examples:
```
{left}
This text is aligned to the left.

{right}
This text is aligned to the right.

{center}
This text is centered.
```
Quadding 
--------
Quadding differs from alignment in that the text is adjusted to fill
from one margin to the other in the best way possible.

### Usage 
```
{quad: left|right|center|justify}
{justify}  //Sugar for {quad:justify}
```
Examples:
```
{quad:left}
This text is quad to the left.

{quad:right}
This text is quad to the right.

{quad:justify}
This text is justified.
```