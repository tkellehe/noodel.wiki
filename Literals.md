## Literals

 > unsupported

### Numbers

__Number__ literals have several different ways of instantiation.

### Strings

__String__ literals start with `“` and end with `”` where any of the following characters can be placed in between:

```
¶¤!"#$%&'()*+,-./0123456789:;<=>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\]^_`abcdefghijklmnopqrstuvwxyz{|}~
```
 > Called the _printables_.

When instantiating a __String__ object it will be pushed to the top of the stack. The characters `¤` and `¶` will be interpreted as a space and a new-line respectively. This is because the <code> </code> character is used for separating characters to prevent concatenating commands which can be used to separate __String__ literals. Also, the `\n` character is a much more complicated it deserves its own [page]().  

#### Simple String Golfing

Since this is a code-golfing language, there are shorter ways to do strings. The first and most simplest being that if just the starting `“` is present, the parser will continue to consume all _printable_ characters until a _non-printable_ character or end of the program is found. The second is by ending a stream of _printable_ characters with the `”` which will take all _printable_ characters preceding up to a _non-printable_ or start of the program. The last way is that the _printable_ characters `¤` and `¶` are only used when creating __String__ objects. Therein, if they are present in a continuous stream of _printable_ characters, the opening and closing quotes are not need for the __String__ literal.

### Examples

```
“Hello,¤world!”Hello,¤world!”“Hello,¤world! Hello,¤world!
```

### Arrays