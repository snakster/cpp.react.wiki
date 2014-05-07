### Header
`#include "react/Domain.h"`

### Summary
Contains the base class for reactive domains and the macro to define them.

* [Classes](#classes)
  - [DomainBase](#domainbase)
* [Macros](#macros)
  - [REACTIVE_DOMAIN](#reactivedomain)

# Classes

## DomainBase

###### Description
This class contains the functionality for domains defined with `REACTIVE_DOMAIN`.

###### Synopsis
``` C++
namespace react
{
    template <typename D>
    class DomainBase
    {
    public:
        // Aliases for reactives of this domain
        template <typename S>
        using SignalT = Signal<D,S>;

        template <typename S>
        using VarSignalT = VarSignal<D,S>;

        template <typename E = EventToken>
        using EventsT = Events<D,E>;

        template <typename E = EventToken>
        using EventSourceT = EventSource<D,E>;

        using ObserverT = Observer<D>;

        using ReactiveLoopT = ReactiveLoop<D>;

        // DoTransaction
        static void DoTransaction(F&& func);
        static void DoTransaction(TurnFlagsT flags, F&& func);

        // Equivalent to react::MakeVar<D>(value)
        static VarSignalT<S> MakeVar(V&& value);

        // Equivalent to react::MakeSignal<D>(func, args ...)
        static TempSignal<D,S,/*unspecified*/>
            MakeSignal(F&& func, const SignalT<TArgs>& ... args);

        // Equivalent to react::MakeEventSource<D,E>()
        static EventSourceT<E> MakeEventSource();

        // Equivalent to react::MakeEventSource<D>()
        static EventSourceT<> MakeEventSource();
    };
}
```

# Macros

#### REACTIVE_DOMAIN
###### Syntax
``` C++
REACTIVE_DOMAIN(name, ...)
```

###### Semantics
Defines a reactive domain `name`, declared as `class name : public DomainBase<name>`. Also initializes static data.

The optional parameter is the propagation engine. If omitted, `Toposort<sequential>` is used as default.