### Header
`#include "react/Algorithm.h"`

### Summary
Contains the base class for reactive domains and the macro to define them.

# Classes

## DomainBase

###### Description
This class contains the functionality for domains defined with `REACTIVE_DOMAIN`.

###### Synopsis
``` C++
<typename D>
class DomainBase
{
public:
	// Aliases for reactives of this domain
	template <typename S>
	using SignalT = Signal<D,S>;

	template <typename S>
	using VarSignalT = VarSignal<D,S>;

	template <typename E = EventToken>
	using EventsT = Events<D,E>;

	template <typename E = EventToken>
	using EventSourceT = EventSource<D,E>;

	using ObserverT = Observer<D>;

	using ReactiveLoopT = ReactiveLoop<D>;

	// Forward to react::MakeVar
	template
	<
		typename V,
		typename S = std::decay<V>::type,
		class = std::enable_if<
			!IsSignal<S>::value>::type
	>
	static auto MakeVar(V&& value)
		-> VarSignalT<S>;

	template
	<
		typename V,
		typename S = std::decay<V>::type,
		typename TInner = S::ValueT,
		class = std::enable_if<
			IsSignal<S>::value>::type
	>
	static auto MakeVar(V&& value)
		-> VarSignalT<SignalT<TInner>>;

	// Forward to react::MakeSignal
	template
	<
		typename F,
		typename ... TArgs,
		typename S = std::result_of<F(TArgs...)>::type
	>
	static auto MakeSignal(F&& func, const SignalT<TArgs>& ... args)
		-> TempSignal<D,S,/*unspecified*/>;

	// Forward to react::MakeEventSource
	template <typename E>
	static auto MakeSource()
		-> EventSourceT<E>;

	static auto MakeEventSource()
		-> EventSourceT<EventToken>;

	// DoTransaction
	template <typename F>
	static void DoTransaction(F&& func);

	template <typename F>
	static void DoTransaction(TurnFlagsT flags, F&& func);

#ifdef REACT_ENABLE_LOGGING
	static EventLog& Log();
#endif //REACT_ENABLE_LOGGING
};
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