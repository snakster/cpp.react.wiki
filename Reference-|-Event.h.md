### Header
`#include "react/Event.h"`

### Summary
Contains the event stream template classes and functions.

* [Constants](#constants)
  - [EventToken](#eventtoken)
* [Classes](classes)
  - [Events](#events)
  - [EventSource](#eventsource)
  - [TempEvents](#tempevents)
* [Functions](#functions)
  - [MakeEventSource](#makeeventsource)
  - [Forward](#forward)
  - [Merge](#merge)
  - [Filter](#filter)
  - [Transform](#transform)
  - [Flatten](#flatten)
  - [Observe](#observe)
* [Operators](#operators)
  - [`|`]()
  - [`&`]()
  - [`->*`]()

# Constants

## EventToken

###### Description
This class is used as value type of token event streams, which emit events without any value other than the fact that they occurred.

###### Definition
``` C++
namespace react
{
    enum class EventToken { token };
}
```

# Classes

## Events

###### Description
An instances of this class acts as a proxy to an event stream node.
It takes shared ownership of the node, so while it exists, the node will not be destroyed.
Copy, move and assignment semantics are similar to `std::shared_ptr`.

###### Synopsis
``` C++
namespace react
{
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
        bool Equals(const Events& other) const;

        // Tests if this instance is linked to a node
        bool IsValid() const;

        // Equivalent to react::Forward(*this)
        Events<D,E> Forward() const;

        // Equivalent to react::Merge(*this, args ...)
        TempEvents<D,E,/*unspecified*/>
            Merge(const Events<D,TValues>& ... args) const;

        // Equivalent to react::Filter(*this, f)
        TempEvents<D,E,/*unspecified*/>
            Filter(F&& f) const;

        // Equivalent to react::Transform(*this, f)
        TempEvents<D,T,/*unspecified*/>
            Transform(F&& f) const;

        // Equivalent to react::Observe(*this, f)
        Observer<D> Observe(F&& f) const;
    };
}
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
###### Syntax
``` C++
bool IsValid() const;
```

###### Semantics
Returns true, if `this` is linked to an event node.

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
namespace react
{
    template
    <
        typename D,
        typename E = EventToken
    >
    class EventSource : public Events<D,E>
    {
    public:
        // Constructor
        EventSource();
        EventSource(const EventSource&);
        EventSource(EventSource&&);

        // Emits an event
        void Emit(const E& e) const;
        void Emit(E&& e) const;
        void Emit() const;

        // Operator version of `Emit`
        const EventSource& operator<<(const E& e) const;
        const EventSource& operator<<(E&& e) const;
    };
}
```

### Member functions

#### (Constructor)
Analogously defined to constructor of [Events](#events).

#### Emit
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
Otherwise, propagation starts immediately and `Emit` blocks until it's done.

(1) and (2) take an event value argument; (3) allows to omit that for event token streams, where the emitted value is always `token`.

#### Operator `<<`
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
`TempEvents` is usually not used as an l-value type, but instead implicitly converted to `Events`.

###### Synopsis
``` C++
namespace react
{
    template
    <
        typename D,
        typename E,
        typename TOp
    >
    class TempEvents : public Events<D,E>
    {
    public:
        // Constructor
        TempEvents();
        TempEvents(const TempEvents&);
        TempEvents(TempEvents&&);
    };
}
```

### Member functions

#### (Constructor)
Analogously defined to constructor of [Events](#events).

# Functions

###### Synopsis
``` C++
namespace react
{
    // Creates a new event source
    EventSource<D,E> MakeEventSource();
    EventSource<D,EventToken> MakeEventSource();

    // Creates a new event stream that merges events from given streams
    TempEvents<D,E,/*unspecified*/>
        Merge(const Events<D,E>& arg1, const Events<D,TValues>& ... args);

    // Creates a new event stream that filters events from other stream
    TempEvents<D,E,/*unspecified*/>
        Filter(const Events<D,E>& source, F&& func);

    // Creates a new event stream that transforms events from other stream
    TempEvents<D,T,/*unspecified*/>
        Transform(const Events<D,E>& source, F&& func);

    // Creates a new event stream by flattening a signal of an event stream
    Events<D,T> Flatten(const Signal<D,Events<D,T>>& other);

    // Creates an observer of the given event stream
    Observer<D> Observe(const Events<D,E>& subject, F&& func);
    Observer<D> Observe(const Events<D,EventToken>& subject, F&& func);
}
```

#### MakeEventSource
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
###### Syntax
``` C++
template
<
    typename D,
    typename E,
    typename F
>
Observer<D> Observe(const Events<D,E>& subject, F&& func);          // (1)

template
<
    typename D,
    typename F
>
Observer<D> Observe(const Events<D,EventToken>& subject, F&& func); // (2)
```

###### Semantics
(1) For every event `e` in `subject`, `func(e)` is called.
The signature of `func` should be equivalent to `void func(E)`.

(2) For every event in `subject`, `func()` is called.
The signature of `func` should be equivalent to `void func(void)`.

# Operators

###### Synopsis
``` C++
namespace react
{
    // Merge
    TempEvents<D,E,/*unspecified*/>
        operator|(const TLeftEvents& lhs,
                  const TRightEvents& rhs);
    TempEvents<D,E,/*unspecified*/>
        operator|(TempEvents<D,TLeftVal,/*unspecified*/>&& lhs,
                  TempEvents<D,TRightVal,/*unspecified*/>&& rhs);
    TempEvents<D,E,/*unspecified*/>
        operator|(TempEvents<D,TLeftVal,/*unspecified*/>&& lhs,
                  const TRightEvents& rhs);
    TempEvents<D,E,/*unspecified*/>
        operator|(const TLeftEvents& lhs,
                  TempEvents<D,TRightVal,/*unspecified*/>&& rhs);

    // Filter
    TempEvents<D,E,/*unspecified*/>
        operator&(TEvents&& src, F&& filter);

    // Transform
    TempEvents<D,E,/*unspecified*/>
        operator->*(TEvents&& src, F&& func);
}
```