Decompiling in debugging and location reporting add stuff here
=============================================

Abstract:
---------

Decompiling is often used in conjunction with recovering lost
source-code, or reverse engineering code that you don't have
source code access.

Here I describe another use: in tracebacks, debuggers, core dumps and
similar places where accurate position-reporting is desired. I show
how more conventional methods of source-code reporting are vague and
ambiguous.

Decompilation is the most accurate way to describe where the program
currently is, in high-level terms familiar to the programmer. It is
not in widespread use because it is unfamiliar and
labor-intensive. This paper shows how to ameliorate these problems by
giving a pattern for writing decompilers.  I hope to encourage the
incorporation of decompilation into tracebacks, debuggers, core dumps,
and so on.

I show how decompilation also advances the art of debugging optimized
code.

Although effecting a pervasive change in a compiler is arduous and
error-prone, the decompiler can be developed independently.

I also describe a pipeline for a Python decompiler, and show
similarities with a conventional programming-language compiler.

Finally, I describe issues around developing and maintaining a Python
bytecode decompiler, which handles input spanning 14 releases of the
language over some 20 years.

Problems with exiting methods for location reporting
-----------------------------------------------------------------

One of my pet peeves has been the vagueness of reporting a line number
as a position in a program. Consider the following Python code:

```
prev = [100] + range(3)
def boom(p):
  x = prev[prev[p]]
boom(0)
```

If you run this in Python you'll get:

```
IndexError: list index out of range
```

But which index caused the problem?

Or how about errors in:

```
[x[0] for x in d[i] if got[j] == e[j]] # which index?
x = a / b / c           # which divide?
return fib(x) + fib(y)  # which fib?
```

And then there are the problems with _eval()_-like functions which
evaluate a string containing a program-language fragment, or that
evaluate some intermediate representation of a program, such as an
Abstract Syntax Tree, or a code object. In these cases, the program
could have been derived from bits of strings, or evaluating methods at
run time.  Here then, there is no file containing source code as stream
of characters.

The Go language [Pos type type](https://golang.org/pkg/go/token/#Pos)
used in Go's AST is more informed in that it can encode the line
number, file name, column number and byte offset all very compactly as
a pointer. Even better, though, would be to extend this to an interval
or a pointer to a tuple of _Pos_'es. _Go_'s clever implementation takes
advantage of the property that the number of "interesting locations"
in a program, whether a single point or a pair of points, is sparse
compared to the number of bytes of a program.

However after years of experience at trying to get compilers and
interpreters to improve and track location correspondences through
the compilation process and then saved in the run-time system, I have
not been very successful. It is an uphill battle. When I suggested
using interval positions in _Go_, the reaction was that already the
line/column approach was slowing down compilation.

And adding a column position in a compiler that doesn't have this is,
in truth, a big disruptive change and prone to introducing errors. The
LLVM project did this in their revision of gcc, but it took years
before gcc did so as well. In both cases this is only tracked in up to
the parsing phase and not at in run time where it is also useful.

Even with line and column number, you have problems. Consider:

      fn().a
      ^

Is the problem in accessing `fn` , before the call or after?

Again in my experience with _Go_, is there's now a discussion of how
to disambiguate the two and discussion on where _the_ canonical
location should be.

For example, the distinguishing before or after could be done by
putting the column indicator at the beginning and the function
identifier or at the end of it. Except that is ambiguous if the
identifier is a single letter. Shift the column one place before or
after then you have a problem with whether it occurs in the prior
symbol if it is not a black.  So then how about using the opening and
closing parenthesis?  If the language is not like Ruby which doesn't
require parenthesis that might be okay, but then you come to:

     fn.a

we have to decide the same thing after before access of `fn` versus
after that and before access of `.a`. And is this consistent with the
previous choice? And so on.

And even with all this hand wringing, the place ultimately chosen
might cause confusion. For example in the standard C Python
implementation, the line number reported in a multi-line string
happens to be the line number at the end of the string, rather than
the line number of the beginning of a string. I thought this
confusing the first time I encountered it.

A much cleaner, clearer solution using less thought is to supply
an interval. Here the examples above become:

    fn().a
    --

for before, or access to _fn_ and :

    fn().a
    ----

For after the call.

And the second case:

    fn.a
    --

vs.

    fn.a
      --

For the examples given at the beginning of this section, the uncompyle6 decompiler
gives:


    x = prev[prev[0]]
            --------
    x = prev[prev[0]]
        -------------
	[x[0] for x in d[i] if got[j] == e[j]]
      ---
	[x[0] for x in d[i] if got[j] == e[j]]
                    ---
	[x[0] for x in d[i] if got[j] == e[j]]
                              ---
	[x[0] for x in d[i] if got[j] == e[j]]
                                      ---
	x = a / b / c
              -
	x = a / b / c
          -

In sum, the solution given here eliminates the classes of problems
described above:

* ambiguity of location,
* Source doesn't exist as text, and
* making invasive changes to compiler and run-time system

As to the last point, all of this is done without modifying the
compilation process; we do have to hook into the runtime, but only at
the point of an exception which is often easily doable.

Since this is done as a separate isolated section of code or perhaps
and external module, we can afford then to be very precise giving a
location _without_ slowing down compilation or bloating the runtime
system. Even more, position is not just a range of text in the source
code, but it also can be associated with grammar constructs.


I close this section with another example, using my Python 3 debugger
which use uncompyle6's deparsing routines on a simple-minded
implementation of the Fibonacci function:


```
(/tmp/fib.py:1): fib
-> 1 def fib(a):
(trepan3k) up
(/tmp/fib.py:3 @30): fib
(trepan3k) backtrace
##0 fib(a=0) called from file '/tmp/fib.py' at line 1
->1 fib(a=2) called from file '/tmp/fib.py' at line 3
##2 <module> exec()
     '/tmp/fib.py' at line 5
(trepan3k) deparse -p
instruction:           30  CALL_FUNCTION_1       1
grammar LHS: call_function
return fib(a - 1) + fib(a - 2)
                    ----------
Contained in...
Grammar Symbol: binary_expr
return fib(a - 1) + fib(a - 2)
       -----------------------
```

In the above, we went an entry up in the call stack. The output of running
the `deparse` command give the instruction we are
stopped at `CALL_FUNCTION`, the range of source-code text associated
with this, and the larger context which is a `binary_expr`, which here
is the addition.

Some History
---------------

Decompiling isn't a new idea. The code base that I use in Python goes
back almost 20 years, and through a large period of that time there
were a number of maintainers who are anonymous.

In a language like Python, there is a lot of churn from version to
version and keeping the deparser up to date is a bit of a challenge.
In another section I describe how to deal with that.

The earliest authors and developers of the Python decompiler where
well versed with compiler technology. But later maintainers of the
code, not so much. As a result there were hacks and patches done in
places that I believe would have been better done within the
frameworks of the parsing technology rather than through more hock
methods. Later I will describe uncompyle6's pipeline in the hope that
this can be used in other decompilation systems.

Like Python, the decompilation corresponding package for Perl also
goes back almost 20 years. However there is little to no similarity in
the decompiling technique in these decompilers for the two languages.
Perl5's evaluator is tree based. This makes decompilation easier.
There is no parser to build an AST since that's already in place.

Also, there has been less change from release to release of the
instructions over the course of Perl's 30 years or so.

So perhaps it is not surprising that decompilation in Perl is more ad
hoc than Python's decompilation.

While deparsng technology is not new in Perl or Python, what is new,
is using it to find the exact location at runtime, say in a debugger,
or when in a stack trace. In order to do this we just need to keep
around associations from offset to text fragments.  I also keep around
the parse tree for the functions that are contained in the call stack
so as to give non-terminal names and give us the parent context for
the fragment in question.

Also somewhat novel, at least for Python, is beefing up technology and
testing to track the changes over in Python's bytecode over such a
long period of time and releases. (14 versions spanning 20 years).

Debugging Optimized Code
------------------------------

There are difficulties in debugging code that has been optimized. This
is a problem that has been long recognized, and it is one for which
there is no universally accepted approach.

The difficulty arises because a really good optimizer will scramble
the program suitably so that there no longer is one-to-one mapping
between instructions and source-code constructs. Some source code
instructions can be moved around, duplicated, or eliminated. Similarly
from the instruction point of view, an instruction might correspond to
several different places in the source code all at once. Or an
instruction might represent an aspect of execution that is implicit in
the program, and therefore doesn't have corresponding text. Stack
cleanup on leaving a block of code is an example of this. (If you
think you could associate this with the end terminator for the
compound statement, note for example that Python doesn't have such a
text construct, and a single newline can close several compound
statements.)

To work on debuggers in at all, you have to roll up your sleeves and
get your hands plenty dirty. The additional complexity involved with
there is code optimization just make this task harder, so it is
understandable and forgivable that this aspect has largely been ignored.

Here is a canonical tricky problem debugging optimized code.
Suppose the source code looks like:

    if condition then
       # some unconditional code
       a :=  x / z
	else
       # some more unconditional code
       b :=  (x / z) + 2
	end

and suppose an optimizing compiler decides it is safe to rewrite this
as:

    t1 := x / z
    if condition then
       # some unconditional code
       a := t1
	else:
       # some more unconditional code
       b := t1 + 2
	end


Suppose you get an error in the hoisted code, specifically a divide
by zero error in evaluating `x / z`.

If you're trying to figure out what went wrong you are trying to asses
why `z` is zero. You really don't care about all the stuff after the
`t1` assignment in the hoisted code such as what is in the _condition_
or the unconditional code that appears in the _then_ and _else_
branches.

In fact, i is helpful to know that you can just forget about all of
that. What you are interested in is that how `t1` got its value.
And that is exactly is shown in the deparsed code.

You might be puzzled about the assignment to `t1` since you didn't
write `t1` anywhere. It would be nice if the optimizer recorded
somewhere its actions. That way you'd know that this code was
hoisted. Realistically, there is no optimizer in widespread use that
does this in a way that is accessible to a programmer when an error is
encountered.

But if there were information, a decompiler could help here since it
has a parse tree of the source code. So it could feed the source code
or abstract syntax tree to some sort of code comparison analyzer
which also has access to original source.

Currently, programmers debugging optimized code will typically have to
consciously or unconsciously these steps and one of them is a mental
decompilation to understand what the program was actually doing.  So
we've just assisted a step there by turning what might be an
unfamiliar language -- bytecode, or machine instructions -- into the
programming language that the programmer is already familiar with.

In other words, one service a computer can do to assist debugging
optimized code is to as simply and naturally as possible describe
what's there first. From that the additional steps of
unmangle or explaining the transformations come second.

So, I believe that if you just present the code, simply, the way the
computer sees it, if the programmer has reference to the original
source code, the programmer will be able to understand why the two are
equivalent. And in some cases, the programmer might decide to rewrite
the program along the lines of the transformed program.

As an example, in Python when you deparse:

    if x:
        return x
    else:
        return f(x)

the deparser produces the equivalent form:

    return x or f(x)

You may decide that you like this formulation better. On the other hand, if you had:

    JUMP_ABSOLUTE = 100
    ...
    if op == JUMP_ABSOLUTE:

And this deparses to:

    if op == 100:

The kinds of peephole optimizations done by Perl interpreter are often
undoable and the Perl decompiler makes the reverse transformation when
it can.  In Python some reversable peephole optimizations can
sometimes be covered by additional grammar rules.

However an optimization simplifies code, that transformation is not
reversable An example of this in Python is where this code:

    if 1:
      statement

gets simplified in bytecode to:

    statement

If given the line number associated with the original source code
which is often around in the bytecode a programmer can easily infer
out what the transformation that Python interpreter made, and why. More
generally, there may artifacts other than a line number, such as the
existence of certain dead code that tool might use to warn of such a
situation.


In contrast to the simple-minded approach above using decompilation,
most of the other approaches to debugging optimized code involve
changes to the compilation system to include additional
information. That can be an adjunct to decompilation information.

My own experience in debugging optimized code using decompilation has
been positive.


Anatomy of a Deparser: Decompiling is compiler technology too!
------------------------------------------------------------

The Python decompiler, _uncompyle6_, uses this decompiling pipeline:

*  disassemble
*  massage disassembly
*  handle control flow
*  parse using a grammar - (custom grammar rules may added)
*  work on AST to recreate source text and map offsets to fragments of text

This should look somewhat familiar compiler writers; it is similar to
the classic compiler pipeline:

* scanning tokens
* parse using a grammar
* work on AST (e.g type checking, instruction generation)
* register allocation, optimization, final instruction assembly

In this light, decompiling is _much_ simpler than parsing.

For example we don't need to do type checking or register allocation.

And in decompilation it simplifies things to assume the input is well
formed. So we don't even have to understand or all the instructions or
understand it in full gory detail, but instead just enough to recreate
the source.

Below we go into more depth of each decompilation phases.

### Scanning

In conventional compilers technology you scan characters and build up
tokens, like identifier or string. Tokens you have an additional
attribute like 5 for number or "rocky" for string.

In a decompiler, the token is an instruction. The token name is then
the opcode name and the additional attribute is generally the operands
of the instruction.

### Token massaging

In uncompyle6 we do this for constructs that take a variable-length
number of arguments where the count is recorded as an attribute of an
instruction. For example: we see a `BUILD_LIST` instruction that is
expecting two items instead of using a generic rule like:

 `list ::= expr* BUILD_LIST`

we create a custom grammar rule:
 `list ::= expr expr BUILD_LIST_2`

This speeds up parsing by reducing the number of possible rules that
match. It also reduces the possibility of ambiguous parses. Right
after disassembly we make a pass to convert such opcode names.

You might think that at the first point where we turn `BUILD_LIST` into
`BUILD_LIST2` why not just go ahead and add the grammar rule? We will
describe why that isn't done in the Parsing section

### Control Flow

When there is little to no branch optimization, e.g. changing the
targets of an unconditional jump instruction that jump to other
unconditional jump instructions, you can often come up with a grammar
that doesn't need special treatment of control flow. The nesting and
sequencing of compound statements follows well what grammars can
track.  Early versions of Python didn't do branch optimization, so the
decompiler for that didn't have much in the way of control-flow analysis.

Over time more an more branch optimization took place. Any serious
deparser for Python 3.6 will need some sort of control-flow analysis.

The approach used in uncompyle6 is to add pseudo bracketing
tokens. The first one introduced was `COME_FROM`. Later the name was
refined to indicate the larger compound structure, e.g. `COME_FROM_LOOP`

Local inspection of bytecode around an offset is sometimes all that is
needed to distinguish two similar kinds of Python constructs.  For
example, to distinguish `a and b` from `if a: b`, an instruction in the
`if` statement sets will push a block on the evaluation stack while
that is not so for an `and` expression.

I am currently working on full flow-control analysis via basic blocks
and dominator regions.


### Parsing

In "Scanning" section above, we added a custom parse rule as a result
of seeing `BUILD_LIST` with a attribute of 2 (the list contains two
items). We said this was done "before parsing" not "after
disassembly".  You may think that "after disassembly" precisely the
same thing as "before parsing", and while that is roughly true it is
not strictly true here. As with conventional compilers there is a
tokenization phase and parsing phase. So these are distinct with
respect the the larger plan.

Since we support multiple versions of Python we use different grammars
for each version.  So before adding that custom grammar rule, there is
some code to pull in the right grammar for that version of Python.

In a conventional compiler, the grammar is unambiguous: we want a given
source-code construct to mean one thing. In decompiling it is natural
that there can be multiple correct source-code expressions for a given
set of instructions. For example: `if a: then f()` might come out as
the shorter `a and f()`.

uncompyle6 uses a Earley-Algorithm parser which can handle ambiguous
grammars.

#### Making grammars look similar

These may seem obvious, but it is worth mentioning. At the top level
of the grammar symbols for both the AST used by the compiler and the
decompiler can and should be the same. For example, generally a
programming language has statements, and those might be simple
statements and compound statement, with the compound statements taking
different forms like _if_ statements, _loop_ statements and so on.

For interoperability it is desirable to make the decompiler's
nonterminals which generally appear at the top a tree match those
names used in the compilers AST. Again these would be the names for
_statements_, _if statement_  and so on.

Unavoidably though, there has to be some point at which these differ
since ultimately the source code and object code are different
languages.

One other area of grammar-rule writing that I encountered helps in
handling multiple grammars for what is logically single language
n(albeit with slight variations between versions). There are sometimes
additional rules in place grouping one or more terminal symbols so
that at the next level up a grammar rule can be the same between
two grammars.

As a specific example, in Python version 2.6 the sequence
`JUMP_IF_TRUE POP_TOP` was combined into a single opcode
`POP_JUMP_IF_TRUE` in Python 2.7.

So rather than have this rule for the Python 2.7 grammar:

    testtrue_then ::= expr POP_JUMP_IF_TRUE

and this one for the Python 2.6 grammar:

    testtrue_then ::= expr JUMP_IF_TRUE POP_TOP


There is this rule for both Python 2.6, 2.7, and others:

    testtrue_then ::= expr jmp_true


with the corresponding rules for `jmp_true`, e.g. for Python 2.6:

    jmp_true ::= JUMP_TRUE POP_TOP

and for Python 2.7 the singleton rule:

    jmp_true ::= POP_JUMP_IF_TRUE

Although this adds levels to the generated tree, it simplifies
semantic actions.

For example, in the Python grammars `jmp_true` is also used in this rule:

    assert ::= assert_expr jmp_true LOAD_ASSERT RAISE_VARARGS_1 come_froms_pop

By using a single nonterminal here rather than one or two terminal
symbols depending on grammar version, the ordinal position of
`LOAD_ASSERT` is kept the same.  The semantic actions need to pull out
the attribute of that instruction, so having a fixed location of it
helps.  Right now, we have just one set of semantic-action routines to
cover all grammars.

#### AST and display

To simplify display caused by adding that singleton rule, the AST
display routine is jiggered to hide such singleton derivations between
nonterminals.

Another AST simplification we do is to mark certain nonterminals as
being list-oriented. This effect is deeper than visual display though.
When the AST tree builder is building nodes for those kinds
of nonterminals, it appends them to a list. For example:

    stmts -> [stmt, stmt, stmt]

rather than create a chain like:

    stmts -> [stmts, stmt]
                |
                +--> [stmts, stmt]
                       |
		               +--> stmt

### Semantic actions - walking the AST

As mentioned before, we don't necessarily have to use all pieces of
the AST, just enough to recreate the source. In any compiler that maps
high-level constructs (i.e. more abstract and thus shorter sequences)
into longer, lower-level constructs, you expect that there will be
places where a token or text might be duplicated. So a decompiler just
needs to use one of those copies.

Here's an example. Suppose you have a loop that iterates over variable
_i_. There may be code to initialize _i_ before entering the loop and
another instruction to increment the variable _i_. But in the source
code the variable might appear only once as in:

```
for i in range(10):
   print(i)
```

In Python, this particular situation doesn't happen, but still
duplication occurs in other complicated ways. Specifically function
information an be obtained from either part of Python's code structure
for that function or from the instructions that dynamically create the
function.

# Mechanics


## Code Reduction

A big challenge in the Python decompiler code base is maintaining it
as new releases come out. Right now there is a new Python release
about every year. And the code currently supports 15 or so
releases. More often than not, both the programming language and
bytecode change.

It is desirable for a number of reasons to store changes as sets of
differences rather than fully independent code:

* changes in opcodes mean changes in grammar rules; using differences the
  correspondence is more clear, similarly
* changes in grammar can lead to changes in semantic actions
* When a bug is found, naturally, it is found a particular release. Keeping differences facilitates understanding what other releases may be effected.
* Noting differences between release aids in writing other tools. For example, when I started writing a bytecode-to-bytecode converter, totally independent of the decompiler, having listed the version-to-version differences was helpful here.

The way we handle this in _uncompyle6_ is via Object-Oriented
subclassing. The base class however isn't the first version of
Python. Instead we use some middle version for each of the Python 2
and Python 3 releases and work off of that.

Often changes are small, although occasionally there are large
changes. That is why for example the base class for Python 3 is
different from Python 2.

Whenever one works with differences, one needs a way not only to add
new things, but also a way to remove them. As a result, although a bit
unusual, I have extended the Earley Algorithm parser so that it can
remove grammar rules.

## Testing

As any compiler developer knows, testing is important. It is also
generally time consuming since there is a lot of data or programs that
need to be tested and the compilation process is usually not that speedy.

We some common-practice techniques for testing; some are often used in
software engineering, but need a little adaption for compilers.  And
techniques that are in common use in compiler development, we can't
use without some adaption.

Since, as mentioned before, running a full test suite takes a long
time, we have run quick unit tests first. These target specific bits
of code the most precisely, so when they fail generally you know
very narrowly what isolated section of code to look at and fix.

Daniel Bradburn also recently introduced hypothesis testing into the code
base.

We use three free (for open-source project) continuous integration
services: CircleCI, Travis and Appveyor. This also helps out with
running massive regression tests in parallel. With Travis we can cover
may different Python releases which are run in parallel. On CircleCI
we do massive testing using the full installed Python system library.
And Appveyor handles testing on Microsoft Windows.

Another testing technique from software development is measuring code
coverage. However in _uncompyle6_, recall that some of our "code" is
grammar rules.  So I have extended the parser system to record grammar
coverage in the reduction rules. As mentioned before ,rules get pulled
in via subclassing. So looking at grammar coverage has been helpful in
deciding what rules should go where, what rules to remove, and what
additional tests are needed.

A common testing technique used especially in compiler testing is
"round tripping", or performing that some series of transformations
that should lead back exactly to the starting point.

Applied here, this would mean either compiling source, decompiling
that and then checking that the source code is the same with some
fuzzing with respect to say indentation or comments. For this to work
however, we would need to make sure that the source code formatting is
exactly the same as the output we reproduce. Since this requires
additional work, we do not do this. A slight variation of this we
could do is available only in later versions of Python: go one step
further and compare ASTs generated from the source code.

This removes the inessential source-code differences such as comments
and indentation style.

Something similar which we do is start out with bytecode rather than
the source code, decompiling that, and then compile that again. The
end result bytecode should match the original bytecode with some
fuzzing.  However this too is not without problems.

Although it is rare, Python does optimize code. (An example of this
was given earlier.) So the source reproduced will represent optimized
code. We could carry this one step further and do again.

For a limited set of programs that we know will rountrip, we do this
kind of test starting with bytecode. But note that just doing only
2/3's of the round trip will still find errors: decompile bytecode, compile
source code. In that last step, compiling source code, we often find
errors because source code we produced isn't valid.

In Python, as in other large systems there already is a test suite for
checking Python's distributed library code. Since those programs are
self checking, those programs too can be decompiled and run.

# Summary

I introduce the idea of using a decompiler in order to show where a
program is at any given time and mention its use in runtime errors,
stack traces and debuggers. I also show how it may be useful in
debugging optimized code. I then present the design of a decompiler
for Python and show how it is like a conventional compiler, possibly
much simpler. I imagine many of the issues and solutions we described
in the parsing and AST section other compiler writers have encountered
and dealt with in similar fashion. Finally, I discuss the day-to-day
issue issues of testing. Again, I imagine this will also be familiar
those who have worked with compilers.

I hope that this paper serves to demystify a decompilers and encourage
its use more widely in other languages so that in the future there
less ambiguity of error reporting, and more assistance in debugging
optimized code. There is still much to do.
