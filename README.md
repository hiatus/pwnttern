# pwnttern

A rewrite of Metasploit's `pattern_create.rb` and `pattern_offset.rb` scripts in Python3 with some more functionality.

## Banner

```
pwnttern [options] [charset1]? [charset2]? ...
    -h, --help          show this banner
    -x, --hex           treat query as a hexadecimal string
    -r, --reverse       reverse query string before searching (useful for handling endianness)
    -l, --length [int]  the length of the pattern
    -q, --query  [str]  print only the offset of [str] in the pattern

    # Default Charsets
    - ABCDEFGHIJKLMNOPQRSTUVWXYZ
    - abcdefghijklmnopqrstuvwxyz
    - 0123456789
```
