Welcome to the forthcompiler wiki!

Optimisation  | Inefficient code | efficient code  | Comments
--------------|------------------|---------------- |-------------
lit           | lit 0            | psh psh xor pop |
push pop      | psh pop          | -               | need to ensure code doesn't jump to pop
swap swap     | swp swp          | -               | need to ensure code doesn't jump to 2nd swp
