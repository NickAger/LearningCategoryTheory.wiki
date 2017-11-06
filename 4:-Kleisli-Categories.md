## Writer Category

> The idea of embellishing the return types of a bunch of functions in order to piggyback some additional functionality turns out to be very fruitful.

> The starting point is our regular category of types and functions. We’ll leave the types as objects, but redefine our morphisms to be the embellished functions.

> The important point is that this morphism is still considered an arrow between the objects int and bool, even though the embellished function returns a pair

> We’ll declare the composition as a funny infix operator, sometimes called the “fish”:

```Haskell
      (>=>) :: (a -> Writer b) -> (b -> Writer c) -> (a -> Writer c)
```

This category is known as a Kleisli category. Kleisli categories have objects as the types of the underlying programming language; morphisms from type A to type B are functions from A to toe driven fromB using the particular embellishment. Each Kleisli category fringes its won way of imposing such morphisms.

Over Sets which modelled programming languages types and functions as objects and morphisms in the category respectively we have extended the model in Kleisli categories so that functions do more than just passing the output of one function to the input of another. We have one more degree of freedom to play with; the composition iteself.