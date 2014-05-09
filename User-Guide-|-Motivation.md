We'll kick off the user guide with a couple of motivating examples.

## Problem A
Here's a simple class with three member variables:
``` C++
class Shape
{
public:
    int Width;
    int Height;

    int Size;
};
```
We always want `Size` to be set to `Width * Height` and assume that `Width` and `Height` will change over time.

### Solution 1
Make size a function of width and height.

``` C++
class Shape
{
public:
    int Width  = 0;
    int Height = 0;

    int Size() const { return Width * Height; }
};
```
That's fine, but what if calculating the size would be a non-trivial operation. Let's assume that.
We don't want to repeat on every access, but rather re-calculate it once after width or height have been changed.

### Solution 2
Hardcoded, manual change propagation:

``` C++
class Shape
{
public:
    int Width() const   { return width_; }
    int Height() const  { return height_; }
    int Size() const    { return size_; }

    void SetWidth(int v)
    {
        if (width_ == v)
            return;

        width_ = v;
        updateSize(); 
    }
    
    void SetHeight(int v)
    {
        if (height_ == v)
            return;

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
Here, `updateSize()` is called manually after width or height have been changed.

This adds quite a bit of boilerplate code and as usual when having to do things manually, we can make mistakes.
And what if we want to add more dependent attributes (depth, volume, etc.)?
When using the current approach, updates are manually triggered from the dependencies.
This requires changing all dependencies when adding a new dependent values, which is not great.

More importantly, it's not an option, if the dependent values are not known yet or could be added and removed dynamically.

### Solution 3
Hardcoded, manual change propagation and callbacks:

``` C++
class Shape
{
public:
    using CallbackT = std::function<void(int)>;

    int Width() const   { return width_; }
    int Height() const  { return height_; }
    int Size() const    { return size_; }

    void SetWidth(int v)
    {
        if (width_ == v)
            return;

        width_ = v;
        updateSize(); 
    }
    
    void SetHeight(int v)
    {
        if (height_ == v)
            return;

        height_ = v;
        updateSize();
    }

    void RegisterSizeChangeCallback(CallbackT f)
    {
        sizeChangeCallbacks_.push_back(f);
    }

private:
    void updateSize()
    {
        auto oldSize = size_;
        size_ = width_ * height_;
        
        if (oldSize != size_)
            notifySizeChangeCallbacks();
    }

    void notifySizeChangeCallbacks()
    {
        for (const auto& f : sizeChangeCallbacks_)
            f(size_);
    }

    int width_  = 0;
    int height_ = 0;
    int size_   = 0;

    std::vector<CallbackT> sizeChangeCallbacks_;
};

void clientFunc(Shape& myShape)
{
    myShape.RegisterSizeChangeCallback([] (int newSize) {
        // Do stuff
    });
}
```
This adds even even more boilerplate. The size change event is added on API level and decoupled from `Size` itself.
If we wanted to support callbacks for changes of width and height, we would have to make significant changes to the class again.

### Solution 4
Using `react::Signal`:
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

void clientFunc(Shape& myShape)
{
    myShape.Size.Observe([] (int newSize) {
        // Do stuff
    });
}
```
That's much simpler. Because they are signals, `Width` and `Height` are already observable, too.

Reactives are grouped by domain. This allows to have multiple, independent internal dependency graphs which different propagation strategies.
`ReactiveObject<D>` is a helper class to define type aliases and wrapper functions for the current domain, so we can use `SignalT<int>` instead of `Signal<D,int>` etc.