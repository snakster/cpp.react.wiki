* [Motivation](#motivation)
* [Tutorials](#tutorials)
  - [Using signals as class members](#using-signals-as-class-members)
* [Details](#details)

# Motivation
The tutorials in the [Event]() and [Signal]() guides defined reactives in a global context,
but in practice the predominant use case should be defining them as class members.
There is nothing fundamentally different about that.

# Tutorials

All following tutorials assume this domain definition:
``` C++
#include "react/Domain.h"
```
``` C++
REACTIVE_DOMAIN(D);
```

## Using signals as class members

We revisit the initial example from the Signal guide:
``` C++
#include "react/Signal.h"

class Shape
{
public:
    D::VarSignalT  width   = D::MakeVar(0);
    D::VarSignalT  height  = D::MakeVar(0);

    D::SignalT     size    = width * height;
};
```

Qualifying the domain name before every type and function can be annoying.
Inside of class definitions, it can be avoided:
``` C++
#include "react/Signal.h"
#include "react/ReactiveObject.h"

class Shape : public ReactiveObject<D>
{
public:
    VarSignalT  width   = MakeVar(0);
    VarSignalT  height  = MakeVar(0);

    SignalT     size    = width * height;
};
```
By extending `ReactiveObject<D>`, the class inherits type aliases and wrapper functions for the given domain.
Providing these aliases is all `ReactiveObject` does.

We used C++11 in-class member initialization. Alternatively, we could've initialized the signals in the constructor:

``` C++
class Shape : public ReactiveObject<D>
{
public:
    VarSignalT  width;
    VarSignalT  height;
    SignalT     size;

    Shape() :
        width{ MakeVar(0) },
        height{ MakeVar(0) },
        size{ width * height }
    {}
};
```

For both variants, it's important to mind the initialization order:
``` C++
class Shape : public ReactiveObject<D>
{
public:
    VarSignalT  width;
    VarSignalT  height;
    SignalT     size;

    Shape() :
        // Things break because width and height are still unitialized at this point
        size{ width * height }, 
        width{ MakeVar(0) },
        height{ MakeVar(0) }
    {}
};
```


# Details

TODO