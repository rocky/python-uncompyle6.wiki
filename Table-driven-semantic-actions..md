# Introduction
A number of semantic actions rules are specified via rules in a dictionary. 
See [Writing Semantic-action Rules](https://github.com/rocky/python-spark/wiki/Writing-Semantic-action-rules) for a general overview. 

Here we discuss the specific table rules. We do this by listing it in one of the tables: `MAP_R0`, `MAP_R`, or `MAP_DIRECT`.

These uses a printf-like syntax to direct substitution from attributes
of the nonterminal and its children. The methods `default()` and `engine()`
methods implement most of the below.

Step 1 determines a table (T) and a path to a table key (`K`) from the node type (`N`) (other nodes are shown as O):

```

         N                  N               N&K
     / | ... \          / | ... \        / | ... \
    O  O      O        O  O      K      O  O      O
              |
              K

  MAP_R0 (TABLE_R0)  MAP_R (TABLE_R)  MAP_DIRECT (TABLE_DIRECT)
```

The default is a direct mapping.  The key `K` is then extracted from the subtree and used to find a table entry `T[K]`, if any.  The result is a format string and arguments (a la printf()) for the formatting engine.
 
# Entire source-code deparsing specifiers

Escapes in the format string are:

```
    %c  evaluate children N[A] recursively*
    %C  evaluate children N[A[0]]..N[A[1]-1] recursively, separate by A[2]*
    %P  same as %C but sets operator precedence
    %D  same as %C but is for left-recursive lists like kwargs which
        goes to epsilon at the beginning. Using %C an extra separator
        with an epsilon appears at the beginning
    %,  print ',' if last %C only printed one item (for tuples--unused)
    %|  tab to current indentation level
    %+ increase current indentation level
    %- decrease current indentation level
    %{...} evaluate ... in context of N
    %% literal '%'
    %p evaluate N setting precedence


  * indicates an argument (A) required.
```

The `%` may optionally be followed by a number (`C`) in square brackets, which makes the engine walk down to `N[C]` before evaluating the escape code.

## Additional fragment deparsing specifiers


1. %x
-----

   %x takes an argument (src, (dest...)) and copies all of the range attributes
from src to dest.

For example in:
    'importstmt': ( '%|import %c%x\n', 2, (2,(0,1)), ),

node 2 range information, it in %c, is copied to nodes 0 and 1.

2. %r
-----

`%r` associates recursively location information for the string that follows

For example in:

```
   'break_stmt':	( '%|%rbreak\n', ),
```

The node will be associated with the text break, excluding the trailing newline.

Note we associate the accumulated text with the node normally, but we just don't
do it recursively which is where offsets are probably located.

2. %b
-----

```
   %b associates the text from the previous start node up to what we have now
```

For example in:

```
  'importmultiple':   ( '%|import%b %c%c\n', 0, 2, 3 ),
```

The node position 0 will be associated with "import".


