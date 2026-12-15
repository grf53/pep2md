---
pep: 824
title: None-coalescing operators
author:
- Marc Mueller
sponsor: Guido van Rossum <guido@python.org>
discussions_to: https://discuss.python.org/t/pep-824-none-coalescing-operators/109161
status: Final
type: Standards Track
created: 20-Sep-2026
python_version: '3.16'
post_history:
- '`22-Sep-2026 <https://discuss.python.org/t/pep-824-none-coalescing-operators/109161>`__'
- '`01-Nov-2026 <https://discuss.python.org/t/pep-824-none-coalescing-operators/109161/74>`__'
resolution: '`24-Nov-2026 <https://discuss.python.org/t/pep-824-none-coalescing-operators/109161/93>`__'
python_status: Final
url: https://peps.python.org/pep-0824/
source_path: https://github.com/python/peps/blob/main/peps/pep-0824.rst
source_commit: 68e08cccd12ad76d4e638beec7ca8b88848501aa
---

::: canonical-doc
`py3.16:??`{.interpreted-text role="ref"}
:::

# Acceptance Notice {#824-acceptance-notice}

The Steering Council has accepted the PEP on the condition that the
`??=` operator is removed.

> We see value in `??` as an explicit way to express a fallback for
> `None`. We think it stands on its own as an operator, making the
> operation easy to identify when reading an expression. Although
> introducing special syntax for `None` represents a change in Python\'s
> mental model, we believe there is value in this focused use.
>
> However, it does not mean that an assignment form is also justified.
> Syntax additions need to offer a clear benefit to readers, and SC
> members remain unconvinced that `??=` sufficiently improves code
> readability. We also raised the lack of a corresponding `or=` operator
> as a concern during our discussion.

See [the full
post](https://discuss.python.org/t/pep-824-none-coalescing-operators/109161/93).
The original proposal including the \"`None`-coalescing\" assignment
operator `??=` can be viewed
`here <824-original-proposal>`{.interpreted-text role="ref"}.

# Abstract

This PEP proposes adding the \"`None`-coalescing\" operator `??`.

The general idea is to provide a conditional operator, similar to `or`,
which instead of truthiness, checks for `None` values.

The \"`None`-coalescing\" operator evaluates the left-hand side, checks
whether it is `not None`, and if not, returns the result. If the value
is `None`, the right-hand side is evaluated and returned.

It is roughly equivalent to:

``` python
# a ?? b
_t if ((_t := a) is not None) else b
```

# Motivation

First officially proposed over ten years ago in (the now deferred)
`505`{.interpreted-text role="pep"}, the idea to add a `None`-coalescing
operator has been along for some time now, discussed at length in
numerous threads, most recently in [^1] and[^2]. This PEP aims to
capture the current state of discussion and proposes a specification for
addition to the Python language. In contrast to `505`{.interpreted-text
role="pep"}, it will only focus on the `None`-coalescing operator. See
the [Deferred Ideas](#deferred-ideas) section for more details.

The `None`-coalescing operator is not a new invention. Several other
modern programming languages have so called \"`null` coalescing\"
operators, including TypeScript[^3], ECMAScript (a.k.a. JavaScript)
[^4], C#[^5], Dart[^6][^7], Swift[^8], Kotlin[^9], PHP[^10][^11] and
more.

The general idea is to provide a conditional operator, similar to `or`,
which instead of truthiness, checks for `None` values.

## Explicit checks for `None`

It is common in Python to use `None` as a default value that cannot be
confused with other inherent default values like `[]`, `""` or `0`. Most
code working with such functions either does some kind of validation to
make sure a valid value is actually returned, maybe returning early or
raising an exception if it is not, or provides a default / fallback
value. To do this, it is common to use `is None` / `is not None` checks.

``` python
class User:
    name: str | None
    @property
    def age(self) -> int | None: ...

def show_user_age(user: User):
    age = user.age
    if age is None:
        age = "unknown"
    print(f"The user age is {age}")
```

Though the intent is clear, it is quite verbose. The target name has to
be repeated multiple times just to be able to assign a default value to
the target variable. It is possible to write this in a more concise form
using a conditional expression. However, that has its own issues.

``` python
def show_user_age(user: User):
    age = user.age if user.age is not None else "unknown"
    print(f"The user age is {age}")
```

Especially for fairly simple value expressions, it is not uncommon to
just repeat them, like in the example above, instead of using an
assignment expression. This could cause problems if the value expression
has side effects which would be executed twice now. Furthermore, there
is not a single agreed upon way to write these expressions. Instead of
putting the value first, some might prefer to invert the check to use
`is None` instead. Reader need to constantly be aware of these
challenges, increasing the mental load.

Using the \"`None`-coalescing\" operator `??` instead, helps to keep the
expression short and predictable while still clearly communicating the
intent.

``` py824
def show_user_age(user: User):
    age = user.age ?? "unknown"
    print(f"The user age is {age}")
```

# Specification

## The `None`-coalescing operator

The `??` operator is added. It first evaluates the left-hand side. The
result is cached, so that the expression is not evaluated again. If the
value is `not None`, the cached result is returned. If it is `None`, the
right-hand side expression is evaluated and returned instead.

``` python
# a ?? b
_t if ((_t := a) is not None) else b
```

### Chaining {#824-spec-chaining}

An expression like `a ?? b ?? c ?? d` evaluates its subexpressions (`a`,
`b`, etc.) from left to right until it finds a value that is not `None`
or reaches the end. If all values are `None`, the result is `None`.

Like `and` and `or`, `??` is **associative**: `(a ?? b) ?? c` has the
same meaning as `a ?? (b ?? c)`.

### Precedence

The precedence of `??` will be lower than `or` but higher than
conditional expressions. Parentheses can be added as necessary to modify
the precedence of individual expressions. Setting the precedence like
this means `or` can easily be replaced with `??` where appropriate
without any surprises. A few examples of how implicit parentheses would
be placed:

``` py824
# x or y ?? 2
(x or y) ?? 2

# a ?? b if c else d
(a ?? b) if c else d
```

### AST changes

A new `Coalesce` operator is added to `boolop` for use in `BoolOp`
nodes.

``` ASDL
expr = BoolOp(boolop op, expr* values)
    | ...

boolop = And | Or | Coalesce
```

### Grammar changes

A new `??` token is added, as well as a new `coalesce` rule. Every rule
which previously referenced the `disjunction` rule is updated to refer
to the `coalesce` rule instead.

``` PEG
coalesce:
    | disjunction ('??' disjunction)+
    | disjunction

disjunction:
    | conjunction ('or' conjunction)+
    | conjunction
```

# Backwards Compatibility

Existing programs will continue to run as is. So far code which used
`??` raised a `SyntaxError`.

# Security Implications

There are no new security implications from this proposal.

# How to Teach This {#824-how-to-teach}

## Prerequisites

Students should already know how the short-circuit operators `and` and
`or` work, and what counts as truthy and falsy values.

## Basics

The `??` operator is a short-circuit operator like `and` and `or` that
only checks whether its left argument is `None`. The others check for
truthiness or falsiness, and treat values like `0`, `""` and `[]` as
falsy.

`a ?? b` is equivalent to `a if a is not None else b`, except that `a`
is only evaluated once. Similarly, `a or b` is equivalent to
`a if a else b`, with `a` evaluated only once.

For example, `d.get(key) ?? make_default()` calls `make_default()` only
when the key is missing or its value is `None`. By contrast,
`d.get(key, make_default())` always evaluates `make_default()`, and
still returns `None` when the key is present with a `None` value.

## Chaining {#824-how-to-chaining}

An expression like `a ?? b ?? c ?? d` evaluates its subexpressions (`a`,
`b`, etc.) from left to right until it finds a value that is not `None`
or reaches the end. If all values are `None`, the result is `None`.

Like `and` and `or`, `??` is **associative**: `(a ?? b) ?? c` has the
same meaning as `a ?? (b ?? c)`.

## Operator precedence

The `??` operator has a lower precedence than `or` and `and`. Thus,
`a ?? b or c` means `a ?? (b or c)`, and `a and b ?? c` means
`(a and b) ?? c`. To get the opposite grouping, use explicit
parentheses.

This precedence is a convention. For clarity, we recommend always adding
parentheses when mixing `??` with `and` or `or`.

## When to use

This is useful when you find yourself writing expressions like
`a if a is not None else b` a lot. It can also replace `a if a else b`
and `a or b` when a `None` check is intended: use `a ?? b` for either.

## When not to use

Do not use these operators when you also want to check for other falsy
values. For example, `name ?? "unknown"` preserves an empty string,
whereas `name or "unknown"` replaces `""` with `"unknown"`.

## Reading expressions out loud

Reading expressions out loud is always lossy. This PEP does not intent
to define an unambiguous way of speaking these operators. The following
is therefore merely meant as a suggestion.

### `None`-coalescing operator

+-----------------------+---------------------+-----------------------+
| Code                  | Pattern             | Example               |
+=======================+=====================+=======================+
| ``` py824             | \"\... or \... if   | \"user dot age `or`   |
| user.age ?? "unknown" | None\"              | unknown `if None`\"   |
| ```                   |                     |                       |
|                       +---------------------+-----------------------+
|                       | \"\... coalesce     | \"user dot age        |
|                       | with \...\"         | `coalesce with`       |
|                       |                     | unknown\"             |
+-----------------------+---------------------+-----------------------+

# Reference Implementation

After this PEP was accepted, the implementation was tracked in [CPython
issue gh-162540](https://github.com/python/cpython/issues/162540).

# Deferred Ideas

## `None`-aware access operators

`505`{.interpreted-text role="pep"} also suggest the addition of the
\"`None`-aware access\" operators `?.` and `?[ ]`. As the
\"`None`-coalescing\" operator has its own use cases, the \"`None`-aware
access\" operators were moved into a separate document, see
`823`{.interpreted-text role="pep"}. Both proposals can be adopted
independently of each other, though they do work well together.

## Add `operator.coalesce`

It was suggested to add a new `coalesce` function to the `operator`
module. This was deferred since the other boolean operators `and` and
`or` do not have a corresponding function either yet.
`operator.and_`{.interpreted-text role="py:func"} and
`operator.or_`{.interpreted-text role="py:func"} exist but those map to
the binary operations `&` and `|`.

# Rejected Ideas

## Add new (soft-) keyword

Python does have a history of preferring keywords over symbols. For
example, though a lot of languages use `&&` and `||` as conditional
operators, Python uses `and` and `or` respectively. As such it was
suggested to use a new (soft-) keyword, e.g. `otherwise`, instead of
`??`.

While the keywords `and` and `or` help avoid ambiguity with the binary
operators `&` and `|`, there is not a corresponding binary operator for
`??`. Furthermore, both keywords are well established in spoken and
written language and therefore immediately obvious to the reader. Not to
mention they are also quite short with just two and three characters.

In comparison, a new (soft-) keyword would likely not have the same
benefits. There is no established short name for it, so while ideas like
`otherwise` could be added, they do not convey an inherent meaning and
for that reason do not provide an immediate advantage. In contrast, the
`??` operator is well-known from other major programming languages.

## Add `??` as a binary operator

`505`{.interpreted-text role="pep"} originally suggested to add `??` as
another binary operator. As such it would have bound more tightly than
the proposed [specification](#precedence).

Though this would have worked fine, it would have suggested that `??` is
similar to other binary operators like `+` or `**`. This is not the
case. While binary operators first evaluate the left- **and** right-hand
side before performing the operation, for `??` only the left-hand side
is evaluated if the values is `not None`. The \"`None`-coalescing\"
operator is much more closely related to the conditional operators `or`
and `and` which also short-circuit the expression for truthy and falsy
values respectively.

Due to their similarities, it is even fair to describe `??` as just a
specialized variant of `or`. While `or` checks for all falsy values,
`??` only checks for the narrower `None`. For truthy values and `None`,
they will output the same:

``` py824-console
>>> a = None
>>> a or 2
2
>>> a ?? 2
2
```

## Use different precedence for `??`

It was discussed what the precedence for `??` should be, in particular
in relationship to `or`.

Looking at the other modern programming languages which have \"`null`
coalescing\" operators, two options for the precedence emerge.

1.  A precedence between binary and comparison operators as seen in both
    Swift[^12] and Kotlin[^13] for their \"Nil-Coalescing\" and
    \"Elvis\" operators respectively.
2.  A precedence between the logical `OR` and conditional / ternary
    operators, see C#[^14], Dart[^15] and PHP[^16]. JS / TS[^17] is
    similar, though parentheses are required when mixing `??` with
    either `||` or `&&`. (See the next [section]() for more details on
    that.)

The relationship of the `None`-coalescing operator proposed in this PEP
to other programming languages is by design. Therefore, it does not make
sense to choose yet another precedence only for Python.

With the decision to add `??` as a boolean operator, see the rejected
idea [Add ?? as a binary operator](#add-as-a-binary-operator) for the
rational, only a precedence close to `and` and `or` makes sense. As
such, option (1) is rejected.

The `??` operator only handles a subset of values compared to `or`, just
`None` instead of all falsy values. By assigning a precedence lower than
`or`, option (2), it is guaranteed that a `not None` but falsy result of
the more specific check `??` is preserved and does not get overwritten
by the broader `or` check.

``` py824
args = {"user_name": ""}  # str or None (if not given as input)
config = {"default_name": "Alice"}

args["user_name"] ?? config["default_name"] or "Guest"
```

In the example above the user explicitly supplied an empty string, a
falsy value, which should be passed on. Assuming a precedence for `??`
lower than `or`, the expression would short-circuit and return `""`
directly after evaluating `args["user_name"]` because `"" is not None`.
Changing the precedence to be equal or higher than `or` would mean that
`or "Guest"` is evaluated even though a valid value was already
supplied.

The altered precedence would break the assumption that `??` can
short-circuit a boolean expression also containing `or` for `not None`
but falsy values, without explicit parentheses. Thus, a precedence lower
than `or` is chosen, option (2), see [Precedence](#precedence)
specification.

## Require parentheses when mixing `??` with `and` and `or`

As explained [before](#use-different-precedence-for), JavaScript
requires parentheses when mixing `??` with `&&` or `||`. It was
suggested that Python could do the same.

The PEP acknowledges that combining different boolean operators can be
confusing and explicitly recommends the use of parentheses for added
clarity in the [How to teach this](#operator-precedence) section. The
question to answer therefore is not whether parentheses are useful but
rather if they should be enforced by the language grammar.

This is rejected. For one, the benefit from strict enforcement would be
minimal. Not only will both `a ?? b or c` and `a or b ?? c` expressions
evaluate as a reader expects without having to think about grouping or
precedence \-- they will short-circuit after each operand if the
condition is met \-- but developers are likely to add parentheses on
their own anyway just to make it more obvious. A larger ecosystem trend
can also be seen in the increasing prevalence of linter and
auto-formatter rules requiring or outright adding parentheses for
boolean expressions automatically, e.g. for Ruff `RUF021`[^18].

Furthermore, strict enforcement would add a new special case compared to
`and` and `or` which would need to be thought and remembered every time
instead of the more general recommendation to just always use
parentheses when mixing any boolean operators, which already exists.

Lastly, while JavaScript requires parentheses, the other languages with
similar precedence only do so when it is required by their type system.
Python itself does not require explicit parentheses for any other
operator either. Even for assignment expressions which almost always
require parentheses, it is not a strict enforcement but rather a
necessity created by the low precedence of `:=`.

## Add protocol to customize coalesce behavior

It was discussed to make the coalesce behavior customizable via a
protocol.

One of the advantages of `??` is that it is limited to only `None`. This
avoids the ambiguity that would come with using `or` where it is not
always immediately obvious if a value will be truthy, especially
considering that objects can define a custom
`object.__bool__`{.interpreted-text role="py:meth"} method.

## Add `None`-coalescing assignment operator

An earlier version also proposed the addition of a \"`None`-coalescing
assignment\" operator `??=`. The operator was
[rejected](#824-acceptance-notice) by the Steering Council and
subsequently removed from the PEP. The original proposal can be viewed
`here <824-original-proposal>`{.interpreted-text role="ref"}.

# Common objections

## Just use a conditional expression

The \"`None`-coalescing\" operator can be considered syntactic sugar for
existing conditional expressions and statements. As such some questioned
whether they would add anything meaningful to the language as a whole.

As shown in the [Motivation](#motivation) section, there are clear
benefits to using the \"`None`-coalescing\" operator. To summarize them
again:

- It helps avoid repeating the variable expression or having to
  introduce a temporary variable.
- Clear control flow, no more `if ... is not None else ...` and the
  inverse `if ... is None else ...` in the same code blocks, reducing
  the mental load while reading code.
- More concise while also being more explicit.

## Proliferation of `None` in code bases

One of the reasons why `505`{.interpreted-text role="pep"} stalled was
that some expressed their concern how \"`None`-coalescing\" and
\"`None`-aware\" operators will affect the code written by developers.
If it is easier to work with `None` values, this will encourage
developers to use them more. They believe that e.g. returning an
optional `None` value from a function is usually an anti-pattern. In
their ideal world the use of `None` would be limited as much as
possible, for example with early data validation.

It is certainly true that new language features affect how the language
as a whole develops. Therefore any changes should be considered
carefully. However, just because `None` represents an anti-pattern for
some, has not prevented the community as a whole from using it
extensively. Rather the lack of a \"`None`-coalescing\" operator has
stopped developers from writing concise expressions and instead often
leads to more complex code which is more difficult to read than
necessary, see the [Motivation](#motivation) section for more details.

## `None` is not special enough

Some mentioned that `None` is not special enough to warrant dedicated
operators.

\"`None`-coalescing\" operators have been added to a number of other
modern programming languages. Furthermore, adding `??` is something
which was suggested numerous times since `505`{.interpreted-text
role="pep"} was first proposed over ten years ago.

In Python `None` is frequently used to indicate the absence of something
better or a missing value. As such it is common to look specifically for
`None` values, for example, to provide a default or fallback value.

## There are better default values than `None`

It was pointed out that there are better domain-specific values to
signal the absence of a value. For example using `""` or an empty
collection as default where appropriate can eliminate unnecessary code.

While this is helpful to keep in mind, it does have its limitations
whenever the inherent default value is also a valid one. As example, for
number values `0` often cannot be used since there is no way to
differentiate it between being used as a default or as an actual value.

It also does not work for custom types since those often do not have
default types at all.

## Use custom sentinels instead of `None`

In Python 3.15, `661`{.interpreted-text role="pep"} added the option to
define custom sentinels using `sentinel`{.interpreted-text
role="py:class"}. This addressed an issue in cases where `None` itself
is a valid value and thus could not be used as sentinel.

In general though, `None` will still be preferred if a sentinel is
needed, simply because it already exists for that exact purpose and is
easier to use.

# Footnotes

# Change History

- 15-Dec-2026:
  - Removed the `??=` operator following the
    [decision](#824-acceptance-notice) of the Steering Council. Added it
    as a [rejected idea](#add-none-coalescing-assignment-operator)
    instead. The original proposal can be viewed
    `here <824-original-proposal>`{.interpreted-text role="ref"}.
  - Replaced [Reference implementation](#reference-implementation) with
    link to issue tracking the implementation in CPython. Removed link
    to online demo.
- 04-Nov-2026:
  - Updated [Add ?? as a binary operator](#add-as-a-binary-operator) and
    added [Use different precedence for
    ??](#use-different-precedence-for) and [Require parentheses when
    mixing ?? with and and
    or](#require-parentheses-when-mixing-with-and-and-or) as rejected
    ideas.
- 31-Oct-2026:
  - Added section on [Chaining](#824-spec-chaining) to the
    specification.
  - Added [Add operator.coalesce](#add-operator.coalesce) as deferred
    idea.
  - Added [Add protocol to customize coalesce
    behavior](#add-protocol-to-customize-coalesce-behavior) as rejected
    idea.
- 20-Oct-2026: Turned `824-how-to-teach`{.interpreted-text role="ref"}
  into a mini-tutorial.

# Appendices

- `824-original-proposal`{.interpreted-text role="ref"}

# Copyright

This document is placed in the public domain or under the
CC0-1.0-Universal license, whichever is more permissive.

[^1]: discuss.python.org: Revisiting PEP 505 - None-aware operators
    (<https://discuss.python.org/t/revisiting-pep-505-none-aware-operators/74568>)

[^2]: discuss.python.org: None-coalescing operator and null-coalescing
    assignment
    (<https://discuss.python.org/t/none-coalescing-operator-and-null-coalescing-assignment/107510>)

[^3]: TypeScript: Nullish Coalescing
    (<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-7.html#nullish-coalescing>)

[^4]: JavaScript: Nullish coalescing operator (??)
    (<https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing>)

[^5]: C# Reference: ?? and ??= operators
    (<https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/null-coalescing-operator>)

[^6]: Dart: Conditional expressions
    (<https://dart.dev/language/operators#conditional-expressions>)

[^7]: Dart: Assignment operators
    (<https://dart.dev/language/operators#assignment-operators>)

[^8]: Swift: Nil-Coalescing Operator
    (<https://docs.swift.org/swift-book/documentation/the-swift-programming-language/basicoperators/#Nil-Coalescing-Operator>)

[^9]: Kotlin: Elvis operator
    (<https://kotlinlang.org/docs/null-safety.html#elvis-operator>)

[^10]: PHP: Null Coalesce Operator
    (<https://wiki.php.net/rfc/isset_ternary>)

[^11]: PHP: Null Coalescing Assignment Operator
    (<https://wiki.php.net/rfc/null_coalesce_equal_operator>)

[^12]: Swift Operator precedence
    (<https://www.programiz.com/swift-programming/operator-precedence-associativity>)

[^13]: Kotlin: Precedence
    (<https://kotlinlang.org/grammar/#expressions>)

[^14]: C# Reference: Operator precedence
    (<https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/#operator-precedence>)

[^15]: Dart: Operators (<https://dart.dev/language/operators>)

[^16]: PHP: Operator precedence
    (<https://www.php.net/manual/en/language.operators.precedence.php>)

[^17]: JavaScript: Operator precedence
    (<https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Operator_precedence#table>)

[^18]: Ruff: parenthesize-chained-operators (RUF021)
    (<https://docs.astral.sh/ruff/rules/parenthesize-chained-operators/>)
