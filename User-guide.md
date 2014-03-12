```C++
using std::decay;
using std::enable_if;

template
<
	typename Domain,
	typename V,
	typename S = decay<V>::type,
	class = enable_if<! IsSignalT<Domain,S>::value>::type
>
RVarSignal<Domain,S> MakeVar(V&& value);

template
<
	typename Domain,
	typename V,
	typename S = decay<V>::type,
	typename TInner = S::ValueT,
	class = enable_if<IsSignalT<Domain,S>::value>::type
>
RVarSignal<Domain,RSignal<Domain,TInner>> MakeVar(V&& value);
```

Example:
```C++
REACTIVE_DOMAIN(MyDomain);

auto var1 = MyDomain::MakeVar(10);
auto var2 = MyDomain::MakeVar(20);

auto c = var1 + var2;

Observe(c, [] (int c) { /* c changed /* };
```

### Signals

### Event streams

### Transactions

### Propagation engines