### Header
`#include "react/Event.h"`

### Summary
Contains the event stream template classes and functions.

* [Enumerations](enumerations)
  - [EventToken](#eventtoken)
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
  - [Flatten](#flatten)
  - [Observe](#observe)

# Enum classes

## EventToken

###### Description
This class is used as value type of token event streams, which emit events without any value other than the fact that they occured.

###### Definition
``` C++
enum class EventToken { token };
```

# Classes

## Events

###### Description
An instances of this class acts as a proxy to an event stream node.
It takes shared ownership of the node, so while it exists, the node will not be destroyed.
Copy, move and assignment semantics are similar to `std::shared_ptr`.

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

    // Constructor
    Events();
    Events(const Events&);
    Events(Events&&);

    // Tests if two Events instances are equal
    Equals(const Events& other) const
        -> bool;

    // Tests if this instance is linked to a node
    IsValid() const;
        -> bool;

    // Equivalent to react::Forward(*this)
    Forward() const
        -> Events<D,E>;

    // Equivalent to react::Merge(*this, args ...)
    Merge(const Events<D,TValues>& ... args) const
        -> TempEvents<D,E,/*unspecified*/>;

    // Equivalent to react::Filter(*this, f)
    Filter(F&& f) const
        -> TempEvents<D,E,/*unspecified*/>;

    // Equivalent to react::Transform(*this, f)
    Transform(F&& f) const
        -> TempEvents<D,T,/*unspecified*/>;

    // Equivalent to react::Observe(*this, f)
    Observe(F&& f) const
        -> Observer<D>;
};
```
### Template parameters
<table>
<tr>
<td>E</td>
<td>Event value type. Aliased as member type <code>ValueT</code>. If this parameter is omitted, <code>EventToken</code> is used as the default.</td>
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
(1) Creates an invalid event stream that is not linked to an event node.

(2) Creates an event stream that links to the same event node as `other`.

(3) Creates an event stream that moves shared ownership of the event node from `other` to `this`.
As a result, `other` becomes invalid.

#### Equals
###### Syntax
``` C++
bool Equals(const Events& other) const;
```

###### Semantics
Returns true, if both `this` and `other` link to the same event node.
Since some reactive types use `==` as a combination operator, this function is used for unambiguous comparison.

#### IsValid
###### Description
Indicates whether this instance is a valid proxy.

###### Syntax
``` C++
bool IsValid() const;
```

###### Semantics
Returns true, if `this` links to an event node.

#### Forward, Merge, Filter, Transform, Observe
###### Syntax
``` C++
Events<D,E> Forward() const;

template <typename ... TValues>
TempEvents<D,E,/*unspecified*/> Merge(const Events<D,TValues>& ... args) const;

template <typename F>
TempEvents<D,E,/*unspecified*/> Filter(F&& f) const;

template <typename F>
TempEvents<D,T,/*unspecified*/> Transform(F&& f) const;

template <typename F>
Observer<D> Observe(F&& f) const;
```

###### Semantics
Semantically equivalent to the respective free functions in namespace `react`.

## EventSource

###### Description
An event source extends the immutable `Events` interface with functions that support imperative event input.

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

    void Emit(const E& e) const;
    void Emit(E&& e) const;

    template <class = enable_if<is_same<E,EventToken>::value>::type>
    void Emit() const;

    const EventSource& operator<<(const E& e) const;
    const EventSource& operator<<(E&& e) const;
};
```

### Member functions

#### (Constructor)
Equivalent to constructor of [Events](#events).

#### Emit
###### Description
Emits an event.

###### Syntax
``` C++
void Emit(const E& e) const;    // (1)
void Emit(E&& e) const;         // (2)

template <class = enable_if<is_same<E,EventToken>::value>::type>
void Emit() const;              // (3)
```

###### Semantics
Adds `e` to the queue of outgoing events of the linked event source node.

If `Emit` was called inside of a transaction function, it will return after the event has been queued and propagation is delayed until the transaction function returns.
Otherwise, propagation starts immedately and `Emit` blocks until it's done.

(1) takes an event value argument; (2) allows to omit that for event token streams, where the emitted value is always `token`.

#### Operator `<<`
###### Description
Operator equivalent of `Emit`.

###### Syntax
``` C++
const EventSource& operator<<(const E& e) const;
const EventSource& operator<<(E&& e) const;
```

###### Semantics
Semantically equivalent to `Emit`. In particular, chaining multiple events in a single statement will **not** execute them in a single propagation, unless it happens inside a transaction function.

## TempEvents

###### Description
This class exposes additional type information of the linked node, which enables r-value based node merging at compile time.
`TempEvents` is usually not used as an l-value type, but instead implictly converted to `Events`.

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
    TempEvents();
    TempEvents(const TempEvents&);
    TempEvents(TempEvents&&);
};
```

### Member functions

#### (Constructor)
Equivalent to constructor of [Events](#events).

# Functions

#### MakeEventSource

###### Description
Creates a new event source.

###### Syntax
``` C++
template <typename D, typename E>
EventSource<D,E> MakeEventSource();             // (1)

template <typename D>
EventSource<D,EventToken> MakeEventSource();    // (2)
```

###### Semantics
Creates a new event source node and links it to the returned `EventSource` instance.

For (1), the event value type `E` has to be specified explicitly.
If it's omitted, (2) will create an event token source.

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