### Header
`#include "react/Observer.h"`

### Summary
Contains the observer template classes and functions.

# Classes

## Observer

###### Description
An instance of this class provides a unique handle to an observer which can be used to detach it explicitly.
It also holds a strong reference to the observed subject, so while it exists the subject and therefore the observer will not be destroyed.

If the handle is destroyed without calling `Detach()`, the lifetime of the observer is tied to the subject.

###### Synopsis
``` C++
template <typename D>
class Observer
{
public:
    Observer();
    Observer(Observer&& other);

    bool IsValid() const

    void Detach();
};
```

## ScopedObserver

###### Description
Takes ownership of an observer and automatically detaches it on scope exit.

###### Synopsis
``` C++
template <typename D>
class ScopedObserver
{
public:
    ScopedObserver(Observer<D>&& obs);
};
```

# Functions

#### DetachAllObservers

###### Description
Detaches all observers from the given subject.

###### Syntax
``` C++
template <typename TSubject>
void DetachAllObservers(const TSubject& subject)
```

###### Semantics
Removes all registered observers for `subject`.

**Note: Calling `Detach` on an observer that has already been detached with this function results in undefined behavior.**

#### DetachThisObserver

###### Description
Detaches the currently active observer.

###### Syntax
``` C++
void DetachThisObserver();
```

###### Semantics
This function can be called in an observer callback function to detach it. It is thread-safe. Calling it outside of an observer callback results in undefined behavior.

**Note: Calling `Detach` on an observer that has already been detached with this function results in undefined behavior.**