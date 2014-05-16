* [Motivation](#motivation)
* [Tutorials](#tutorials)
  - [Holding the most recent event](#holding-the-most-recent-event)
  - [Monitoring signal changes](#monitoring-signal-changes)
  - [Combining events and signals](#combining-events-and-signals)
* [Details](#details)

# Motivation
To be able to tackle complex tasks with signals and events, more reactive operations are required. These include:

* Transformations between signals and events;
* Mechanisms to incrementally change signal state.

# Tutorials

The following tutorials use this domain definition:
``` C++
#include "react/Domain.h"
```
``` C++
REACTIVE_DOMAIN(D);
```

## Holding the most recent event

``` C++
#include "react/Signal.h"
#include "react/Event.h"
#include "react/Observer.h"
#include "react/ReactiveObject.h"

class Sensor : public ReactiveObject<D>
{
public:
    EventSourceT<int>   Samples     = MakeEventSource<int>();
    Signal<int>         LastSample  = Hold(Samples);
};
```
``` C++
Sensor mySensor;

mySensor.LastSample.Observe([] (int v) {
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

## Monitoring signal changes

Observers allow to apply side-effects in reaction to signal changes, but what if these change events should be processed in the reactive system instead?
For this purpose, we use `Monitor` to generate an event stream of changes:
``` C++
#include "react/Signal.h"
#include "react/Event.h"
#include "react/Observer.h"
#include "react/ReactiveObject.h"

class Employee : public ReactiveObject<D>
{
public:
    VarSignal<string>   Name    = MakeVar(string("Bob"));
    VarSignal<int>      Salary  = MakeVar(3000);

    Events<int>         SalaryChanged = Monitor(Salary);
};
```

One potential use is to create synchronized observers with the resulting event stream:
``` C++
Employee bob;

Observe(
    bob.SalaryChanged,
    [] (int newSalary, const string& name) {
        std::cout << name << " now earns " << newSalary << std::endl;
    },
    bob.Name);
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
    
    Signal<int>     Counter =
        Iterate(0, Trigger, [] (int oldCount) {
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