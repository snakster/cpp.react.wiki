Non-member functions
--------------------

### Fold
``` C++
template
<
	typename D,
	typename V,
	typename E,
	typename F,
	typename S = std::decay<V>::type
>
Signal<D,S> Fold(V&& init, const Events<D,E>& events, F&& func);
```

### Iterate
``` C++
template
<
	typename D,
	typename V,
	typename E,
	typename F,
	typename S = std::decay<V>::type
>
Signal<D,S> Fold(V&& init, const Events<D,E>& events, F&& func);
```

### Hold
``` C++
template
<
	typename D,
	typename V,
	typename T = std::decay<V>::type
>
Signal<D,T> Hold(V&& init, const Events<D,T>& events);
```

### Snapshot
``` C++
template
<
	typename D,
	typename S,
	typename E
>
Signal<D,S> Snapshot(const Signal<D,S>& target, const Events<D,E>& trigger);
```

### Monitor
``` C++
template
<
	typename D,
	typename S
>
Events<D,S> Monitor(const Signal<D,S>& target);
```

### Pulse
``` C++
template
<
	typename D,
	typename S,
	typename E
>
Events<D,S> Pulse(const Signal<D,S>& target, const Events<D,E>& trigger);
```

### Changed
``` C++
template
<
	typename D,
	typename S
>
Events<D,EventToken> Changed(const Signal<D,S>& target);
```

### ChangedTo
``` C++
template
<
	typename D,
	typename V,
	typename S = std::decay<V>::type
>
Events<D,EventToken> ChangedTo(const Signal<D,S>& target, V&& value);
```