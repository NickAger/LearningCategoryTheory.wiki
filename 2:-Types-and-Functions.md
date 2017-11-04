* What are types? Simplest intuition they are sets of values e.g. `Bool` a set of `True` and `False`; `Char` a set of all unicode characters.
* Sets can be finite or infinite. `String` is infinite. `Integer` in Haskell is infinite.
* There is a category of sets called **Set**
* In the **Set** category objects are sets and morphisms (arrows) are functions.
* **Set** is a special category we can peek inside objects to determine e.g. empty set has no elements, special one element sets that functions map elements of one set to another. They can map two elements to one, but not one element to two.
* Because of bottom, the Haskell category of types and functions is referred to as **Hask** rather than **Set**, though progmatically we ignore non-terminating functions and bottom and treat **Hask** as a **Set**.
* Mathematical models of programs:
  * __Operational semantics__ describes mechanisms of program execution; a formalised ideal interpreter. Very hard to prove things using operational semantics; you have to "run it" through the idealised interpreter. Also mostly only used with simplified academic languages, not real life programming behemoths.
  * __Denotational semantics__ every programming construct is given a its mathematical interpretation. To prove a property of a program, you prove a mathematical theorem. Allows formal proofs of correctness. e.g. functions and algorithms in Haskell standard library come with proofs of correctness.
* Haskell type corresponding to an empty set: `Void` a type not inhabited by any values.
* You can declare a function that takes `Void` but can never call it.
```Haskell
absurd :: Void -> a
```
* Haskell type corresponding to a singleton set; `()` or in C++ `void`
```Haskell
f44 :: () -> Integer
f44 () = 44
```
* Can think of `f44` as a different representation of the number `44`. Example of replacing explicit mention of the elements of a set by talking instead about functions (arrows):

> Functions from unit to any type A are in one-to-one correspondence with the elements of that set A

* Function that have unit return type, discards its argument:
```Haskell
fInt :: Integer -> ()
fInt _ = ()
```
In fact is parametrically polymorphic as:
```Haskell
unit :: a -> ()
unit _ = ()
```


