### Header
`#include "react/Event.h"`

### Summary
Contains the event stream template classes and functions.

* [Classes](classes)
  - [Events](#events)
  - [EventSource](#eventsource)
  - [TempEvents](#tempevents)
* [Functions](functions)
  - [MakeEventSource](#makeeventsource)
  - [Forward](#forward)
  - [Merge](#merge)
  - [Filter](#filter)
  - [Transform](#transform)
  - [Observe](#observe)

# Classes

## Events

###### Description
TODO

###### Synopsis
``` C++
template
<
    typename D,
    typename E = EventToken
>
class Events
{
public:
    using ValueT = E;

    Events();
    Events(const Events&);
    Events(Events&&);

    Events<D,E> Forward() const;

    template <typename ... TValues>
    TempEvents<D,E,/*unspecified*/>
        Merge(const Events<D,TValues>& ... args) const;

    template <typename F>
    TempEvents<D,E,/*unspecified*/>
        Filter(F&& f) const;

    template <typename F>
    TempEvents<D,T,/*unspecified*/>
       Transform(F&& f) const;

    template <typename F>
    Observer<D> Observe(F&& f) const;
};
```
### Template parameters
<table>
<tr>
<td>E</td>
<td>Event value type. Aliased as member type <code>ValueT</code></td>
</tr>
</table>

### Member functions
#### (Constructor)
###### Syntax
``` C++
Events();                    // (1)
Events(const Events& other); // (2)
Events(Events&& other);      // (3)
```
###### Semantics
(1) Creates an invalid event stream that does not link to an underlying event node.

(2) Creates an event stream that links to the same event node as `other`.

(3) Creates an event stream that moves shared ownership of the event node from `other` to `this`.
`other` is invalided in the process.

#### Forward, Merge, Filter, Transform, Observe
###### Description
Member variants of the respective free functions in namespace `react`, using `*this` as the first argument.

## EventSource

###### Description
TODO

###### Synopsis
``` C++
template
<
    typename D,
    typename E = EventToken
>
class EventSource : public Events<D,E>
{
public:
    EventSource();
    EventSource(const EventSource&);
    EventSource(EventSource&&);

    template <typename T>
    void Emit(T&& e) const;

    template <class = enable_if<is_same<E,EventToken>::value>::type>
    void Emit() const;

    template <typename T>
    const EventSource& operator<<(T&& e) const;
};
```

## TempEvents

###### Description
TODO

###### Synopsis
``` C++
template
<
    typename D,
    typename E,
    typename TOp
>
class TempEvents : public Events<D,E>
{
public:
    // Constructors
    TempEvents();
    TempEvents(const TempEvents&);
    TempEvents(TempEvents&&);
};
```

# Functions

#### MakeEventSource

###### Description
Creates a new event source.

###### Syntax
``` C++
template <typename D, typename E>
EventSource<D,E> MakeEventSource();

template <typename D>
EventSource<D,EventToken> MakeEventSource();
```

###### Semantics
TODO

#### Merge

###### Description
Creates a new event stream that merges events from given streams.

###### Syntax
``` C++
template
<
    typename D,
    typename E,
    typename ... TValues
>
TempEvents<D,E,/*unspecified*/>
    Merge(const Events<D,E>& arg1, const Events<D,TValues>& ... args);
```

###### Semantics
Emit all events in `arg1, ... args`.

#### Filter

###### Description
Creates a new event stream that filters events from other stream with the given predicate function.

###### Syntax
``` C++
template
<
    typename D,
    typename E,
    typename F
>
TempEvents<D,E,/*unspecified*/>
    Filter(const Events<D,E>& source, F&& func);
```

###### Semantics
For every event `e` in `source`, emit `e` if `func(e) == true`.
`func` should have a signature equivalent to `bool func(E)`

#### Transform

###### Description
Creates a new event stream that transforms events from other stream with the given transformation function.

###### Syntax
``` C++
template
<
    typename D,
    typename E,
    typename F,
    typename T = result_of<F(E)>::type
>
TempEvents<D,T,/*unspecified*/>
    Transform(const Events<D,E>& source, F&& func);
```

###### Semantics
For every event `e` in `source`, emit `t = func(e)`.
The signature of `func` should be equivalent to `T func(E)`.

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
Events<D,T> Flatten(const Signal<D,Events<D,T>>& other);
```

###### Semantics
TODO

#### Observe

###### Description
Creates an observer of the given event stream.

###### Syntax
``` C++
template
<
    typename D,
    typename E,
    typename F
>
Observer<D> Observe(const Events<D,E>& subject, F&& func);

template
<
    typename D,
    typename F
>
Observer<D> Observe(const Events<D,EventToken>& subject, F&& func);
```

###### Semantics
_If `E` is not `EventToken`_: <br />
For every event `e` in `subject`, `func(e)` is called.
The signature of `func` should be equivalent to `void func(E)`.

_Otherwise:_ <br />
For every event in `subject`, `func()` is called.
The signature of `func` should be equivalent to `void func(void)`.