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

> A **product** of two objects `a` and `b` is the object `c` equipped with two projections such that for any other object `c'` equipped with two projections there is a unique morphism `m` from `c'` to `c` that factorizes those projections.

OR more explicitly
> A product of objects `a` and `b` is the object `c` equipped with morphisms `p :: c -> a` and `q :: c -> b` exist, such that for any other object `c'` (with morphisms `p' :: c' -> a` and `q' :: c' -> b`), there exists a morphism `m :: c' -> c` such that `p' = p . m` and `q' = q . m`.

Given any type `c` with two projections `p` and `q` (eg `fst`, `snd`), there is a unique `m` from `c` to the cartesian product `(a, b)` that factorizes them. In fact, it just combines `p` and `q` into a pair.

```haskell
      m :: c -> (a, b)
      m x = (p x, q x)
```

## Coproduct

* Sum type
* Canonical implementation of the coproduct in Haskell is `Either`

> The ranking is also inverted: object `c` is “better” than object `c’` that is equipped with the injections `i’` and `j’` if there is a morphism `m` from `c` to `c’` that factorizes the injections:

```haskell
      i' = m . i
      j' = m . j
```

## Asymmetry

Understanding:

> Notice that while the empty set has a unique morphism to any set (the absurd function), it has no morphisms coming back. The singleton set has a unique morphism coming to it from any set, but it also has outgoing morphisms to every set (except for the empty one). As we’ve seen before, these outgoing morphisms from the terminal object play a very important role of picking elements of other sets (the empty set has no elements, so there’s nothing to pick).

Refresh: In the category of sets and functions, the initial object is the empty set:

```haskell
absurd :: Void -> a
```

and the terminal object:

```haskell
unit :: a -> ()
unit _ = ()
```

why is it impossible to produce the opposite of `absurd`. Imagine that such a function existed:

```haskell
drusba :: a -> Void
```

then you could do:

```
GHCi> drusba (5 :: Int)
```

...thereby creating a value of type `Void`, which is impossible.

* See: https://stackoverflow.com/questions/38553622/inverse-of-the-absurd-function#38554657

#### Singleton set and outgoing morphisms
I initially didn't understand:
> The singleton set has a unique morphism coming to it from any set, but it also has **outgoing morphisms to every set** (except for the empty one)
Consider:
```haskell
f44 :: () -> Integer
f44 () = 44
```

> Notice that every function of unit is equivalent to picking a single element from the target type (here, picking the Integer 44). In fact you could think of f44 as a different representation for the number 44. This is an example of how we can replace explicit mention of elements of a set by talking about functions (arrows) instead. Functions from unit to any type A are in one-to-one correspondence with the elements of that set A


## Challenges

### 1. Show that the terminal object is unique up to unique isomorphism
1. Take two terminal objects `t1` and `t2`. 
2. Since `t1` is terminal there is a unique morphism `f` from `t2` into `t1`. There must also be a unique morphism `g` from `t1` into `t2`.
3. The composition `f∘g` must be a morphism from `t1` to `t1`. But `t1` is terminal so there can only be one morphism going from `t1` to `t1`. Since we are in a category, we know that there is an identity morphism from `t1` to `t1`, and since there is room for only one, that must be it. Therefore `f∘g` is equal to identity.
4. Similarly, `g∘f` must be equal to identity, because there can be only one morphism from `t2` back to `t2`. 
5. This proves that `f` and `g` must be the inverse of each other. Therefore any two terminal objects are isomorphic.
6. But only providing we stipulate **unique isomorphism**, that is terminal objects can only have one isomorphism between two terminal objects as the terminal object is defined as only having unique morphisms.

**Question:** Does that mean that if there is more than one terminal or initial objects they will or be isomorphic? OR does it mean that there are always a minimum of two terminal and two initial objects? What would be a real-world example?

### 2. What is the product of two objects in a poset?
* **poset** == partially ordered set
* I cheated: https://stackoverflow.com/questions/38673963/products-and-coproducts-in-posets

So, a product of two objects in a poset is actually the greatest object which is both smaller than both (also called the greatest lower bound). It is worth noting that in a total ordering, this corresponds to the function min(a, b), since every object must be relateable to any other object 

### 3. What is the coproduction of two objects in a poset?
Cheating again:
> The coproduct corresponds to the smallest object greater than or equal to both a and b

### 4. Implement `Either` in another language

Swift:
```swift
public enum Either<A, B> {
    case left(A)
    case right(B)
}

let x = Either<String, Int>.left("Message")
let y = Either<String, Int>.right(50)
```

### 5. Showing `Either` is better
Show that `Either` is a "better" coproduction than `int` equipped with two injections:

```swift
// Exercise 5: Show that Either is better coproduct than `int` equipped with the following two injections:
func i(n:Int) -> Int {
    return n
}

func j(b:Bool) -> Int {
    return b ? 0 : 1
}

func m(e: Either<Int,Bool>) -> Int {
    switch e {
    case .left(let a):
        return i(n:a)
    case .right(let b):
        return j(b:b)
    }
}

/*
 factorizer :: (a -> c) -> (b -> c) -> Either a b -> c
 factorizer i j (Left a)  = i a
 factorizer i j (Right b) = j b
 
 */
func factorizer<A,B,C>(i:((A)->C), j:((B)->C), e:Either<A,B>) -> C {
    switch e {
    case .left(let a):
        return i(a)
    case .right(let b):
        return j(b)
    }
}

factorizer(i: i, j: j, e: .left(5))
factorizer(i: i, j: j, e: .right(true))
```

As the definition states for a coproduction that object c is “better” than object c’ that is equipped with the injections i’ and j’ if there is a morphism m from c to c’ that factorizes the injections. 

We've shown that `func m` is such a morphism therefore `Either` is better than `Int`

### 6. Showing `Either` is better #2
See above
