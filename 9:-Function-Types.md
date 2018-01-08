

## Revision
### 2.3 **Set**
> 
>  There is a category of sets [types ~ sets eg set of integers], which is called **Set**, .... In **Set**, objects are sets and morphisms (arrows) are functions. 

### 5.5 Product
> A **product** of two objects a and b is the object c equipped with two projections such that for any other object c’ equipped with two projections there is a unique morphism m from c’ to c that factorizes those projections.

### 5.6 Coproduct
> A coproduct of two objects a and b is the object c equipped with two injections such that for any other object c’ equipped with two injections there is a unique morphism m from c to c’ that factorizes those injections.

## Content
### Hom-Set
> A function type a->b is a set of morphisms between objects a and b. A set of morphisms between two objects in any category is called a **hom-set**. It just so happens that in the category _Set_ every **hom-set** is itself an object in the same category because it is, after all, a set.
>
> The same is not true of other categories where **hom-sets** are external to a category. They are even called **external hom-sets**.

### Function objects vs Morphisms
Functions are morphisms, and function types are objects.

### Cartesian Closed Categories
A cartesian closed category must contain:
1. The terminal object,
2. A product of any pair of objects, and
3. An exponential for any pair of objects.

Cartesian closed categories provide models for the simply typed lambda calculus, which forms the basis of all typed programming languages.