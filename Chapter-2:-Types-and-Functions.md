* What are types? Simplest intuition they are sets of values e.g. `Bool` a set of `True` and `False`; `Char` a set of all unicode characters.
* Sets can be finite or infinite. `String` is infinite. `Integer` in Haskell is infinite.
* There is a category of sets called **Set**
* In the **Set** category objects are sets and morphisms (arrows) are functions.
* **Set** is a special category we can peek inside objects to determine e.g. empty set has no elements, special one element sets that functions map elements of one set to another. They can map two elements to one, but not one element to two.
* Because of bottom, the Haskell category of types and functions is referred to as **Hask** rather than **Set**, though progmatically we ignore non-terminating functions and bottom and treat **Hask** as a **Set**.
