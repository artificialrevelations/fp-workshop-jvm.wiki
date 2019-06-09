## What is Functional Programming

To answer this question, we need to start with reading a few quotes:

[Wikipedia](https://en.wikipedia.org/wiki/Functional_programming) says:
> In computer science, functional programming is a programming paradigm—a style of building the structure and elements of computer programs—that treats computation as the evaluation of mathematical functions and avoids changing-state and mutable data.

[Haskell wiki](https://wiki.haskell.org/Functional_programming) says:
> Functional programming is a style of programming which models computations as the evaluation of expressions. (...) Functional programming typically avoids using mutable state.

There are also [descriptions](https://opensource.com/article/17/4/introduction-functional-programming) full of feelings for the approach:
> Depending on whom you ask, functional programming (FP) is either an enlightened approach to programming that should be spread far and wide, or an overly academic approach to programming with few real-world benefits.

There are some very strict definitions, like the one given by [Alexandru Nedelcu](https://alexn.org/blog/2017/10/15/functional-programming.html)
> Functional Programming (FP) is programming with functions.

There are even comparisons with [art](https://www.business2community.com/brandviews/upwork/functional-programming-what-is-it-and-why-does-it-matter-02131733):
> Functional programming is the art of composing code with pure functions. It’s about eliminating side effects associated with changing data or state through the use of immutable data structures and constants while controlling the flow of data through functions.

However we may put it, there are few things that are often coming up in all of those definitions:

- functions
- lack of side effects
- no mutable state
- no global state
- no explicit flow of control

It was not explicitly stated in any of the mentioned definitions but I would also add:

- function composition
- referential transparency

It is a major characteristic of the paradigm. I even dare to say that "composition" is as crucial as the "function" itself for Functional Programming to exist.

To be really honest it looks like in Functional Programming there are many more things you shouldn't or can't do then in "normal" programming. Here I would like to quote John Hughes, in his famous publication [Why Functional Programming Matters](https://www.cs.kent.ac.uk/people/staff/dat/miranda/whyfp90.pdf) he got exactly to the point:

> Such a catalogue of “advantages” is all very well, but one must not be surprised if outsiders don’t take it too seriously. It says a lot about what functional programming isn’t (it has no assignment, no side effects, no flow of control) but not much about what it is. The functional programmer sounds rather like a medieval monk, denying himself the pleasures of life in the hope that it will make him virtuous. To those more interested in material benefits, these “advantages” are totally unconvincing.

All jokes aside, the power of the approach comes from creating small reusable pieces of code (functions) and then combining them to get something more complicated (composition). Denying one self the "imperative programming pleasures" just makes some things much easier (like reasoning, testing, code composition).

Let's dissect the particular elements of the definition.

### Functions

We all learned maths at one point in life so the concept of a function is not foreign to any of us.

*Function* is an association of each element of some set `X` called the *domain* of the function, to a single element of some set `Y` called the *codomain* of the function. Set `X` and `Y` can be the same set.

If the function is called `f` then this association can be denoted as `y = f(x)`. In more familiar words `x` is the argument (input) of the function, and `y` is the value (output) of the function.

In most cases we can even compare a function to a "black box" where something goes in and something comes out.

### Side Effects

Using the comparison with the "black box", everything that happens outside of the "box" is a side effect. Functions should have only one observable interaction with the outside world which is returning the value. Side effects can have different forms:

- modifying a non local variable (in OO if we treat "methods" as "functions" then modifying fields could be considered as a side effects)
- modifying a static variable or a static field
- modifying any mutable value that was passed by a reference (example could be list sorting that changes the given list)
- performing any I/O operation (reading or writing to files, sockets, connecting with databases etc.)
- calling any other function that has side effects.

The most popular side effect are probably logging statements:

```java
public Integer myFunction(final Integer a, final Integer b) {
    Log.d("A_SIDE_EFFECT", "a = " + a + ", b = " + b);
    return a / b;
}
```

The main issue with the function above is that we cannot guarantee the same effect on each consecutive run. One might argue that the function always logs the same message and performs the same division operation, but it's easy to forget about things that we do not see:

- logging might silently fail
- logging might add some additional information except the message (date, process id, ordering number, thread id, etc.)
- logging mechanism might change (instead of writing to a file it writes directly on the screen or to a socket)

Side effects create major problems with understanding and debugging code. Their mere existence requires the knowledge about the context in which the code was run, the history of execution before the code was run, thus order of execution matters a lot.

Most bugs in our daily work come from the side effects and our inability to understand the context and history of the execution of the the code we write.

The definition sounds nice and all but how to create a useful program if we cannot change the state, cannot mutate any data? It sounds very impractical if we cannot even do any side effects! How would we even do simple debugging if we cannot add a single lousy logging statement?

The simple answer is to minimise the number of side effects and move them to the edge of the system that we are designing (working with). If you will look at the prominent architectural patterns like all the MV* ones (MVC, MVP, MVVM) or more modern Ports and Adapter or even Clean Architecture, they all strive to move side effects (I/O, Database, UI handling etc) to the edge of the created system. This is the same thing we want to achieve.

### No mutable state

Mutable state is the core characteristic of programming we know nowadays. We are used to creating mutable objects and structures, this is how we are taught to program in school, university or any online course. This is a thing that goes through the decades, first as a necessity, later on as a optimization, now as a habit.

Mutable state is a problematic thing especially connected with side effects. Removing the possibility of mutation solves a lot of issues:

- with concurrency and multi-threading
- with keeping the knowledge about the history of the state changes
- with unintended behaviour (mostly caused by side effects)
- with incorrect or illegal state

If the data we are working with is immutable, we don't have to worry about it changing when passed by reference. This makes reasoning about the code much much easier.

### Composition

Writing functions allows structuring the code into small reusable pieces, it is also very important to have a reliable way of combining those pieces of code. A way that can be reasoned about.

Mathematics does not differ much from programming here as function composition is an operation that takes two functions `f` and `g` and returns a function `h` that for a value `x` gives results such as `h(x) = g(f(x))`. First the value of `f(x)` is calculated and it is fed to function `g`, the result of this operation is the result of `h`.

Composition as a tool is important due to properties it has:

- composing `f : A -> B` with `g: B -> C` results with `h: A -> C`
- associativity - composing `f . g . h` gives the same result as composing `f . (g . h)` or `(f . g) . h` (where `.` means composition)

This property of associativity is more and more important nowadays in multithreaded environments, where code is run on different cores in different threads or processes.

### Referential transparency

A function is called referentially transparent (or referentially opaque) if it can be replaced with its corresponding value (result) without changing the program's behavior.

Is the function `y = x + 1` referentially transparent?

```java
final Function1<Integer, Integer> function = x -> x + 1;
```

Yes, this function looks to be referentially transparent. In each place where `function(1)` is invoked we can put `2` and there won't be a change in the behaviour of the program.

Is this function referentially transparent?

```java
final Function1<Integer, Integer> function = x -> {
    Log.e("FUNCTION!", "value: " + x);
    return x + 1;
};
```

It doesn't look much different then the first one, but unfortunately swapping it for its result would change the behaviour of the program (we won't get the log created). Logs sound harmless but there might be some other part of the code that is expecting those logs to occur, we don't know especially in a sufficiently large appliaction.

## How does Functional Programming compare to Object Oriented Programming

There is a lot of controversy about what exactly Object Oriented Programming is. It is probably as vague and misinterpreted as functional programming is. Let's look again at a [wikipedia](https://en.wikipedia.org/wiki/Object-oriented_programming) article:

> Object-oriented programming (OOP) is a programming paradigm based on the concept of "objects", which may contain data, in the form of fields, often known as attributes; and code, in the form of procedures, often known as methods.

Other definitions state that the essential characteristics that Object Oriented Programming should have are:

- **Encapsulation** - each object hides its internal state and only it can modify that state, in most cases it is achieved by defining which fields the class (of the object) exposes or not. Please notice that I had to make us of the concept of a "class" to define it.
- **Inheritance** - in most Object Oriented programming languages *objects* are instances of *classes*, inheritance allows for a reuse of functionality (code reuse). Classes can "inherit" the behaviour from other classes.
- **Polymorphism** - or rather subtype polymorphism, is about narrowing (restricting) the range of types that some function or method can take as a parameter or return type. Types can be marked as a _subtype_ of a certain class or _supertype_ of a certain class.

Unfortunately Alan Key who coined the term said:
> Actually I made up the term "object-oriented", and I can tell you I did not have C++ in mind.

If he did not have _C++_ in mind, he did not have _Java_ or _C#_ in mind either. So [what](http://userpage.fu-berlin.de/~ram/pub/pub_jf47ht81Ht/doc_kay_oop_en) did he mean?

To answer this we would have to look at the first implementations of a programming language called Smalltalk. Everything there is an Object, and by saying everything I mean it, messages ("methods") are also Objects.

> I thought of objects being like biological cells and/or individual computers on a network, only able to communicate with messages (...) I wanted to get rid of data. (...)  I realized that the cell/whole-computer metaphor would get rid of data, and that "<-" would be just another message token

So no data per se, everything is an Object. What about polymorphism?

> The term "polymorphism" was imposed much later (I think by Peter Wegner) and it isn't quite valid, since it really comes from the nomenclature of functions, and I wanted quite a bit more than functions.

No subtyping? Darn, how about inheritance?

> I didn't like the way Simula I or Simula 67 did inheritance (though I thought Nygaard and Dahl were just tremendous thinkers and designers). So I decided to leave out inheritance as a built-in feature until I understood it better.

It was 1966 and Alan Kay was already wary of inheritance. It took us some time to get to the same conclusion!

Is Java an Object Oriented language? If we will use all of the above as a criteria then unfortunately not. What is it then? It's a procedural imperative language that is representative of what I like to call "Class Oriented Programming". 

In school people are taught that objects are only instances of certain classes but in truth they are just an abstract term that means a "thing". This "thing" does not have to represent a class.

How about Kotlin then? Although the syntax is much more concise then Java's it is still built on the same premise of classes and their instances.

Please be aware that such definition of the Object Oriented Programming is not mainstream and you were taught at school something much much different.

So how does Object Oriented Programming compare to Functional Programming? If we will use the definition presented by the author of the concept then they do have a lot in common.

A simple example might be how "if" statements (or rather expressions) are implemented in Smalltalk. An "if" statement needs a boolean value or an expression that resolves to a boolean. We usually represent a boolean as a type that has only two valid values: `True` and `False`.

As everything in Smalltalk is an Object then `True` and `False` are also objects. Both `True` and `False` do not have to be built-in types (or be a part of some built-in type) and there is no need to create any special language constructs like "if" statements to work with them.

Let's look how a simple number comparison looks in Smalltalk:

```Smalltalk
a < b
  ifTrue: [^'a is less than b']
  ifFalse: [^'a is greater than or equal to b']
```

This short piece of code, shows the beauty of the concept. There are two objects `a` and `b`. We are comparing them. The `<` is not a relational operator like in Java or Kotlin. It is a message, a message that is passed to the object `a`, and `b` is its argument.

The expression `a < b` returns a `True` or `False` object which in turn receives two messages `ifTrue` and `ifFalse`. Depending on which object it is then one of the "branches" will be picked.

Message handling for a `True` object:

```Smalltalk
ifTrue: t ifFalse: f
        ^t value
```

Message handling for a `False` object:

```Smalltalk
ifTrue: t ifFalse: f
        ^f value
```

We do not need any special statements to create conditional logic. We could easily get rid of `if-else` syntax and still create programmes.

So is OOP different then FP or not? OOP is about modelling the problem domain in terms of objects and messages, FP is about modelling the problem domain in terms of functions and composition. You can see the same approach of building larger things from smaller elements.

## Imperative vs Declarative style of programming

You could say that imperative vs declarative style of programming is like "how" vs "what" style of programming.

Imperative style means describing each step of the computation and how the state of the machine should be changed. Declarative style only involves specifying the required results without going into detail how to achieve them.

There is a really nice example by [Mario Fusco](https://twitter.com/mariofusco/status/571999216039542784) that shows the difference.

Imperative:

```java
final List<String> errors = new ArrayList<>();
int errorCount = 0;
final File file = new File("foo.txt");
String line = file.readLine();
while (errorCount < 40 && line != null) {
    if (line.startsWith("ERROR") {
        errors.add(line);
        errorCount++;
    }
    line = file.readLine();
}
```

Declarative:

```java
final List<String> errors =
    Files.lines(Paths.get("foo.txt"))
        .filter(line -> line.startsWith("ERROR"))
        .limit(40)
        .collect(toList());
```

The difference is clearly visible. Declarative style helps us separate all the concerns of the code into nice clearly visible elements.

## Defining a function

Function is an association of each element of some set `X` called the domain of the function, to a single element of some set `Y` called the codomain of the function. Set `X` and `Y` can be the same set. If the function is called `f` then this association can be denoted as `y = f(x)`. In more familiar words `x` is the argument (input) of the function, and `y` is the value (output) of the function.

Let's look at an such example association:

|   X   |   Y   |
| :---: | :---: |
|   1   |   2   |
|   2   |   3   |
|   3   |   4   |
|   4   |   5   |

We quickly learn that we can write it as `y = x + 1`.

**Exercise** Go to Part 1 Exercise 1 and follow the instructions there.

The example above is simple, both the domain and codomain of the function is the same set. Representing it in any programming language should be a breeze. What happens if the domain and codomain of the function are different? Everything gets even more tricky if a generic function definition is needed, one that does not need to define the types of its argument or result beforehand. Is repeating the definition of a function for all combination of types the only way to go?

**Exercise** Go to Part 1 Exercise 2 and follow the instructions there.

We know have the definition of a one argument function

## What is partial application

## What are Pure and Impure functions

A very nice definition of a pure function can be found on [wikipedia](https://en.wikipedia.org/wiki/Pure_function):
> In computer programming, a pure function is a function that has the following properties:[1][2]
>
> 1) Its return value is the same for the same arguments (no variation with local static variables,
> non-local variables, mutable reference arguments or input streams from I/O devices).
>
> 2) Its evaluation has no side effects (no mutation of local static variables, non-local variables,
> mutable reference arguments or I/O streams).

Is this function pure?

```java
final Function1<Integer, Integer> function = x -> {
    Log.e("FUNCTION!", "value: " + x);
    return x + 1;
};
```