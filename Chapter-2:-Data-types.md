# Chapter 2: Data types

some text

Example - convert any number base to any number base

```diff
# any base to any base function example
# Function definition is here
def base_to_base(s_in,b_in,b_out):
   return str_base(int(str(s_in),b_in),"0123456789abcdefghijklmnopqrstuvwxyz"[:b_out])
   

def str_base(number, base):
   (d,m) = divmod(number, len(base))
   if d > 0:
      return str_base(d,base)+base[m] 
   
   return base[m]

- >>> from base_to_base import *
->>> base_to_base("martavohnoutova",36,19)
'15ie5de50cag2f229bi'
->>> base_to_base("2568",10,16)
'a08'
->>> 
``` 