As a way to explain how to add new Python language features in uncompyle6, I'll go into an example: adding Python 3.6 Formatted String Literals: [PEP 498](https://www.python.org/dev/peps/pep-0498/). I don't do the full spec, but rather just a simplified version of it.

The bytecode (or rather _word_ code) for this:

```python
def fn(var1, var2):
    return f'{var1}py36_string_interpolation{var2}'
```

is:

```
     2           0  LOAD_CONST                ''
                 3  LOAD_ATTR                 'join'
                 6  LOAD_FAST                 'var1'
                 9  FORMAT_VALUE           0  ''
                12  LOAD_CONST                'py36_string_interpolation'
                15  LOAD_FAST                 'var2'
                18  FORMAT_VALUE           0  ''
                21  BUILD_LIST             3  ''
                24  CALL_FUNCTION          1  '1 positional, 0 keyword pair'
                27  RETURN_VALUE
```

A literal decompilation of the opcodes would be something like:

```python
''.join([fv('var1'), 'py36_string_interpolation', fv('var2')])
```

Try running `uncompyle6 --tree` on the above to get a feel for what the grammar looks like. It's long so I will not copy all of it here.

But it is a little different from the opcodes above. Instead of:

```
  call (3)
       0. expr
            6  LOAD_NAME      1  'fv'
       1. expr
           10  LOAD_CONST     1  'var1'
       2.  12  CALL_FUNCTION  1
```

The `call` replaced by:

```
    LOAD_FAST      'var1'
    FORMAT_VALUE    0

```

In other words, a `FORMAT_VALUE` opcode was added as a special case of a particular kind of function call.

Consulting Python's AST name, it is called a `FormattedValue`. We'll use `formatted_value` just to be consistent with the existing grammar conventions. With this, we have:

```
   formatted_value ::= LOAD_FAST FORMAT_VALUE
```

Also in the list that makes up a "Formated String Literal" are constant strings which in the AST is called `Str`. You will see that above in the second `LOAD_CONST` instruction. So we add a grammar rule for that as well:

```
   str ::= LOAD_CONST
```

Since this is currently for Python 3.6 only, we add that those two grammar rules to class `Python36Parser` in a docstring to a method that starts `p_`.

In the AST, you'll see a list of formatted values and/or strings is combined together in a list called `JoinedStr` so let's make grammar rules for that:

```
   joined_str ::=  LOAD_CONST LOAD_ATTR (formatted_value | str)+
                   BUILD_STRING CALL_FUNCTION
```

And now I get to the first set of technical issues to discuss.

First the simple SPARK parser doesn't have nice operators like `|`, and
grouping of grammar symbols. It does have a `+` and a `*` that can be applied here where
there is only one nonterminal on the left-hand-side.

So instead we need to write this as the more cumbersome:

```
joined_str ::=  LOAD_CONST LOAD_ATTR formatted_value_or_strs
                BUILD_STRING CALL_FUNCTION
formatted_value_or_strs ::= formatted_value_or_str+
formatted_value_or_str ::= formatted_value
formatted_value_or_str ::= str
```

Note that there is recursion in `formatted_value_or_strs` and
I've been told that although the Earley Algorithm parser will tolerate
both forms, the left-recursive form is faster. (There is another memoization
technique that could be added to the parser that would make it handle right recursion
efficiently. However that is currently not done.)

So `+` gets implemented as a left recursion rule, specficially:

```
formatted_value_or_strs ::= formatted_value_or_strs formatted_value_or_str
formatted_value_or_strs ::= format_value_or_str
```

So when you need to code recursion out because `+` and `*`
are not general enough, prefer a left-recursive rule as shown above.

Although the above grammar will probably work, this is generally not
how things are done in uncompyle6. We need to ensure that we keep
grammar parsing efficient. See https://github.com/rocky/python-uncompyle6/wiki/Deparsing-Paper.pdf for details

So instead, in uncompyle6's "ingest" method, when we see the
`BUILD_STRING` it notices it is a list of size 3 and changes the opcode
name to `BUILD_STRING_3`. Then in parsing a custom rule is added. In
other situations it would be:

```
   build_list ::= expr expr expr BUILD_STRING_3
```

However in this situation we have `formatted_value_or_str`. So `joined_str` would be a custom rule added in certain situations when we see `BUILD_STRING` with 3 arguments. So we'd have something like:

```
   joined_str ::=  LOAD_CONST LOAD_ATTR
                   formatted_value_or_str formatted_value_or_str formatted_value_or_str
                   BUILD_STRING CALL_FUNCTION
```

and to hook this into the rest of the grammar:

```
   expr ::= joined_str
```

This again gives a more efficient parse. Note  that there is still little bit of over generality in that grammar rule. In particular the first `LOAD_CONST` would always have a the empty string and the `LOAD_ATTR` would always have `join`. We could handle this in the ingester with a little additional work to change those tokens. For example, we could change `LOAD_CONST LOAD_ATTR` to `LOAD_CONST_NILSTR LOAD_ATTR_JOIN` in those cases where we subsequently see a `FORMAT_VALUE` opcode followed by `BUILD_STRING` and `CALL_FUNCTION` opcodes. And this would make the parsing even more efficient and precise.

Similarly the rule for `formatted_value_or_str` might be a little too general as well since we'd never see to string literals in a row.

Finally comes semantic rules to take the AST and produce the right text.

Nonterminal `formatted_value` has braces around that. So we add it in `TABLE_DIRECT` of `pysource.py` as:

```
    'formatted_value':	( '{%c}', 0),
```



An interpolation rule would be

```
  'joined_str:	( "f'%c', 2),
```

By default it will use the rule for nonterminal `str` which will output nothing. However, in encountering `LOAD_CONST` underneath it will print the value of the string. However it will do this with quotes around it and we don't want those. We have single quotes added in the above `joined_str` rule.

So instead of a table-driven rule we add a procedural rule:

```python
    def n_str(self, node):
        self.write(node[0].pattr)
        self.prune()
```

The `n_` prefix tells the the semantic action walker that this routine handles the non-terminal after the prefix, here: `str`.

The `self.prune()` above causes traversal to stop after printing the "print attribute" (`pattr`) of the first child of str which from the grammar will be a `LOAD_CONST` instruction.

__Note: since writing this, the grammar has been redone to cover more cases. In the refactor,
`formatted_value` is now called `fstring_expr` while `formatted_value_or_str` is now called `formatted_value`. This matches a typical corresponding Python AST more closely. Another nonterminal `fstring_multi` was added to encompass instructions including `BUILD_STRING`.__
