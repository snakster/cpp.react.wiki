### Header
`#include "react/Signal.h"`

### Summary
Contains the signal template classes and functions.

# Classes

## Signal

###### Description
TODO

###### Synopsis
``` C++
template
<
    typename D,
    typename S
>
class Signal
{
public:
    using ValueT = S;

    // Constructors
    Signal();
    Signal(const Signal&);
    Signal(Signal&&);

    // Returns the current signal value
    const S& Value() const;
    const S& operator()() const;

    // Equivalent to react::Observe(*this)
    template <typename F>
    Observer<D> Observe(F&& f) const;

    // Equivalent to react::Flatten(*this)
    template <class = enable_if<IsReactive<S>::value>::type>
    S Flatten() const;
};
```

## VarSignal

###### Description
TODO

###### Synopsis
``` C++
template
<
    typename D,
    typename S
>
class VarSignal : public Signal<D,S>
{
public:
    // Constructors
    VarSignal();
    VarSignal(const VarSignal&);
    VarSignal(VarSignal&&);

    // Set signal value
    void Set(const S& newValue) const;
    void Set(S&& newValue) const;

    // Operator variant of Set
    const VarSignal& operator<<=(const S& newValue) const;
    const VarSignal& operator<<=(S&& newValue) const;
};
```

## TempSignal

###### Description
TODO

###### Synopsis
``` C++
template
<
    typename D,
    typename S,
    typename TOp
>
class TempSignal : public Signal<D,S>
{
public:
    // Constructors
    TempSignal();
    TempSignal(const TempSignal&);
    TempSignal(TempSignal&&);
};
```

# Functions

#### MakeVar

###### Description
Creates a new variable signal.

###### Syntax
``` C++
template
<
    typename D,
    typename V,
    typename S = decay<V>::type,
>
VarSignal<D,S> MakeVar(V&& init);
```

###### Semantics
TODO

#### MakeSignal

###### Description
Creates a signal as a function of other signals.

###### Syntax
``` C++
template
<
    typename D,
    typename F,
    typename ... TValues,
    typename S = result_of<F(TValues...)>::type
>
TempSignal<D,S,/*unspecified*/>
    MakeSignal(F&& func, const Signal<D,TValues>& ... args);
```

###### Semantics
Set value of the returned signal to `func(args.Value(), ...)`.
This happens to set the initial value and whenever one or more `args` have changed.

#### Flatten

###### Description
TODO

###### Syntax
``` C++
template
<
    typename D,
    typename T
>
Signal<D,T> Flatten(const Signal<D,Signal<D,T>>& other);
```

###### Semantics
TODO

#### Observe

###### Description
Creates an observer of the given signal.

###### Syntax
``` C++
template
<
    typename D,
    typename S,
    typename F
>
Observer<D> Observe(const Signal<D,S>& subject, F&& func);
```

###### Semantics
Whenever the signal value `s` of `subject` changes, `func(s)` is called.
The signature of `func` should be equivalent to `void func(S)`.