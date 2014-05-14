This example demonstrates how a very simple case of manual change propagation bloats up code and how signals can be used to accomplish the same thing in a more concise and safe manner.

# Problem 1
Here's a class `Entity` with two dimensions `Width` and `Height` that can be changed imperatively:
``` C++
class Entity
{
public:
    int Width  = 0;
    int Height = 0;
};
```
We want to get its size (`width * height`).

### Solution 1 - A simple function
A member function is added to `Entity` to calculate its size:
``` C++
int Size() const { return Width * Height; }
```
This gets the job done, but whenever `Size()` is called, the calculation is repeated, even if the the dimensions did not change after the previous call.
With this simple example that's fine, but let's assume calculating size is an expensive operation.
We rather want to re-calculate it once after width or height have been changed, save the result, and return it in `Size()`.

### Solution 2 - Manual change propagation
Here's an implementation that does just that:
``` C++
class Entity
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
Entity myEntity;

// Set dimensions
myEntity.SetWidth(20);
myEntity.SetHeight(20);

// Get size
auto curSize = myEntity.Size();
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

class Entity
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
Entity myEntity;

// Callback on change
myEntity.AddSizeChangeCallback([] (int newSize) {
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

class Entity : public ReactiveObject<D>
{
public:
    VarSignalT<int> Width   = MakeVar(0);
    VarSignalT<int> Height  = MakeVar(0);
    SignalT<int>    Size    = Width * Height;
};
```
``` C++
Entity myEntity;

// Set dimensions
myEntity.Width <<= 20;
myEntity.Height <<= 20;

// Get size
auto curSize = myEntity.Size(); // Or more verbose: myEntity.Size.Value()
```

`Size` now behaves like a pure function of `Width` and `Height` similar to Solution 1.
But behind the scenes, it still does everything it does in Solution 2, i.e. only re-calculate size when width or height have changed.

Every reactive value automatically supports registration of callbacks (they are called observers here):
``` C++
// Callback on change
myEntity.Size.Observe([] (int newSize) {
    redraw();
});

// Those work, too
myEntity.Width.Observe([] (int newWidth) { ... });
myEntity.Height.Observe([] (int newHeight) { ... });
```