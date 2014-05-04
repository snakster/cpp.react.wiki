### Header
`#include "react/Algorithm.h"`

### Summary
Contains reactive operations that combine signals and events.

# Functions
### Fold
###### Description
###### Syntax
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
###### Parameters
Name      | Description
:---------|:-----------
init      | Initial value of the signal.
events    | Source of events to be folded.
func      | Fold function. Must be implicitly convertible to `S(S,E)`.

### Iterate
###### Description:
###### Syntax:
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
###### Description:
###### Syntax:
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
###### Description:
###### Syntax:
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
###### Description:
###### Syntax:
``` C++
template
<
	typename D,
	typename S
>
Events<D,S> Monitor(const Signal<D,S>& target);
```

### Pulse
###### Description:
###### Syntax:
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
###### Description:
###### Syntax:
``` C++
template
<
	typename D,
	typename S
>
Events<D,EventToken> Changed(const Signal<D,S>& target);
```

### ChangedTo
###### Description:
###### Syntax:
``` C++
template
<
	typename D,
	typename V,
	typename S = std::decay<V>::type
>
Events<D,EventToken> ChangedTo(const Signal<D,S>& target, V&& value);
```