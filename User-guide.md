```C++
template
<
	typename Domain,
	typename V,
	typename S = std::decay<V>::type,
	class = std::enable_if<
		! IsSignalT<Domain,S>::value>::type
>
auto MakeVar(V&& value)	-> RVarSignal<Domain,S>;

template
<
	typename Domain,
	typename V,
	typename S = std::decay<V>::type,
	typename TInner = S::ValueT,
	class = std::enable_if<
		IsSignalT<Domain,S>::value>::type
>
auto MakeVar(V&& value) -> RVarSignal<Domain,RSignal<Domain,TInner>>;
```

### Signals

### Event streams

### Transactions

### Propagation engines