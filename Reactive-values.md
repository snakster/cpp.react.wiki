This library provides two basic reactive value types: [_Signals_]() and [_Events_]().


* [_Observers_](), defined in `react/Observer.h`.

#### Example code
``` C++
REACTIVE_DOMAIN(D);
VarSignal a = D::MakeVar(...);
VarSginal b = D::MakeVar(...);
VarSginal c = D::MakeVar(...);
Signal    x = (a + b) * c;
```

| Dataflow graph |
|----------------|
| <img src="images/reactives1.png" alt="Drawing" width="200px" /> |

| Reference graph |
|-----------------|
| <img src="images/reactives2.png" alt="Drawing" width="300px" /> |