### Header
`#include "react/Domain.h"`

### Summary
Contains the base class for reactive domains and the macro to define them.

* [Classes](#classes)
  - [DomainBase](#domainbase)
* [Macros](#macros)
  - [REACTIVE_DOMAIN](#reactive_domain)
  - [USING_REACTIVE_DOMAIN](#using_reactive_domain)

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

        template <typename E = Token>
        using EventsT = Events<D,E>;

        template <typename E = Token>
        using EventSourceT = EventSource<D,E>;

        using ObserverT = Observer<D>;

        using ReactorT = Reactor<D>;

        // Run given function in transaction mode
        static void DoTransaction(F&& func);
        static void DoTransaction(TurnFlagsT flags, F&& func);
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

# Macros

## REACTIVE_DOMAIN
###### Syntax
``` C++
REACTIVE_DOMAIN(name, ...)
```

###### Semantics
Defines a reactive domain `name`, declared as `class name : public DomainBase<name>`. Also initializes static data for this domain.

The optional parameter is the propagation engine. If omitted, `Toposort<sequential>` is used as default.

## USING_REACTIVE_DOMAIN
###### Syntax
``` C++
USING_REACTIVE_DOMAIN(name)
```

###### Semantics
Defines the following type aliases for the given domain name in the current scope:
``` C++
template <typename S>
using SignalT = Signal<name,S>;

template <typename S>
using VarSignalT = VarSignal<name,S>;

template <typename E = Token>
using EventsT = Events<name,E>;

template <typename E = Token>
using EventSourceT = EventSource<name,E>;

using ObserverT = Observer<name>;

using ReactorT = Reactor<name>;
```