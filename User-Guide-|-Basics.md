#### Example code
``` C++
REACTIVE_DOMAIN(D);
VarSignal a = D::MakeVar(...);
VarSginal b = D::MakeVar(...);
VarSginal c = D::MakeVar(...);
Signal    x = (a + b) * c;
```

| Dataflow graph | Reference graph |
|----------------|-----------------|
| <img src="images/reactives1.png" alt="Drawing" width="250px" /> | <img src="images/reactives2.png" alt="Drawing" width="350px" /> |