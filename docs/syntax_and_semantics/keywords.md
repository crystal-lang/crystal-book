# Keywords

Crystal gives some words special meaning in its syntax. Whether a word is a
keyword can depend on where it appears. For example, `union` introduces a
[C union](c_bindings/union.md) inside a `lib` declaration but can be a local
variable name outside it.

```crystal-play
union = 1
puts union # => 1
```

## Keyword list

These words have a special meaning in at least some syntactic context. Being
listed does not mean that a word is reserved everywhere.

```text
abstract       elsif          include        require        union
alias          end            lib            rescue         unless
annotation     ensure         macro          return         until
asm            enum           module         select         verbatim
begin          extend         next           self           when
break          false          nil            struct         while
case           for            of             super          with
class          forall         out            then           yield
def            fun            previous_def   true
do             if             private        type
else           in             protected      uninitialized
```

[`forall`](type_restrictions.md#free-variables) introduces free type variables
in a method definition, and
[`previous_def`](methods_and_instance_variables.md#redefining-methods-and-previous_def)
calls the previous definition of a method.

## Built-ins written like method calls

The compiler also treats the following words specially. They are listed
separately because they are written like method calls.

The pseudo-methods [`as`](as.md), [`as?`](as_question.md),
[`is_a?`](is_a.md), [`nil?`](nil_question.md) and
[`responds_to?`](responds_to.md) are usually called on a value, and you cannot
define methods with these names.

The built-in expressions [`alignof`](alignof.md),
[`instance_alignof`](instance_alignof.md),
[`instance_sizeof`](instance_sizeof.md), [`offsetof`](offsetof.md),
[`pointerof`](pointerof.md), [`sizeof`](sizeof.md) and [`typeof`](typeof.md)
take their arguments in parentheses, like a method call, but the parser handles
each of them with its own rule.
