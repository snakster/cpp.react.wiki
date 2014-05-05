### Header
`#include "react/Event.h"`

### Summary
Contains the event stream template classes and functions.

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

    // Constructors
    Events();
    Events(const Events&);
    Events(Events&&);

    // Member variant of react::Observe
    template <typename F>
    Observer<D> Observe(F&& f) const;

    // Member variant of react::Filter
    template <typename F>
    TempEvents<D,E,/*unspecified*/>
        Filter(F&& f) const;

    // Member variant of react::Transform
    template <typename F>
    TempEvents<D,T,/*unspecified*/>
	   Transform(F&& f) const;
};
```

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
    // Constructors
    EventSource();
    EventSource(const EventSource&);
    EventSource(EventSource&&);

    // Emit event
    template <typename T>
    void Emit(T&& e) const;

    // Emit without parameter for E=EventToken
    template
    <
        class = std::enable_if<std::is_same<E,EventToken>::value>::type
    >
    void Emit() const;

    // Operator variant of Emit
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
    TempEvents(TempEvents&& other);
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

###### Type parameters
<table>
    <tr>
        <td> E </td>
        <td> The event value type. </td>
    </tr>
</table>

#### Merge

###### Description
Creates a new event stream that merges events from given streams.

###### Syntax
``` C++
template
<
    typename D,
    typename E,
    typename ... TArgs
>
TempEvents<D,E,/*unspecified*/>
    Merge(const Events<D,E>& arg1, const Events<D,TArgs>& ... args);
```

###### Parameters
<table>
    <tr>
        <td> arg1 </td>
        <td> The first merged event stream which determines the event value type of the created stream. </td>
    </tr>
    <tr>
        <td> args </td>
        <td> The other merged event streams. </td>
    </tr>
</table>