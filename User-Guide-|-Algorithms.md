* [Motivation](#motivation)
* [Tutorials](#tutorials)
  - [Converting events to signals](#converting-events-to-signals)
  - [Converting signals to events](#converting-signals-to-events)
  - [Combining events and signals](#combining-events-and-signals)
* [Details](#details)

# Motivation
To be able to handle complex tasks with signals and events, more reactive operations are required. These include:

* Transformations between signals and events;
* A mechanism to incrementally modify signal state as a result of events.

# Tutorials

The following tutorials use this domain definition:
``` C++
#include "react/Domain.h"
```
``` C++
REACTIVE_DOMAIN(D);
```

## Converting events to signals
The semantics of this conversion are to hold on to the most recent event and store it as a signal.

This is accomplished with `Hold`:
``` C++
#include "react/Signal.h"
#include "react/Event.h"
#include "react/Observer.h"
#include "react/ReactiveObject.h"

class Sensor : public ReactiveObject<D>
{
public:
    EventSourceT<int>   Samples     = MakeEventSource<int>();
    SignalT<int>        LastSample  = Hold(Samples);
};
```
``` C++
Sensor mySensor;

Observe(mySensor.LastSample, [] (int v) {
    std::cout << v << std::endl;
});

mySensor.Samples << 20 << 21 << 21 << 22; // output: 20, 21, 22
```

If a stream emits multiple events during a single turn, only the last one is passed on to `Hold`:
``` C++
D::DoTransaction([&] {
    mySensor.Samples << 20 << 21 << 21 << 22;
}); // output: 22
```

## Converting signals to events
The semantics of this conversion are to generate an event stream of changed signal values.
This is similar to what we already did with signal observers, which react to value changes.
The difference is that rather than applying side-effects, the changed value is forwarded as an event instead, so it can be processed further in the reactive system.

The function to do this is `Monitor`:
``` C++
#include "react/Signal.h"
#include "react/Event.h"
#include "react/Observer.h"
#include "react/ReactiveObject.h"

class Employee : public ReactiveObject<D>
{
public:
    VarSignalT<string>   Name    = MakeVar(string("Bob"));
    VarSignalT<int>      Salary  = MakeVar(3000);

    EventsT<int>         SalaryChanged = Monitor(Salary);
};
```

One potential use is to create synchronized observers with the resulting event stream:
``` C++
Employee bob;

Observe(
    bob.SalaryChanged,
    With(bob.Name),
    [] (int newSalary, const string& name) {
        std::cout << name << " now earns " << newSalary << std::endl;
    });
```

## Combining events and signals

``` C++
#include "react/Signal.h"
#include "react/Event.h"
#include "react/Observer.h"
#include "react/ReactiveObject.h"

class EventCounter : public ReactiveObject<D>
{
public:
    EventSourceT<>  Trigger = MakeEventSource();
    
    SignalT<int>    Counter =
        Iterate(Trigger, 0, [] (Token, int oldCount) {
            return oldCount + 1;
        });
};
```

``` C++
#include "react/Signal.h"
#include "react/Event.h"
#include "react/Observer.h"
#include "react/ReactiveObject.h"

class Sensor : public ReactiveObject<D>
{
public:
    EventSourceT<int>   Samples = MakeEventSource<int>();
    
    Signal<float>       Average =
        Fold(0., Samples, [] (float oldAvg, int sample) {
            return (oldAvg + sample) / 2.;
        });
};
```

# Details
TODO