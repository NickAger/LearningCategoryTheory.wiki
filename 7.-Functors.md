Given two categories, `C` and `D`, a functor `F` maps objects in `C` to objects in `D` — it’s a function on objects. If `a` is an object in `C`, we’ll write its image in `D` as `F a` (no parentheses). A functor also maps morphisms — it’s a function on morphisms. But it doesn’t map morphisms willy-nilly — it preserves connections. So if a morphism `f` in `C` connects object `a` to object `b`:

```Haskell
f :: a -> b
```

the image of `f` in D `F f` will connect the image of `a` to the image of `b`:

```Haskell
F f :: F a -> F b
```

Also compositions are mapped, so:

```haskell
h = g . f
```

becomes:

```haskell
F b = F g . F f
```

and identity morphisms in `C` are mapped to identity morphisms inn `D`:

F id<sub>a</sub> = id<sub>F a</sub>

Functors must preserve the structure of a category; it may smash objects together, it may glue multiple morphisms into one, but it may never break things apart.

#### Miscellaneous 
* A functor from the singleton category to any other category simply selects an object in that category??
* The maximally collapsing functor is called the constant functor &Delta;<sub>c</sub>. It amps every morphism in the source category to one selected object `c` in the target category. It also maps every morphism in the source category to the identity morphism _id<sub>c</sub>_

## Functors in Programming
Functors that map the category of types and functors into itself are called _endofunctors_

### Maybe Functor

```haskell
data Maybe a = Nothing | Just a
```

Note: `Maybe` itself is not a type; its a _type constructor_. You have to give it a type argument like `Int` or `Bool` in order to turn it into a type. `Maybe` without any argument represents a function on types.

### fmap
Can think of `fmap` in two ways:

```haskell
fmap :: (a -> b) -> Maybe a -> Maybe b
```

or when partially applied (i.e. don't give it a `Maybe a`):

```haskell
fmap :: (a -> b) -> (Maybe a -> Maybe b)
``` 

in this context we are lifting the function `a -> b` into a function that acts on `Maybe` values. i.e. `a -> b` becomes `Maybe a -> Maybe b`

### Typeclasses

```
class Functor f where
   fmap :: (a -> b) -> f a -> f b
```
Note thar here `f` represents a type constructor as it is acting on other types in this case `f a` and `f b` e.g. `Maybe`

### Reader functor

```haskell
instance Functor ((->) r) where
   fmap f g = f . g
```
Just function composition which are be simplified:

```haskell
fmap f g = f . g
fmap f g = (.) f g
fmap = (.)
```

so:

```haskell
instance Functor ((->) r) where
   fmap = (.)
```

## Functor composition; Functors as morphisms

Functors compose; the composition of two functors is a functor whose `fmap` is the composition of the corresponding `fmap`s. Functors are also associative. And there is also a trivial identity functor in every category: it maps every object to itself, and every morphism to itself. 

> So functors have all the same properties as morphisms in some category. But what category would that be? It would have to be a category in which objects are categories and morphisms are functors. It’s a category of categories. But a category of all categories would have to include itself, and we would get into the same kinds of paradoxes that made the set of all sets impossible. There is, however, a category of all small categories called **Cat** (which is big, so it can’t be a member of itself). A small category is one in which objects form a set, as opposed to something larger than a set. Mind you, in category theory, even an infinite uncountable set is considered “small.”

In summary, Functors are morphisms in the category of small categories - **Cat**

## Challenges

### 1. Turn the Maybe type constructor into a functor

By defining:
```haskell
fmap _ _ = Nothing
````

Hint: Check the functor laws.

#### Functor laws
1. If we map the id function over a functor, the functor that we get back should be the same as the original functor:
```haskell
fmap id = id
```
2. Composing two functions and then mapping the resulting function over a functor should be the same as first mapping one function over the functor and then mapping the other one:
```haskell
fmap (f . g) = fmap f . fmap g
``` 
or 
```haskell
fmap (f . g) F = fmap f (fmap g F)
```

Assuming the above definition for fmap i.e.:

```haskell
instance Functor Maybe where  
    fmap _ _ = Nothing  
```

Then we'd get

```bash
ghci> fmap id Nothing  
Nothing                 -- OK
ghci> fmap id (Just 3)  
Nothing                 -- fail law #1
ghci> id (Just 3)  
Just 3  
```


TODO use equalation reasoning to show its not a valid implementation. 