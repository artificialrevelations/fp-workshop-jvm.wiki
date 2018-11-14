# What is Functional Programming?

People often say that there doesn't exist a good definition of Object Oriented Programming, but to be really honest there is a vast number of Functional Programming definitions as well. Let's start with a few quotes.

[Wikipedia](https://en.wikipedia.org/wiki/Functional_programming) says:
> In computer science, functional programming is a programming paradigm—a style of building the structure and elements of computer programs—that treats computation as the evaluation of mathematical functions and avoids changing-state and mutable data.

My all time favourite [Haskell wiki](https://wiki.haskell.org/Functional_programming) says:
> Functional programming is a style of programming which models computations as the evaluation of expressions. (...) Functional programming typically avoids using mutable state.

There are also [descriptions](https://opensource.com/article/17/4/introduction-functional-programming) full of feelings for the approach:
> Depending on whom you ask, functional programming (FP) is either an enlightened approach to programming that should be spread far and wide, or an overly academic approach to programming with few real-world benefits.

There are some very strict definitions, like the one given by [Alexandru Nedelcu](https://alexn.org/blog/2017/10/15/functional-programming.html)
> Functional Programming (FP) is programming with functions.

There are even comparisons with [art](https://www.business2community.com/brandviews/upwork/functional-programming-what-is-it-and-why-does-it-matter-02131733):
> Functional programming is the art of composing code with pure functions. It’s about eliminating side effects associated with changing data or state through the use of immutable data structures and constants while controlling the flow of data through functions.

However we may put it, there are few things that are often coming up in all of those definitions:
- functions
- no side effects
- no mutable state

It was not explicitly stated in the definitions above but I would also add **types** and **function composition** to the above list.

The definition sounds nice and all but how to create a useful program if we cannot change the state, cannot mutate any data. It sounds very impractical if we cannot even do any side effects, how would you even do debugging if we cannot add even a single lousy logging statement?

```java
public Integer myFunction(final Integer a, final Integer b) {
    Log.d("FP_IS_NOT_USEFULL", "a = " + a + ", b = " + b);
    return a / b;
}
```

We will try to answer this question in this workshop.

# How does Functional Programming compare to Procedural Programming?

Functional Programming is a special kind of Procedural Programming. In Procedural Programming the most distinct feature is the existence of a procedure call. Through the years and different programming languages procedures were called differently: _routines_, _subroutines_, _functions_ etc. but in essence they are just containing a list of steps that the program should take.

```vb
Sub computeArea(ByVal length As Double, ByVal width As Double)
    ' Declare local variable.
    Dim area As Double
    If length = 0 Or width = 0 Then
        ' If either argument = 0 then exit Sub immediately.
        Exit Sub
    End If
    ' Calculate area of rectangle.
    area = length * width
    ' Print area to Immediate window.
    Debug.WriteLine(area)
End Sub
```

# How does Functional Programming compare to Object Oriented Programming?

There is a great controversy about what exactly is Object Oriented Programming. If we will look again into wikipedia:

> Object-oriented programming (OOP) is a programming paradigm based on the concept of "objects", which may contain data, in the form of fields, often known as attributes; and code, in the form of procedures, often known as methods.

Other definitions consist the essential characteristics that OOP should have:
- Encapsulation - each object hides its internal state and only it can modify that state, in most cases it is achieved by defining which fields the class (of the object) exposes or not.
- Inheritance - in most OO programming languages objects are instances of classes, inheritance allows for a reuse of functionality (code reuse). Classes can "inherit" the behaviour from other classes.
- Polymorphism - or rather subtype polymorphism, is about narrowing (restricting) the range of types that some function or method can take as a parameter or return type. Types can be marked as a _subtype_ of a certain class or _supertype_ of a certain class.

Unfortunately Alan Key who coined the term said:
> Actually I made up the term "object-oriented", and I can tell you I did not have C++ in mind.

If he did not have _C++_ in mind, he did not have _Java_ or _C#_ either. So what did he mean?



# What is Imperative style of programming?
# What is Declarative style of programming?
# What is a function? Or maybe what is it not?
# What is referential transparency?
# What are Pure and Impure functions?
# What are intentional and non intentional side effects?
# What is a Total and a Partial function?
# What is currying and partial application?
