### Header
`#include "react/Signal.h"`

### Summary
Contains the signal template classes and functions.

* [Classes](#classes)
  - [Signal](#signal)
  - [VarSignal](#varsignal)
  - [TempSignal](#tempsignal)
* [Functions](#functions)
  - [MakeVar](#makevar)
  - [MakeSignal](#makesignal)
  - [Flatten](#flatten)
* [Operators](#operators)

# Classes

## Signal

###### Description
An instances of this class acts as a proxy to a signal node.
It takes shared ownership of the node, so while it exists, the node will not be destroyed.
Copy, move and assignment semantics are similar to `std::shared_ptr`.

###### Synopsis
``` C++
namespace react
{
    template
    <
        typename D,
        typename S
    >
    class Signal
    {
    public:
        using ValueT = S;

        // Constructor
        Signal();
        Signal(const Signal&);
        Signal(Signal&&);

        // Assignment
        Signal& operator=(const Signal&);
        Signal& operator=(Signal&& other);

        // Tests if two Signal instances are equal
        bool Equals(const Signal& other) const;

        // Tests if this instance is linked to a node
        bool IsValid() const;

        // Returns the current signal value
        const S& Value() const;
        const S& operator()() const;

        // Equivalent to react::Flatten(*this)
        S Flatten() const;
    };
}
```

### Template parameters
<table>
<tr>
<td>S</td>
<td>Signal value type. Aliased as member type <code>ValueT</code>.</td>
</tr>
</table>

### Member functions

#### (Constructor)
###### Syntax
``` C++
Signal();                    // (1)
Signal(const Signal& other); // (2)
Signal(Signal&& other);      // (3)
```
###### Semantics
(1) Creates an invalid signal that is not linked to a signal node.

(2) Creates a signal that links to the same signal node as `other`.

(3) Creates a signal that moves shared ownership of the signal node from `other` to `this`.
As a result, `other` becomes invalid.

#### Equals
###### Syntax
``` C++
bool Equals(const Signal& other) const;
```

###### Semantics
Returns true, if both `this` and `other` link to the same signal node.
This function is used to compare two signals, because `==` is used as a combination operator instead.

#### IsValid
###### Syntax
``` C++
bool IsValid() const;
```

###### Semantics
Returns true, if `this` is linked to a signal node.

#### Value, operator `()`
###### Syntax
``` C++
const S& Value() const;
const S& operator()() const;
```

###### Semantics
Returns a const reference to the current signal value.

#### Flatten
###### Syntax
``` C++
template <class = std::enable_if<IsReactive<S>::value>::type>
S Flatten() const;
```

###### Semantics
Semantically equivalent to the respective free function in namespace `react`.

## VarSignal

###### Description
A variable signal extends the immutable `Signal` interface with functions that support imperative value input.

###### Synopsis
``` C++
namespace react
{
    template
    <
        typename D,
        typename S
    >
    class VarSignal : public Signal<D,S>
    {
    public:
        // Constructor
        VarSignal();
        VarSignal(const VarSignal&);
        VarSignal(VarSignal&&);

        // Assignment
        VarSignal& operator=(const VarSignal&);
        VarSignal& operator=(VarSignal&& other);

        // Set new signal value
        void Set(const S& newValue);
        void Set(S&& newValue);

        // Operator version of Set
        const VarSignal& operator<<=(const S& newValue);
        const VarSignal& operator<<=(S&& newValue);
    };
}
```

### Member functions

#### (Constructor)
Analogously defined to constructor of [Signal](#signal).

#### Set
###### Syntax
``` C++
void Set(const S& newValue) const;
void Set(S&& newValue) const;
```

###### Semantics
Set the the signal value of the linked variable signal node to `newValue`. If the old value equals the new value, the call has no effect.

Furthermore, if `Set` was called inside of a transaction function, it will return after the changed value has been set and change propagation is delayed until the transaction function returns.
Otherwise, propagation starts immediately and `Set` blocks until it's done.

#### Operator `<<=`
###### Syntax
``` C++
const VarSignal& operator<<=(const S& newValue);
const VarSignal& operator<<=(S&& newValue);
```

###### Semantics
Semantically equivalent to `Set`.

## TempSignal

###### Description
This class exposes additional type information of the linked node, which enables r-value based node merging at compile time.
`TempSignal` is usually not used as an l-value type, but instead implicitly converted to `Signal`.

###### Synopsis
``` C++
namespace
{
    template
    <
        typename D,
        typename S,
        typename TOp
    >
    class TempSignal : public Signal<D,S>
    {
    public:
        // Constructor
        TempSignal();
        TempSignal(const TempSignal&);
        TempSignal(TempSignal&&);

        // Assignment
        TempSignal& operator=(const TempSignal&);
        TempSignal& operator=(TempSignal&& other);
    };
}
```

### Member functions

#### (Constructor)
Analogously defined to constructor of [Signal](#signal).

# Functions

###### Synopsis
``` C++
namespace react
{
    //Creates a new variable signal
    VarSignal<D,S> MakeVar(V&& init);

    // Creates a signal as a function of other signals
    TempSignal<D,S,/*unspecified*/>
        MakeSignal(F&& func, const Signal<D,TValues>& ... args);

    // Creates a new signal by flattening a signal of a signal
    Signal<D,T> Flatten(const Signal<D,Signal<D,T>>& other);
} 
```

#### MakeVar
###### Syntax
``` C++
template
<
    typename D,
    typename V,
    typename S = decay<V>::type,
>
VarSignal<D,S> MakeVar(V&& init);
```

###### Semantics
Creates a new variable signal node and links it to the returned `VarSignal` instance.

###### Graph
<img src="images/flow_makevar.png" alt="Drawing" width="250px"/>

#### MakeSignal
###### Syntax
``` C++
template
<
    typename D,
    typename F,
    typename ... TValues,
    typename S = result_of<F(TValues...)>::type
>
TempSignal<D,S,/*unspecified*/>
    MakeSignal(F&& func, const Signal<D,TValues>& ... args);
```

###### Semantics
Creates a new signal node with value `v = func(args.Value(), ...)`.
This value is set on construction and updated when any `args` have changed.

###### Graph
<img src="images/flow_makesignal.png" alt="Drawing" width="150px"/>

#### Flatten
###### Syntax
``` C++
template
<
    typename D,
    typename T
>
Signal<D,T> Flatten(const Signal<D,Signal<D,T>>& other);
```

###### Semantics
TODO

###### Graph
<img src="images/flow_flatten.png" alt="Drawing" width="400px"/>

# Operators

###### Synopsis
``` C++
namespace react
{
    //
    // Overloaded unary operators
    //      Arithmetic:     +   -   ++  --
    //      Bitwise:        ~
    //      Logical:        !
    //

    // OP <Signal>
    TempSignal<D,S,/*unspecified*/>
        OP(const TSignal& arg)

    // OP <TempSignal>
    TempSignal<D,S,/*unspecified*/>
        OP(TempSignal<D,TVal,/*unspecified*/>&& arg);

    //
    // Overloaded binary operators
    //      Arithmetic:     +   -   *   /   %
    //      Bitwise:        &   |   ^
    //      Comparison:     ==  !=  <   <=  >   >=
    //      Logical:        &&  ||
    //
    // NOT overloaded:
    //      Bitwise shift:  <<  >>
    //


    // <Signal> BIN_OP <Signal>
    TempSignal<D,S,/*unspecified*/>
        BIN_OP(const TLeftSignal& lhs, const TRightSignal& rhs)

    // <Signal> BIN_OP <NonSignal>
    TempSignal<D,S,/*unspecified*/>
        BIN_OP(const TLeftSignal& lhs, TRightVal&& rhs);

    // <NonSignal> BIN_OP <Signal>
    TempSignal<D,S,/*unspecified*/>
        BIN_OP(TLeftVal&& lhs, const TRightSignal& rhs);

    // <TempSignal> BIN_OP <TempSignal>
    TempSignal<D,S,/*unspecified*/>
        BIN_OP(TempSignal<D,TLeftVal,/*unspecified*/>&& lhs,
               TempSignal<D,TRightVal,/*unspecified*/>&& rhs);

    // <TempSignal> BIN_OP <Signal>
    TempSignal<D,S,/*unspecified*/>
        BIN_OP(TempSignal<D,TLeftVal,/*unspecified*/>&& lhs,
               const TRightSignal& rhs);

    // <Signal> BIN_OP <TempSignal>
    TempSignal<D,S,/*unspecified*/>
        BIN_OP(const TLeftSignal& lhs,
               TempSignal<D,TRightVal,/*unspecified*/>&& rhs)

    // <TempSignal> BIN_OP <NonSignal>
    TempSignal<D,S,/*unspecified*/>
        BIN_OP(TempSignal<D,TLeftVal,/*unspecified*/>&& lhs,
               TRightVal&& rhs);

    // <NonSignal> BIN_OP <TempSignal>
    TempSignal<D,S,/*unspecified*/>
        BIN_OP(TLeftVal&& lhs,
               TempSignal<D,TRightVal,/*unspecified*/>&& rhs);
}
```