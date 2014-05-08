### Header
`#include "react/Domain.h"`

### Summary
Contains the base class for reactive domains and the macro to define them.

* [Constants](#constants)
  - [DomainBase](#domainbase)
* [Classes](#classes)
  - [DomainBase](#domainbase)
* [Macros](#macros)
  - [REACTIVE_DOMAIN](#reactivedomain)

# Classes

## DomainBase

###### Description
This class contains the functionality for domains defined with `REACTIVE_DOMAIN`.
A domain cannot be instantiated. It is used to group domain-specific type aliases and static functions.

###### Synopsis
``` C++
namespace react
{
    template <typename D>
    class DomainBase
    {
    public:
        DomainBase() = delete;

        // Type aliases for this domain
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

        // Run given function in transaction mode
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

### Member functions

#### (Constructor)
###### Syntax
``` C++
DomainBase() = delete;
```

###### Semantics
Deleted default constructor to prevent instantiation.

#### DoTransaction
###### Syntax
``` C++
template <typename F>
static void DoTransaction(F&& func);                    // (1)

template <typename F>
static void DoTransaction(TurnFlagsT flags, F&& func);  // (2)
```

###### Semantics
Runs `func` in transaction mode. During transaction mode, all reactive inputs are collected and propagated in a single turn after `func` returns.

The purpose of this is
* to ensure consistency, if there exist certain invariants between reactive inputs;
* to avoid redundant re-calculations;
* to avoid the overhead of additional turns.

(1) uses the default turn flags for the transaction. (2) allows to set flags explicitly.

#### MakeVar, MakeSignal, MakeEventSource
###### Syntax
``` C++
TODO
```

###### Semantics
TODO

# Macros

#### REACTIVE_DOMAIN
###### Syntax
``` C++
REACTIVE_DOMAIN(name, ...)
```

###### Semantics
Defines a reactive domain `name`, declared as `class name : public DomainBase<name>`. Also initializes static data.

The optional parameter is the propagation engine. If omitted, `Toposort<sequential>` is used as default.