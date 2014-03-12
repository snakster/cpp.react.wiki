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

### Signals

### Event streams

### Transactions

### Propagation engines