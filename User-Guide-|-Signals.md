1. [Motivation](#motivation)
2. [Tutorials](#tutorials)
  - [Hello World](#hello-world)
3. [Details](#details)

# Motivation
Let's get started with a basic example that explains the motivation behind signals.

### The problem
Here's a class `Shape` with two dimensions `Width` and `Height` that can be changed imperatively:
``` C++
class Shape
{
public:
    int Width  = 0;
    int Height = 0;
};
```
We want to get its size (`width * height`).

### Solution 1: A simple function
A member function is added to `Shape` to calculate its size:
``` C++
int Size() const { return Width * Height; }
```
This gets the job done, but whenever `Size()` is called, the calculation is repeated, even if the the shape's dimensions did not change after the previous call.
With this simple example that's fine, but let's assume calculating size is an expensive operation.
We rather want to re-calculate it once after width or height have been changed, save the result, and return it in `Size()`.

### Solution 2: Manually triggered re-calculation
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

What if more dependent attributes are be added? Using the current approach, updates are manually triggered from the dependencies.
This requires changing all dependencies when adding a new dependent values, which gets increasingly complex.
More importantly, it's not an option, if the dependent values are not known yet or could be added and removed dynamically.
To support this, we can use callbacks.

### Solution 3: Callbacks
Here are a few additions that allow external clients to register callback functions, which are invoked in `updateSize`:
``` C++
class Shape
{
public:
    // ...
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
     
        // Invoke callbacks   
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

For brevity, registering callbacks for width or height changes has been omitted. But as it is now, the example got even more complex.
Instead of implementing the callback mechanism ourselves, we can use external libraries for that, for example `boost::signals2`, which handles storage and batch invocation of callbacks; but overall, it has no impact on the design.

Here's a summary of some of the issues with the solutions shown so far:
* Error-proneness: There is no guarantee that `size == width * height`. It's only true as long as we don't forget to call `updateSize()` after changes.
* Boilerplate: Check against previous value, trigger update of dependent internal values, trigger callback notification, register callbacks, ...
* Complexity: Adding new dependent attributes requires changes in existing functions and potentially adding additional callback holders.
* API pollution: Registration functions for callbacks.

The source of these issues is the fact that change propagation must be handled by hand.

### Final solution: Using `react::Signal`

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

# 2. Tutorials

For each of the following tutorials, the following two header files have to be included:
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

Start by creating a `VarSignal` holding a value of type string.
``` C++
using std::string;

D::VarSignalT<string> myString = D::MakeVar(string("Hello world"));
```

Alternatively, we could've written
``` C++
VarSignalT<D,string> myString = MakeVar<D>(string("Hello World"));
```
, but using the aliases the domain provides is arguably more readable.

The example is not very reactive so far, so let's make it more interesting.
We define two `VarSignal`s that hold the first and second word and create a signal that concatenates both:
``` C++
// The concat function
auto concatFunc = [] (const string& first, const string& second) -> string {
    return first + string(" ") + second;
};

// The two words
D::VarSignalT<string>   firstWord  = D::MakeVar(string("Change"));
D::VarSignalT<string>   secondWord = D::MakeVar(string("me!"));

// A signal that concats both words
D::Signal<string>       bothWords  = MakeSignal(concatFunc, firstWord, secondWord);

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
The remaining arguments are other signals (i.e. of type `VarSignal`or `Signal`) with value types matching the function signature.
The value type of the created signal matches the return type of the function.

In this concrete example, the value of `bothWords` is internally set by calling `C++ concatFunc(firstWord.Value(), secondWord.Value())`.
This happens to set the initial value and when `firstWord` or `secondWord` have been changed.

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
(Note: `auto` is used here, assuming the context allows for it.)

This can be made even more concise, because the body of `concatFunc` consists of operators only:
``` C++
auto bothWords = firstWord + string(" ") + secondWord;
```
The definition of `bothWords` now essentially is the body of the function used to calculate it.
This example will be revisited in the details section to explain what exactly is going on to make this work.

# Details