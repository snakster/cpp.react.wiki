### Header
`#include "react/Observer.h"`

### Summary
Contains the observer template classes and functions.

* [Classes](#classes)
  - [Observer](#observer)
  - [ScopedObserver](#scopedobserver)
  - [TempSignal](#tempsignal)
* [Functions](#functions)
  - [Observe](#observe)
  - [DetachAllObservers](#detachallobservers)
  - [DetachThisObserver](#detachthisobserver)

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

## Observe
###### Syntax
``` C++
// (1)
template
<
    typename D,
    typename S,
    typename F
>
Observer<D> Observe(const Signal<D,S>& subject, F&& func);
```

###### Semantics
When the signal value `s` of `subject` changes, `func(s)` is called.
The signature of `func` should be equivalent to `void func(S)`.

## DetachAllObservers
###### Description
Detaches all observers from the given subject.

###### Syntax
``` C++
template <typename TSubject>
void DetachAllObservers(const TSubject& subject)
```

###### Semantics
Removes all registered observers for `subject`.

**NOTE**: Calling `Detach` on an observer that has already been detached with this function results in undefined behavior.

## DetachThisObserver
###### Description
Detaches the currently active observer.

###### Syntax
``` C++
void DetachThisObserver();
```

###### Semantics
This function can be called in an observer callback function to detach it. It is thread-safe.
Calling it outside of an observer callback results in undefined behavior.

**NOTE**: Calling `Detach` on an observer that has already been detached with this function results in undefined behavior.