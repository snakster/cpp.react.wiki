* [Motivation](#motivation)
* [Tutorials](#tutorials)
  - [Hello World](#hello-world)
  - [Reacting to value changes](#reacting-to-value-changes)
  - [Creating complex signals](#creating-complex-signals)
  - [Changing multiple inputs](#changing-multiple-inputs)
* [Details](#details)

# Motivation
Signals automatically handle change propagation between dependent values.
To understand what this means, let's look at a motivating example.

A class `Shape` with two dimensions `Width` and `Height` that can be changed imperatively:
``` C++
class Shape
{
public:
    int Width  = 0;
    int Height = 0;
};
```
We want to get its size (`width * height`).

#### Solution 1 - A simple function
A member function is added to `Shape` to calculate its size:
``` C++
int Size() const { return Width * Height; }
```
This gets the job done, but whenever `Size()` is called, the calculation is repeated, even if the the shape's dimensions did not change after the previous call.
With this simple example that's fine, but let's assume calculating size is an expensive operation.
We rather want to re-calculate it once after width or height have been changed, save the result, and return it in `Size()`.

#### Solution 2 - Manually triggered updates
Here's an implementation that does just that:
``` C++
class Shape
{
public:
    int Width() const   { return width_; }
    int Height() const  { return height_; }
    int Size() const    { return size_; }

    void SetWidth(int v)
    {
        if (width_ == v) return;
        width_ = v;
        updateSize(); 
    }
    
    void SetHeight(int v)
    {
        if (height_ == v) return;
        height_ = v;
        updateSize();
    }

private:
    // If we forget to call this, size_ != width_ * height_
    void updateSize()   { size_ = width_ * height_; }

    int width_  = 0;
    int height_ = 0;
    int size_   = 0;
};
```
``` C++
Shape myShape;

// Set dimensions
myShape.SetWidth(20);
myShape.SetHeight(20);

// Get size
auto curSize = myShape.Size();
```
This adds quite a bit of boilerplate code and as usual when having to do things manually, we can make mistakes.

What if more dependent attributes are to be added? Using the current approach, updates are manually triggered from the dependencies.
This requires changing all dependencies when adding a new dependent values, which gets increasingly complex.
More importantly, it's not an option, if the dependent values are not known yet or could be added and removed dynamically.
To support this, we can use callbacks.

#### Solution 3 - Callbacks

Here are a few additions that allow external clients to register callback functions for size changes:
``` C++
#include <vector>

class Shape
{
public:
    // ...

    // Added an additional function to API of the class
    template <typename F>
    void AddSizeChangeCallback(F&& f)
    {
        sizeCallbacks_.push_back(std::forward<F>(f));
    }

private:
    // ...

    void updateSize()
    {
        auto oldSize = size_;
        size_ = width_ * height_;
     
        // Invoke callbacks manually
        if (oldSize != size_)
            for (const auto& f : sizeCallbacks_)
                f(size_);
    }

    std::vector<std::function<void(int)>> sizeCallbacks_;
};
```
``` C++
Shape myShape;

// Callback on change
myShape.AddSizeChangeCallback([] (int newSize) {
    redraw();
});
```
The code got even more complex.
Instead of implementing the callback mechanism ourselves, we can use external libraries for that, for example `boost::signals2`, which handles storage and batch invocation of callbacks; but overall, it has no impact on the design.

In summary, the main issues with the solution so far are error-proneness, boilerplate code, complexity and API pollution.
The source of these issues is the fact that change propagation must be handled by hand.

#### Solution 4 - `react::Signal`

This implementation solves all of the above mentioned problems:
``` C++
#include "react/Domain.h"
#include "react/Signal.h"
#include "react/Observer.h"

using namespace react;

REACTIVE_DOMAIN(D);

class Shape : public ReactiveObject<D>
{
public:
    VarSignalT<int> Width   = MakeVar(0);
    VarSignalT<int> Height  = MakeVar(0);
    SignalT<int>    Size    = Width * Height;
};
```
``` C++
Shape myShape;

// Set dimensions
myShape.Width <<= 20;
myShape.Height <<= 20;

// Get size
auto curSize = myShape.Size(); // Or more verbose: myShape.Size.Value()
```

`Size` now behaves like a pure function of `Width` and `Height` similar to Solution 1.
But behind the scenes, it still does everything it does in Solution 2, i.e. only re-calculate size when width or height have changed.

Every reactive value automatically supports registration of callbacks (they are called observers here):
``` C++
// Callback on change
myShape.Size.Observe([] (int newSize) {
    redraw();
});

// Those work, too
myShape.Width.Observe([] (int newWidth) { ... });
myShape.Height.Observe([] (int newHeight) { ... });
```

# Tutorials

For each of the following tutorials, these two header files have to be included:
``` C++
#include "react/Domain.h"
#include "react/Signal.h"
```

`Signal.h` defines the signal functionality and `Domain.h` allows to define a new reactive domain.
Purpose of the latter is explained later; for now, it suffices to know is that each reactive type (and that includes signals) is tagged with a domain.

A domain named `D` is defined like this:
``` C++
REACTIVE_DOMAIN(D);
```
You are free to pick a different name and define multiple domains, but reactives of different domains can not be combined.

## Hello World

We start by creating a `VarSignal` that holds the string "Hello World":
``` C++
#include <string>

using std::string;

D::VarSignalT<string> myString = D::MakeVar(string("Hello world"));
```
`D::VarSignalT<S>` and `D::MakeVar(...)` are aliases for `VarSignal<D,S>` and `MakeVar<D>(...)`.
Putting the domain name in front is arguably easier to read.

But the example is not very reactive so far, so let's make it more interesting.
We define a `VarSignal` for each word and create a signal that concatenates them:
``` C++
// The concat function
string concatFunc(const string& first, const string& second) {
    return first + string(" ") + second;
};
```
``` C++
// The two words
D::VarSignalT<string>   firstWord  = D::MakeVar(string("Change"));
D::VarSignalT<string>   secondWord = D::MakeVar(string("me!"));

// A signal that concats both words
D::SignalT<string>      bothWords  = MakeSignal(concatFunc, firstWord, secondWord);
```
``` C++
#include <iostream>

std::cout  << bothWords.Value() << std::endl; // output: "Change me!"
firstWord  <<= string("Hello");
std::cout  << bothWords.Value() << std::endl; // output: "Hello me!"
secondWord <<= string("World");
std::cout  << bothWords.Value() << std::endl; // output: "Hello World"
```

Would this work, too?
``` C++
bothWords <<= "Hello World?"; // No it wouldn't. Only VarSignals use imperative input.
```
Think of a `VarSignal` as an actual variable that is modified imperatively, but of `Signal` as the return value of a function.
The only way to change that return value is by changing the arguments of the function.
`MakeSignal` takes this function as its first argument.
The remaining arguments are other signals (i.e. of type `VarSignal`or `Signal`), whose values are used as arguments to the given function.
The value type of the created signal matches the return type of the function.

In this concrete example, the value of `bothWords` is internally set by calling `concatFunc(firstWord.Value(), secondWord.Value())`.
This happens to set the initial value. and when `firstWord` or `secondWord` have been changed.

`MakeSignal(concatFunc, firstWord, secondWord)` looks natural, but if we directly pass a lambda, it gets clunky:
``` C++
MakeSignal([] (const string& first, const string& second) {
    return first + string(" ") + second;
}, firstWord, secondWord);
```

Here's an alternative syntax, using overloaded comma and `->*` operators:
``` C++
auto bothWords = (firstWord, secondWord) ->*
    [] (const string& first, const string& second) {
        return first + string(" ") + second;
    };
```
Here, `auto` is used under the assumption the context allows for it.
On the left hand side of the `->*` operator are the signals that provide their values as arguments to function on the right hand side.

This can be made even more concise, because the body of `concatFunc` consists of operators only:
``` C++
D::SignalT<string> bothWords = firstWord + string(" ") + secondWord;
```
The definition of `bothWords` now essentially is the body of the function used to calculate it.
This example will be revisited in the details section to explain what exactly is going on to make this work.

## Reacting to value changes

Here's a signal that computes the absolute value of an integer:
``` C++
D::VarSignalT<int> x    = D::MakeVar(1);
D::SignalT<int>    xAbs = x ->* [] (int x) { return std::abs(x); };
// Note: There exist several overloads for std::abs().
// Otherwise, `x ->* &std::abs` would have worked, too.
```
We want to print out the current value of `xAbs` after every change.
`xAbs.Value()` allows to get the current value at any time, but constantly polling that is not feasible.
Technically, we could add the output during the computation itself:
``` C++
D::SignalT<int> xAbs = x ->* [] (int x) {
    auto result = std::abs(x);
    // Note: Don't actually do this, it's wrong.
    std::cout << "xAbs changed to " << result << std::endl;
    return result;
};
```
This is problematic, because now the function to compute `xAbs` is no longer a pure function.
In general, a function used to calculate a signal value should do only that; it should not cause side effects or depend on values other than its arguments.
This makes it easier to reason about the program behavior, and more importantly, you can allow the internal propagation engine to parallelize updates without having to worry about data races.

That being said, we do need to print out the value _somewhere_, just not in the function that computes it.
Instead, we create an observer of `xAbs`:
``` C++
xAbs.Observe([] (int newValue) {
    std::cout << "xAbs changed to " << newValue << std::endl;
});
```
The passed callback function is called when the value of the observed signal changes.
Observers are meant to cause side effects. They don't return any value, so it's in fact all they can do.

By default, the lifetime of an observer is attached to its observed subject (that's `sum` in this case).
It's also possible to detach observers manually, but this topic is covered in the Observers guide.

Here's an output sample:
``` C++
            // initially x is 1
x <<=  2;   // output: xAbs changed to 2
x <<= -3;   // output: xAbs changed to 3
x <<=  3;   // no output, xAbs is still 3
```

## Creating complex signals
For two operands `a` and `b`, we want to compute sum, difference and product, get the respective expression as a string, put it into a pair together with the result and put those into a vector.

First, we set up some definitions:
``` C++
#include <functional>
#include <utility>
#include <string>
#include <vector>

using std::string;
using std::vector;

using PairT = std::pair<string,int>;

string makeExprStr(int a, int b, const char* op)
{
    return std::to_string(a) + string(op) + std::to_string(b);
}
```

From here on, we will explore multiple possible implemenations.

#### Version 1
In the first implemenation, we successively define intermediate signals:

``` C++
// Input operands
D::VarSignalT<int> a = D::MakeVar(1);
D::VarSignalT<int> b = D::MakeVar(2);

// Calculations
D::SignalT<int> sum  = a + b;
D::SignalT<int> diff = a - b;
D::SignalT<int> prod = a * b;

// Stringified expressions
D::SignalT<string> sumExpr =
    (a,b) ->* std::bind(
        makeExprStr, std::placeholders::_1, std::placeholders::_2, "+");

D::SignalT<string> diffExpr =
    (a,b) ->* std::bind(
        makeExprStr, std::placeholders::_1, std::placeholders::_2, "-");

D::SignalT<string> prodExpr =
    (a,b) ->* std::bind(
        makeExprStr, std::placeholders::_1, std::placeholders::_2, "*");

// Helper function
PairT makeExprPair(const string& s, int v)
{
    return std::make_pair(s, v);
}

// The final vector
D::SignalT<vector<PairT>> expressions =
    (
        (sumExpr, sum)   ->* &makeExprPair,
        (diffExpr, diff) ->* &makeExprPair,
        (prodExpr, prod) ->* &makeExprPair
    )
    ->* [] (const PairT& sumP, const PairT& diffP, const PairT& prodP)
    {
        return vector<PairT>{ sumP, diffP, prodP};
    };
```
This is essentially a purely functional approach.
One issue is that all the intermediate helper signals are exposed, even if we are only interested in `expressions`.
The next implementation addresses that.

#### Version 2

We define a helper function `createExpressionSignal`, which takes the two operand signals as inputs and returns the vector signal:
``` C++
#include <functional>

auto createExpressionSignal(const Signal<D,int>& a,
                            const Signal<D,int>& b)
    -> Signal<D,vector<PairT>>
{
    using std::placeholders::_1;
    using std::placeholders::_2;

    // Inside a function, we can use auto
    auto sumExpr =
        (a,b) ->* std::bind(makeExprStr, _1, _2, "+");

    auto diffExpr =
        (a,b) ->* std::bind(makeExprStr, _1, _2, "-");

    auto prodExpr =
        (a,b) ->* std::bind(makeExprStr, _1, _2, "*");

    auto makeExprPair = [] (const string& s, int v) {
        return std::make_pair(s, v);
    };

    return
        (
            (sumExpr, a + b) ->* makeExprPair,
            (diffExpr, a - b) ->* makeExprPair,
            (prodExpr, a * b) ->* makeExprPair
        )
        ->* [] (const PairT& sumP, const PairT& diffP, const PairT& prodP)
        {
            return vector<PairT>{ sumP, diffP, prodP };
        };
}
```
``` C++
// Input operands
D::VarSignalT<int> a = D::MakeVar(1);
D::VarSignalT<int> b = D::MakeVar(2);

// The final vector
D::SignalT<vector<PairT>> expressions = createExpressionSignal(a, b);
```
What about memory management?
Is it a problem that `expressions` depends on signals that are out of scope after we leave the function?
And if no, does that mean that there are memory leaks?
Neither is the case. The _actual_ signal - referred to as signal node from here on - is heap allocated.
`Signal` and `VarSignal` have semantics of a shared pointer to that node.
Furthermore, dependent signals share ownership of their inputs, so as long as `expressions` is still around `sumP`, `diffP` and `prodP` won't be destroyed either.

The previous example might seem slightly discouraging, especially to those not familiar with functional programming.
But the functional style does not have to be used for everything, as shown in the next version.

#### Version 3

Instead of defining intermediate signals, we can just use regular imperative style inside the function that generates `expressions`:
``` C++
// Input operands
D::VarSignalT<int> a = D::MakeVar(1);
D::VarSignalT<int> b = D::MakeVar(2);

// The final vector
D::SignalT<vector<PairT>> expressions = (a,b) ->* [] (int a, int b) {
    vector<PairT> result;

    result.push_back(
        std::make_pair(
            makeExprStr(a, b, "+"),
            a + b));

    result.push_back(
        std::make_pair(
            makeExprStr(a, b, "-"),
            a - b));

    result.push_back(
        std::make_pair(
            makeExprStr(a, b, "*"),
            a * b));

    return result;
};
```
The result is the same, and of the 3 versions, this one is probably the best. In the details section the performance implications between version 2 and 3 are discussed further.

## Changing multiple inputs

Before we can address the topic, consider the following example:
``` C++
D::VarSignalT<int> a = D::MakeVar(1);
D::VarSignalT<int> b = D::MakeVar(1);

D::Signal<int>     x = a + b;
D::Signal<int>     y = a + b;
D::Signal<int>     z = x + y;
```
``` C++
z.Observe([] (int newValue) {
    std::cout << "z changed to " << newValue << std::endl;
});

a <<= 2;
```
How many outputs does this generate?
After `a` is changed, the change is propagated to `x` and `y`. `z` depends on both of them, so it could be updated twice.
But there will be just one output: z changed to 6. All propagation engines are guaranteed to be _output-minimal_.
This means that for a single propagation turn, no observer is going be called more than once.
The input to `a` executes a single turn. `a <<= 2 <<= 3` executes two turns.

Does this also mean that internally `z` is only updated once?
Not necessarily, but most engines are also _update-minimal_, which extends the previous guarantee to all reactive values,
i.e. no reactive value is going to be updated more than once during a turn.

Moving on the the actual topic of this tutorial, what if we want to change both operands at once?
For
``` C++
a <<= 2; // output: z changed to 6
b <<= 2; // output: z changed to 8
```
there are two outputs. Here's how to avoid the intermediate result:
``` C++
D::DoTransaction([] {
    a <<= 2;
    b <<= 2; 
}); // output: z changed to 8
```
Input inside the function passed to `DoTransaction` does not immediately start a turn, but rather waits until the function returns.
Then the changes of all inputs are propagated in a single turn.
Besides offering a performance gain, this allows to process related inputs together.

If there are multiple inputs to the same signal, all but the last one are discarded:
``` C++
a <<= 3; // output: z changed to 10

D::DoTransaction([] {
    a <<= 4;
    a <<= 3; 
}); // still 3, no change and no turn
```

# Details

TODO