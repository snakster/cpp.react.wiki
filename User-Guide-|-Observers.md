* [Motivation](#motivation)
* [Tutorials](#tutorials)
  - [Using subject-bound observers](#using-subject-bound-observers)
  - [Detaching observers manually](#detach-observers-manually)
  - [Using scoped observers]](#using-scoped-observers)
  - [Observing temporary reactives]](#observing-temporary-reactives)
* [Details](#details)

# Motivation
Observers allow to execute imperative actions in reaction to events, including value changes of signals.
A central point of interest is how the lifetime of these observers is controlled.
It should be possible to have explicit control over how long these observers remain active.
On the other hand, this should not extend to the point where failing to attach an observer manually results in a resource leak.

# Tutorials

The following tutorials use this domain definition:
``` C++
#include "react/Domain.h"
```
``` C++
REACTIVE_DOMAIN(D);
```

## Using subject-bound observers

Tutorials in the previous sections already showed, that by default, observers are attached to the lifetime of the observed subject.
Here's another demonstration of this behaviour:
``` C++
#include "react/Event.h"

void testFunc()
{
    auto trigger = D::MakeEventSource();

    Observe(trigger, [] {
        // ...
    });
}
```
After leaving `testFunc`, `trigger` gets destroyed.
This also automatically detaches and destroyes the observer as well.

It's possible to detach all observers from a subject with `DetachAllObservers`.

In some cases, that's all the control we need.
As an example, we create a simple callback registry that collects functions and executes them once when triggered:
``` C++
#include "react/Event.h"
#include "react/Observer.h"

class DelayedExecutor
{
public:
    template <typename F>
    ScheduleForExecution(F&& func)
    {
        Observe(trigger_, std::foward<F>(func));
    }

    void Execute()
    {
        trigger_.Emit();
        DetachAllObservers(trigger_);
    }

private:
    EventSourceT<>    trigger_ = MakeEventSource();
};
```

## Detaching observers manually

``` C++
#include "react/Event.h"
#include "react/Observer.h"

void testFunc()
{
    auto trigger = D::MakeEventSource();

    D::ObserverT obs = Observe(trigger, [] {
        std::cout << "Triggered!" << std::endl;
    });

    trigger.Emit(); // output: Triggered!

    obs.Detach();

    trigger.Emit(); // no output
}
```

## Using scoped observers

``` C++
#include "react/Event.h"
#include "react/Observer.h"

void testFunc()
{
    auto trigger = D::MakeEventSource();

    // Start inner scope
    {
        D::ScopedObserverT scopedObs
        {
            Observe(trigger, [] {
                std::cout << "Triggered!" << std::endl;
            })
        };

        trigger.Emit(); // output: Triggered!
    }
    // End inner scope

    trigger.Emit(); // no output
}
```
``` C++
auto obs = Observe(trigger, [] { /* ... */ });

D::ScopedObserverT scopedObs{ std::move(obs) };
```

## Observing temporary reactives

Consider the following case, where we create a merged event stream of two sources specifically for the purpose of being passed as an argument to `Observe`:
``` C++
#include "react/Event.h"
#include "react/Observer.h"

void testFunc()
{
    auto e1 = D::MakeEventSource();
    auto e2 = D::MakeEventSource();

    Observe(e1 | e2, [] {
        std::cout << "Triggered!" << std::endl;
    });

    e1.Emit(); // no output
    e2.Emit(); // no output
}
```
The reason this prints no output is that the lifetime of the observer is attached to the subject, which in this case is a temporary value.
Since nobody takes ownership of `e1 | e2`, it'll be destroyed immediately after the call. This can be prevented in two ways:

#### Method 1
``` C++
auto merged = e1 | e2;

Observe(merged, [] {
    std::cout << "Triggered!" << std::endl;
});

e1.Emit(); // output: Triggered!
e2.Emit(); // output: Triggered!
```
`e1 | e2` is no longer temporary and as long as `merged` exists, the observer will exist.

#### Method 2
``` C++
auto obs = Observe(e1 | e2, [] {
    std::cout << "Triggered!" << std::endl;
});

e1.Emit(); // output: Triggered!
e2.Emit(); // output: Triggered!
```
Here we utlize the fact that while `ObserverT` exists, it takes shared ownership of its subject.


# Details
TODO