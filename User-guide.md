```C++
template
<
	typename Domain,
	typename V,
	typename S = std::decay<V>::type,
	class = std::enable_if<
		! IsSignalT<Domain,S>::value>::type
>
RVarSignal<Domain,S> MakeVar(V&& value);

template
<
	typename Domain,
	typename V,
	typename S = std::decay<V>::type,
	typename TInner = S::ValueT,
	class = std::enable_if<
		IsSignalT<Domain,S>::value>::type
>
RVarSignal<Domain,RSignal<Domain,TInner>> MakeVar(V&& value);
```

### Signals

### Event streams

### Transactions

### Propagation engines