### Header
`#include "react/Algorithm.h"`

### Summary
Contains various reactive operations to combine and convert signals and events.

* [Functions](#functions)
  - [Fold](#fold)
  - [Iterate](#iterate)
  - [Hold](#hold)
  - [Snapshot](#snapshot)
  - [Monitor](#monitor)
  - [Pulse](#pulse)
  - [Changed](#changed)
  - [ChangedTo](#changedto)

# Functions
###### Synopsis
``` C++
namespace react
{
    // Iteratively combines signal value with values from event stream
    Signal<D,S> Iterate(const Events<D,E>& events, V&& init, F&& func);
    Signal<D,S> Iterate(const Events<D,E>& events, V&& init, SignalPack<D,TDepValues...> depPack, FIn&& func);

    // Hold the most recent event in a signal
    Signal<D,T> Hold(const Events<D,T>& events, V&& init);

    // Sets signal value to value of target when event is received
    Signal<D,S> Snapshot(const Events<D,E>& trigger, const Signal<D,S>& target);

    // Emits value changes of target signal
    Events<D,S> Monitor(const Signal<D,S>& target);

    // Emits value of target signal when event is received
    Events<D,S> Pulse(const Events<D,E>& trigger, const Signal<D,S>& target);

    // Emits token when target signal was changed
    Events<D,Token> OnChanged(const Signal<D,S>& target);

    // Emits token when target signal was changed to value
    Events<D,Token> OnChangedTo(const Signal<D,S>& target, V&& value);
}
```
#### Iterate
###### Syntax
``` C++
template
<
    typename D,
    typename E,
    typename V,
    typename F,
    typename S = decay<V>::type
>
Signal<D,S> Iterate(const Events<D,E>& events, V&& init, F&& func); // (1)

template
<
    typename D,
    typename E,
    typename V,
    typename F,
    typename ... TDepValues,
    typename S = decay<V>::type
>
Signal<D,S> Iterate(const Events<D,E>& events, V&& init, SignalPack<D,TDepValues...> depPack, F&& func); // (2)
```
###### Semantics
Creates a signal with an initial value `v = init`.

(1a) If the return type of `func` is `S`, for every received event `e` in `events`, `v` is updated to `v = func(e,v)`.

* The signature of `func` should be equivalent to `S func(const E&, const S&)`.

(1b) If the return type of `func` is `void`, for every received event `e` in `events`, `v` is passed by non-cost reference to `func(e,v)`, making it mutable.
This variant can be used if copying and comparing `S` is prohibitively expensive.
Because the old and new values cannot be compared, updates will always trigger a change.

* The signature of `func` should be equivalent to `void func(const E&, S&)`.

(2a) Similar to (1a), but additional synchronized values of signals in `depPack` are passed to `func`.

* The signature of `func` should be equivalent to `S func(const E&, const S&, const TValues& ...)`.

(2b) Similar to (1b), but additional synchronized values of signals in `depPack` are passed to `func`.

* The signature of `func` should be equivalent to `void func(const E&, S&, const TValues& ...)`.

#### Iterate
###### Syntax
``` C++
template
<
    typename D,
    typename V,
    typename E,
    typename F,
    typename S = decay<V>::type
>
Signal<D,S> Iterate(V&& init, const Events<D,E>& trigger, F&& func);
```

###### Semantics
Creates a signal with an initial value `v = init`.
For every received event in `events`, it is updated to `v = func(v)`.

The signature of `func` should be equivalent to `S func(const S&)`.

#### Hold
###### Syntax
``` C++
template
<
    typename D,
    typename V,
    typename T = decay<V>::type
>
Signal<D,T> Hold(V&& init, const Events<D,T>& events);
```

###### Semantics
Creates a signal with an initial value `v = init`.
For received event values `e1, e2, ... eN` in `events`, it is updated to `v = eN`.

#### Snapshot
###### Syntax
``` C++
template
<
    typename D,
    typename S,
    typename E
>
Signal<D,S> Snapshot(const Signal<D,S>& target, const Events<D,E>& trigger);
```

###### Semantics
Creates a signal with value `v = target.Value()`.
The value is set on construction and updated **only** when receiving an event from `trigger`.

#### Monitor
###### Syntax
``` C++
template
<
    typename D,
    typename S
>
Events<D,S> Monitor(const Signal<D,S>& target);
```

###### Semantics
When `target` changes, emit the new value `e = target.Value()`.

#### Pulse
###### Syntax
``` C++
template
<
    typename D,
    typename S,
    typename E
>
Events<D,S> Pulse(const Signal<D,S>& target, const Events<D,E>& trigger);
```

###### Semantics
Creates an event stream that emits `target.Value()` when receiving an event from `trigger`
The values of the received events are irrelevant.

#### Changed
###### Syntax:
``` C++
template
<
    typename D,
    typename S
>
Events<D,EventToken> Changed(const Signal<D,S>& target);
```

###### Semantics
Creates a token event stream that emits when `target` is changed.

#### ChangedTo
###### Syntax
``` C++
template
<
    typename D,
    typename V,
    typename S = decay<V>::type
>
Events<D,EventToken> ChangedTo(const Signal<D,S>& target, V&& value);
```

###### Parameters
Creates a token event stream that emits when `target` is changed and `target.Value() == value`.
`V` and `S` should be comparable with `==`.