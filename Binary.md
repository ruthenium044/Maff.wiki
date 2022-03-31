
## Bitwise operators

Bit operators are faster than * or / but same speed as + and -


## Bit flags
Can set bools into an int basically

```CPP
MAGIC = 16; //0001 0000
INTEL =  8; //0000 1000
CHAR  =  4; //0000 0100
FLY   =  2; //0000 0010
INV   =  1; //0000 0001
```

Setting attributes
```CPP
attributes = 20; // 16 + 4
attributes = MAGIC + CHARISMA;
attributes = MAGIC | CHARISMA; //10100

attributes = 0; //clear all
attributes = ~0; //set all
```

Adding
```CPP
attributes |= INTEL; //11100
attributes |= (INTEL | MAGIC | CHAR);
```

Unsetting
```CPP
attributes &= ~MAGIC; //01100
attributes &= ~(INTEL | MAGIC);
``` 

Bitmask
```CPP
bool match = (attributes & MAGIC) != 0; //check if has any of the attributes
bool match = (attributes & (MAGIC | INTEL)) != mask; //check if its exact mask combo
``` 

## Code examples and stuff

Binary sequence print out in C#

![image](https://user-images.githubusercontent.com/31730144/161002051-79c59c94-8517-43eb-b262-b3a12a83e9b2.png)
 

