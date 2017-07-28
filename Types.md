## Types

 > unsupported

### Number

A pass-by-value object representing a real number. This type is volatile and every operation creates a new __Number__ object. __Number__ objects are used for _Boolean_ values where `0` implies `false` and `1` implies `true`. In a _Boolean_ expression, __Number__ objects with the value of `0` are falsy and all other values are truthy.

### String

A pass-by-value object representing an array of characters. This type is volatile and every operation creates a new __String__ object. In a _Boolean_ expression, an empty __String__ object is considered falsy and everything else is considered truthy.

### Array

A pass-by-reference object representing an array that contains any of the possible types. This type is merely mutated by operations which allows for state to be stored with the __Array__ object. This means that when printed to the screen as it is modified the [modifications will be visible](). In a _Boolean_ expression, an empty __Array__ object is considered falsy and everything else is considered truthy. Note that even the stack is one of these __Array__ objects.