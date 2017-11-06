## Product Types

The unit type `()` is the unit of the product the same way `1` is the unit of multiplication. Pariing a value of some type `a` with a unit doesn't add any information:

```haskell
(a,())
```

is isomorphic to `a`:

```haskell
rho :: (a, ()) -> a
rho (x, ()) = x

rho_inv :: a -> (a, ())
rho_inv x = (x, ())
```

## Sum Types
In terms of types, we have `Either` as the monodical operator and `Void`, the uninhabited type, as its neutral element. You can think of `Either` as plus and `Void` as zero. Adding `Void` to a sum type doesn't change its content. For instance:

```haskell
Either a Void
```

is isomorphic to `a`. That's because there is no way to construct a `Right` version of this type -- there isbn't a value of the type `Void`. The only inhabitants of `Either a Void` are constructed using the `Left` constructors and they simply encapsulate a value of type `a`. So symbolically, `a + 0 = a`.

## Challenges

### 1. Show the isomorphism between `Maybe a` and `Either () a`

```haskell
-- Show the isomorphism between Maybe a and Either () a
module Exercise1 where

maybeToEither :: Maybe a -> Either () a
maybeToEither Nothing = Left ()
maybeToEither (Just a) = Right a

eitherToMaybe :: Either () a -> Maybe a 
eitherToMaybe (Left ()) = Nothing
eitherToMaybe (Right a) = Just a
```

### 2. Sum types using interface inheritance
Implement the following as an OO style interface:

```haskell
data Shape = Circle Float | Rect Float Float

area :: Shape -> Float
area (Circle r) = pi * r * r
area (Rect d h) = d * h
```

In Swift:

```swift
protocol Shape {
    func area() -> Float
}

struct Circle : Shape {
    let radius: Float
    
    func area() -> Float {
        return Float.pi * radius * radius
    }
}

struct Rect : Shape {
    let d: Float
    let h: Float
    
    func area() -> Float {
        return d * h
    }
}
```

### 3. Adding `circ` to calculate the circumference 

```swift
// Exercise 3

protocol Shape {
    func area() -> Float
    func circ() -> Float
}

struct Circle : Shape {
    let radius: Float
    
    func area() -> Float {
        return Float.pi * radius * radius
    }
    
    func circ() -> Float {
        return 2 * Float.pi * radius
    }
}

struct Rect : Shape {
    let d: Float
    let h: Float
    
    func area() -> Float {
        return d * h
    }
    
    func circ() -> Float {
        return 2 * (d + h)
    }
}
```

### 4. Adding a new shape `Square`

Firstly in haskell:

```haskell
data Shape = Circle Float | Rect Float Float | Square Float

area :: Shape -> Float
area (Circle r) = pi * r * r
area (Rect d h) = d * h
area (Square l) = l * l

circ :: Shape -> Float
circ (Circle r) = 2.0 * pi * r
circ (Rect d h) = 2.0 * (d + h)
circ (Square l) = 4 * l
```

In Swift:

```swift
protocol Shape {
    func area() -> Float
    func circ() -> Float
}

struct Circle : Shape {
    let radius: Float
    
    func area() -> Float {
        return Float.pi * radius * radius
    }
    
    func circ() -> Float {
        return 2 * Float.pi * radius
    }
}

struct Rect : Shape {
    let d: Float
    let h: Float
    
    func area() -> Float {
        return d * h
    }
    
    func circ() -> Float {
        return 2 * (d + h)
    }
}

struct Square : Shape {
    let l: Float
    
    func area() -> Float {
        return l * l
    }
    
    func circ() -> Float {
        return 4 * l
    }
}
```

### 5. Show that `a + a = 2 * a` for types
up to isomorphism:

using the translation table:
```haskell
Either a a = (Bool, a)
```

writing the isomorphisms:

```haskell
module Exercise5 where
  
eitherToPair :: Either a a -> (Bool, a)
eitherToPair (Left x) = (False, x)
eitherToPair (Right x) = (True, x)

pairToEither :: (Bool, a) -> Either a a
pairToEither (False, x) = Left x
pairToEither (True, x) = Right x
```

