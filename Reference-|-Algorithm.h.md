### Header
`#include "react/Algorithm.h"`

### Summary
Contains various reactive operations to combine and convert signals and events.

# Functions

#### Fold

###### Description
Computes signal value by iteratively combining the current value with values from an event stream.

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
<table>
	<tr>
		<td> init </td>
		<td> The initial signal value. </td>
	</tr>
	<tr>
		<td> events </td>
		<td> The events to be folded.</td>
	</tr>
	<tr>
		<td> func </td>
		<td> The combination function. Signature must be equivalent to <code>S func(const S& currentValue, const E& event)</code>. </td>
	</tr>
</table>

#### Iterate

###### Description
Computes signal value by transforming the current value for every received event. Unlike `Fold`, the values of the events are irrelevant.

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
Signal<D,S> Iterate(V&& init, const Events<D,E>& trigger, F&& func);
```

###### Parameters
<table>
	<tr>
		<td> init </td>
		<td> The initial signal value. </td>
	</tr>
	<tr>
		<td> trigger </td>
		<td> The trigger events. </td>
	</tr>
	<tr>
		<td> func </td>
		<td> The iteration function. Signature must be equivalent to <code>S func(const S& currentValue)</code>. </td>
	</tr>
</table>

#### Hold

###### Description
Creates a signal that holds on to the most recent event.

###### Syntax
``` C++
template
<
	typename D,
	typename V,
	typename T = std::decay<V>::type
>
Signal<D,T> Hold(V&& init, const Events<D,T>& events);
```

###### Parameters
<table>
	<tr>
		<td> init </td>
		<td> The initial signal value. </td>
	</tr>
	<tr>
		<td> events </td>
		<td> Hold most recent event from this event stream. </td>
	</tr>
</table>

#### Snapshot

###### Description
Creates a signal which is set to current value of other signal whenever an event is received.

###### Syntax
``` C++
template
<
	typename D,
	typename S,
	typename E
>
Signal<D,S> Snapshot(const Signal<D,S>& target, const Events<D,E>& trigger);
```

###### Parameters
<table>
	<tr>
		<td> target </td>
		<td> The other signal. </td>
	</tr>
	<tr>
		<td> trigger </td>
		<td> The trigger events. </td>
	</tr>
</table>

#### Monitor

###### Description
Creates an event stream that emits changed values of target signal.

###### Syntax
``` C++
template
<
	typename D,
	typename S
>
Events<D,S> Monitor(const Signal<D,S>& target);
```

###### Parameters
<table>
	<tr>
		<td> target </td>
		<td> The monitored signal. </td>
	</tr>
</table>

#### Pulse

###### Description
Creates an event stream that emits the current value of a given signal whenever an event is received. The values of the received events are irrelevant.

###### Syntax
``` C++
template
<
	typename D,
	typename S,
	typename E
>
Events<D,S> Pulse(const Signal<D,S>& target, const Events<D,E>& trigger);
```

###### Parameters
<table>
	<tr>
		<td> target </td>
		<td> The signal whose value is emitted. </td>
	</tr>
	<tr>
		<td> trigger </td>
		<td> The event stream that triggers the pulses. </td>
	</tr>
</table>

#### Changed

###### Description
Creates a token stream that emits when signal was changed.

###### Syntax:
``` C++
template
<
	typename D,
	typename S
>
Events<D,EventToken> Changed(const Signal<D,S>& target);
```

###### Parameters
<table>
	<tr>
		<td> target </td>
		<td> The monitored signal. </td>
	</tr>
</table>

#### ChangedTo

###### Description
Creates a token stream that emits when signal was changed to given value.

###### Syntax
``` C++
template
<
	typename D,
	typename V,
	typename S = std::decay<V>::type
>
Events<D,EventToken> ChangedTo(const Signal<D,S>& target, V&& value);
```

###### Parameters
<table>
	<tr>
		<td> target </td>
		<td> The monitored signal. </td>
	</tr>
	<tr>
		<td> value</td>
		<td> The tested value. Must be comparable to value of S with `==`. </td>
	</tr>
</table>