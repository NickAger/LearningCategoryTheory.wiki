Objects in a category are defined by their relationship to other objects ; their morphisms.

## Initial Object

> If you think of morphisms as arrows, then it’s possible that there is an overall net flow of arrows from one end of the category to another. This is true in ordered categories, for instance in partial orders. We could generalize that notion of object precedence by saying that object a is “more initial” than object b if there is an arrow (a morphism) going from a to b. We would then define the initial object as one that has arrows going to all other objects. Obviously there is no guarantee that such an object exists, and that’s okay
> The **initial object*g is the object that has one and only one morphism going to any object in the category.

In the category of sets and functions, the initial object is the empty set:

```haskell
absurd :: Void -> a
```

## Terminal Object
object a is “more terminal” than object b if there is a morphism going from b to a

> **The** terminal object is the object with one and only one morphism coming to it from any object in the category

In the category of sets the terminal object is a singleton corresponding to the unit type in Haskell:

```haskell
unit :: a -> ()
unit _ = ()
```

It is unique.

## Duality
Difference between the initial object and the terminal object was the direction of the arrows.

> For any category C we can define the opposite category C<sup>op</sup> just by reversing all the arrows. The opposite category automatically satisfies all the requirements of a category, as long as we simultaneously redefine composition.

The terminal object is the initial object in the opposite category.

## Isomorphisms
> Mathematically it means that there is a mapping from object a to object b, and there is a mapping from object b back to object a, and they are the inverse of each other. In category theory we replace mappings with morphisms.

> An isomorphism is an invertible morphism; or a pair of morphisms, one being the inverse of the other.

> Morphism g is the inverse of morphism f if their composition is the identity morphism. These are actually two equations because there are two ways of composing two morphisms:


      f . g = id
      g . f = id

## Products

Given any type `c` with two projections `p` and `q` (eg `fst`, `snd`), there is a unique `m` from `c` to the cartesian product `(a, b)` that factorizes them. In fact, it just combines `p` and `q` into a pair.

```haskell
      m :: c -> (a, b)
      m x = (p x, q x)
```

## Coproduct

Sum type
