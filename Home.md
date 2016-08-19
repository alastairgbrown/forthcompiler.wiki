* make org work
* ! is /stw /pop /pop
* [ x x x ] bug
* optimization 

Welcome to the forthcompiler wiki!

Optimisation  | Inefficient code | efficient code  | Comments
--------------|------------------|---------------- |-------------
lit           | lit 0            | psh psh xor pop |
push pop      | psh pop          | -               | need to ensure code doesn't jump to pop
swap swap     | swp swp          | -               | need to ensure code doesn't jump to 2nd swp
lshift        | lit Z lshift     | lshift x Z      | same for Rshift
