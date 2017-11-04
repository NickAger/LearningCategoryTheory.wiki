Chapter 3: Categories Great and Small

Categories come in all shapes and sizes as follows.

 ## No Objects
zero objects and consequently zero morphisms. It makes an appearance in the category or all categories.

## Simple Graphs
Every time you add a new arrow. You have to consider its composition with any other arrows. Called a __free category__ - completing a given structure with a minimum number of items to satisfy its laws.

## Orders
Completely different. A category where a morphism is a relation between objects; <= A set with a relation like this is called a __preorder__ => preorder is a category. __partial order__ a <= b & b <=a then a ==b. __total order__ or __linear order__ that any two objects are in relation with each other

> A set of morphisms from object a to object b in a category C is called a hom-set and is written as C(a, b) (or, sometimes, HomC(a, b))

## Monoid as Set
Difference between

‘’’Haskell
mappend = (++)
‘’’
And

‘’’Haskell
mappend s1 s2 = (++) s1 s2
‘’’

The first translated into equality of morphisms in category of **Hask**

The later is called __extensional__ equality - for any two input strings the outputs of ‘mappend’ and ‘(++)’ are the same - also called point-wise equality.

## Monoid as Category
Traditional definition of a Monoid:

‘’’haskell
class Monoid m where
          mempty  :: m
          mappend :: m -> m -> m
‘’’

However ‘mappend’ can also be through of as

‘’’haskell
mappend :: m -> (m -> m)
‘’’
Then 
‘’’haskell
adder :: Int -> (Int -> Int)
adder n = (n+)

addFive = adder 5
addSeven = adder 7

addTwelve = addFive . addSeven

addIdentity = adder 0
‘’’

For any number there is a function of adding __n__

Can think of ‘mappend :: m -> (m -> m)’ mapping an element of a Monoid set to a function acting on that set.

Monoid is a single object category.

Question: does every categorical Monoid - a one-object category - define a unique set-with-binary-operator monoid?

Answer: we can always extract a set from a single-object category. This set is the set of morphisms eg the adders. 

> we can always recover a set monoid from a category monoid. For all intents and purposes they are one and the same.

> A lot of interesting phenomena in category theory have their root in the fact that elements of a hom-set can be seen both as morphisms, which follow the rules of composition, and as points in a set. Here, composition of morphisms in M translates into monoidal product in the set M(m, m).
