# Introduction

A number of semantic actions rules are specified via rules in some
dictionaries. This greatly reduces the need to methods for write
semantic actions that are very similar. And if you know the codes, you
can get a more compact description of actions are to be done.

See
[Writing Semantic-action Rules](https://github.com/rocky/python-spark/wiki/Writing-Semantic-action-rules)
for a general overview.

Here we discuss the specific table rules. We do this by listing it in
one of the tables: `MAP_R0`, `MAP_R`, or `MAP_DIRECT`.

While the `gen_source()` routine is the top level routine for
walking the AST tree produced by parsing, the method `default()` is
the routine that is called for each node when walking the AST. It
figures out from the tables and method definitions that start with
`n_` which method to call. Methods that begin with `n_` take
precidence over format specifiers in tables.

Where there aren't custom `n_` methods actions are directed via
tables, and the `template_engine()` method carries out the actions. It
takes a template tuple list as its first argument and a list arguments
to be applied to the template similar to how the string `%` operator
works in Python.

# Mapping Parse Tree Nodes to a Format Table

Rules for working with an AST tree built after parsing fall into a number of common patterns.

For each kind of pattern we have a table to match that pattern.

The tables in summary form  are:

```

          N&K               N                  N
         / | ... \        / | ... \          / | ... \
        O  O      O      O  O      K         O O      O
                                                      |
                                                      K
      TABLE_DIRECT      TABLE_R             TABLE_R0

```

The values of this table are format specifiers which are described in
a later. But before this we describe in more detail
tables types and give examples of each.



## `TABLE_DIRECT`

The most used table is `TABLE_DIRECT`.

Here both the nonterminal name and key are at the parent.

The degenerate case is where there a grammar item has no children, or is
an instruction but has text associated with that needs to be output. Those kinds of things
you will find here in this dictionary.

Terminal Instructions like `BINARY_ADD` (`+`), or `INPLACE_ADD`
(`+=`), `UNARY_POSITIVE` (`+`) fall into this category.

And what about instructions that sometimes don't have text associated
with them, like `POP_TOP`?  They just don't appear in a table or are
referenced inside a template for any rule that they appear in.

An example of a true non-terminal that has a child is `unary not`.

A fragment of an AST for `unary_not` this would look like this

```
    unary_not (2)
       0. expr
          L.   1       0  LOAD_NAME                'a'
```


## `TABLE_R`

The key appears as the last child.

The AST fragment for `del sys.a` is:

```
    del_stmt (2)
        0. expr
          L.   1       0  LOAD_NAME                'sys'
        1.             2  DELETE_ATTR              'a'
```

And the format specifier for this iss `'%|del %c.%[-1]{pattr}\n', 0 )`
Something simlar goes on for storing attributes as is fond in the `x.a` of
`x.a = 5`


The current python grammar doesn't use this very much.

## `TABLE_R0`

This kind of table doesn't seem to be used.


# Format specifiers

In this section we describe the meaning of specific format specifiers like `%c` or `%|`.

The `%` may optionally be followed by a number (`C`) in square
brackets, which makes the engine walk down to `N[C]` before evaluating
the escape code. The few `TABLE_R` entries ake use of this.
For example

```

    'STORE_ATTR':	( '%c.%[1]{pattr}', 0),
    'DELETE_ATTR':	( '%|del %c.%[-1]{pattr}\n', 0 ),
```


## %c

This is probably the most common specifier. Its argument is a single
integer representing a node index. The specifies that the node and its
children should be decended. For example, For a unary expression
`-val`. We might have the AST tree fragment:

```
      unary_expr (2)
        0. expr
           L.   2       4  LOAD_NAME                'val'
        1. unary_op
                        6  UNARY_NEGATIVE
```

The below template rule for `unary_expr` descends into the `unary_op`
subtree first, (the second child), and _then_  into `expr`:

```
    'unary_expr':   ( '%c%c', 1, 0)
```

## %p

Like `%c` but sets default operator precedence for all the nodes under
the one specificed. Its argument then is a tuple indicating the node
index and the precidence value, an integer.

Operator precidence can change output in requiring grouping symbols or
changing where they appear.

For example, in arithmetic expressions it determines whether we
need parenthesis or not.

Consider this tree:


```
    binary_expr (3)
      0. expr
         binary_expr (3)
           0. expr
             L.   2       4  LOAD_NAME                'x'
           1. expr
                          6  LOAD_NAME                'y'
           2. binary_op
                         8  BINARY_MULTIPLY
      1. expr
                10  LOAD_NAME                'z'
      2. binary_op
                12  BINARY_ADD

```

The tree is unambigous that "x" and "y" should be multiplied before "z" is
added.  That also matches Pythons default or non-parenthesised operator precidence.

When the precedence value of `BINARY_MULTIPLY` is less than that of
`BINARY_ADD` as it is done in the code, we are indicating that
`BINARY_MULTIPLY` in the absense of parenthesis, it groups first and
closest. So the output will for this portion will be: `x * y + z` and
no parenthesis is needed.

However suppose we instead set the precidence of `BINARY_MULTIPLY` to
a larger value than `BINARY_ADD`.  In this case the code will think
that the meaning of `x * y + z` is by default equvalent to `x * (y +
z)`, but the tree indicates that multiplcation" and you must be done
first. So in the output the code will add the explicit parenthesis
giving `(x * y) + z`.

The above is all nice and good, but alas it doesn't explain how `%p`
is used specifically in the code. The above is handle all by setting values for
`BINARY_ADD` and `BINARY_MULTIPLY` in the `PRECIDENCE` dictionary.

So let me describe how it is typically used in the code. Often it is
used to set a node to a very high value which ensures that node groups last
and grabs the most. For example in slices like `a[5:]` we have the
rule:

```
   'slice1':		( '%c[%p:]', 0, (1, 100) ),
```

I am not sure this is strictly needed. Perhaps someone can come up
with a better example and description.



## %C (capital C)

This is used for list-like nodes that can have an arbitrary number of
similar children. It needs a tuple of 3 items, a starting node, the
maximimum value of an end node, and a string to be inserted between
sibling children. Consider the Python statement:

```
a, b, c = (1, 2, 3)
```

The AST fragment for this is:

```
    assign (2)
       0. expr
          L.   1       0  LOAD_CONST               (1, 2, 3)
       1. designator
          unpack (4)
              0.              2  UNPACK_SEQUENCE_3     3
              1. designator
                              4  STORE_NAME               'a'
              2. designator
                              6  STORE_NAME               'b'
              3. designator
                              8  STORE_NAME               'c'
```

Notice that here we want `, ` added between "a" and "b" and "b" and "c".

The table entry for `unpack` then is:

```
  'unpack':		( '%C%,', (1, maxint, ', ') )
```

Which indicates we skip the first node `UNPACK_SEQUENCE_3`. To indicate
we want all remaining items, we give a high number `maxint` which is
defined in the program. And finally we indicate that terms are separated with `, `.

Notice there is also `%,` described next.

## %,

Append `,` if last `%C` only printed one item. This is mostly for tuples
on the LHS of an assignment statement since `BUILD_TUPLE_n` pretty-prints
other tuples. This specifier takes no arguments.


## %P

Similar to `%C` but you also include an additional precidence value as
you add when going from `%c` to `%p`. As with `%C`, I don't have a
good explanation yet of why it is needed. But here is an example from
the code:

```
    'build_tuple2':	( '%P', (0, -1, ', ', 100) )
```

Note that index -1, is used to indicate the last item in the list.


## %D

Same as `%C` this s for left-recursive lists like _kwargs_ where
goes to epsilon at the beginning. If we were to use `%C` an extra separator
with an epsilon would appear at the beginning.

Example:

```
    'kwargs':    	( '%D', (0, maxint, ', ') )

```

## %|

Insert spaces to the current indentation level. Takes no arguments.

## %+

Increase current indentation level. Takes no arguments.


## %-

Decrease current indentation level. Takes no arguments.


## %{ ... }

Evaluates `...` in the context of the current parent node. This specifier takes no arguments.

The most common and simplest situation is to pick out the printable attribute
field of an instruction. For example for `from os import path as p`,
the AST fragment generated is:


```
                  import_as (2)
                         0.              6  IMPORT_FROM              'path'
                         1. designator
                                         8  STORE_NAME               'p'
```

Here we want to pull at the printable attribute of `IMPORT_NAME` and
`STORE_NAME` name. So the format specifier for these keys is:


```

    'IMPORT_FROM':	( '%{pattr}', ),
    'STORE_NAME':	( '%{pattr}', ),
```

A more involved case is in Python 3.6 format specifiers.
The AST fragment for `f'{abc!s}'` is:

```
                  fstring_single (2)
                         0. expr
                            L.   1       0  LOAD_NAME                'abc'
                         1.              2  FORMAT_VALUE          1  '!s'
```

The format specifier is for `fstring_single` is:


```
'fstring_single': ( "f'{%c%{conversion}}'", 0),
```

There is also an `n_fstring_method()` which gets called first. That stores
into the `conversion` attribute.


## %%

Write a `%`. Takes no arguments. It is used for example when we
want to output the inplace modulo operator `%=`.


## Additional fragment deparsing specifiers


### %x

   %x takes an argument (src, (dest...)) and copies all of the range attributes
from src to dest.

For example in:
    'importstmt': ( '%|import %c%x\n', 2, (2,(0,1)), ),

node 2 range information, it in %c, is copied to nodes 0 and 1.

### %r

`%r` associates recursively location information for the string that follows

For example in:

```
   'break_stmt':	( '%|%rbreak\n', ),
```

The node will be associated with the text break, excluding the trailing newline.

Note we associate the accumulated text with the node normally, but we just don't
do it recursively which is where offsets are probably located.

### %b

```
   %b associates the text from the previous start node up to what we have now
```

For example in:

```
  'importmultiple':   ( '%|import%b %c%c\n', 0, 2, 3 ),
```

The node position 0 will be associated with "import".
