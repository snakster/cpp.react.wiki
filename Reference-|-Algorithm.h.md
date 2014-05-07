### Header
`#include "react/Algorithm.h"`

### Summary
Contains various reactive operations to combine and convert signals and events.

* [Functions](functions)
  - [Fold](#fold)
  - [Iterate](#iterate)
  - [Hold](#hold)
  - [Snapshot](#snapshot)
  - [Monitor](#monitor)
  - [Pulse](#pulse)
  - [Changed](#changed)
  - [ChangedTo](#changedto)

# Functions

#### Fold

###### Description
Computes signal value by iteratively combining the current value with values from an event stream.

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
Signal<D,S> Fold(V&& init, const Events<D,E>& events, F&& func);
```
###### Semantics
Initially, the value `v` of the returned signal is set to `v = init`.
Then, for every received event `e` in `events`, `v = func(v,e)`.

The signature of `func` should be equivalent to `S func(const S&, const E&)`.

#### Iterate

###### Description
Computes signal value by transforming the current value for every received event.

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
Initially, the value `v` of the returned signal is set to `v = init`.
Then, for every received event in `events`, `v = func(v)`.

The signature of `func` should be equivalent to `S func(const S&)`.

#### Hold

###### Description
Creates a signal that holds on to the most recent event.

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
Initially, the value `v` of the returned signal is set to `v = init`.
Then, for received event values `e1, e2, ... eN` in `events`, `v = eN`.

#### Snapshot

###### Description
Creates a signal which is set to current value of other signal whenever an event is received.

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
The value `v` of the returned signal is set to `v = target.Value()`.
This happens to set the initial value and when receiving an event from `trigger`.

#### Monitor

###### Description
Creates an event stream that emits changed values of target signal.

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

###### Description
Creates an event stream that emits the current value of a given signal whenever an event is received. The values of the received events are irrelevant.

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
When receiving an event from `trigger`, emit `e = target.Value()`.

#### Changed

###### Description
Creates a token stream that emits when signal was changed.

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
When `target` changes, emit a token event.

#### ChangedTo

###### Description
Creates a token stream that emits when signal was changed to given value.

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
When `target` changes to `value`, emit a token event.

`V` and `S` should be comparable with `==`.