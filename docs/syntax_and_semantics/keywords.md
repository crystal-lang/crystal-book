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

These are the words the lexer recognizes as possible keywords, not a list of
names that are reserved in every context.

```text
abstract     else               instance_sizeof   protected      typeof
alias        elsif              is_a?             require        uninitialized
alignof      end                lib               rescue         union
annotation   ensure             macro             responds_to?   unless
as           enum               module            return         until
as?          extend             next              select         verbatim
asm          false              nil               self           when
begin        for                nil?              sizeof         while
break        fun                of                struct         with
case         if                 offsetof          super          yield
class        in                 out               then
def          include            pointerof         true
do           instance_alignof   private           type
```

Some other words have special meanings in specific constructions even though
the lexer does not classify them as keywords:

- [`forall`](type_restrictions.md#free-variables) introduces free type variables in a method definition.
- [`previous_def`](methods_and_instance_variables.md#redefining-methods-and-previous_def) calls the previous definition of a method.
