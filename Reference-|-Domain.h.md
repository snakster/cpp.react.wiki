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
		typename S = std::decay<V>::type
	>
	static VarSignalT<S> MakeVar(V&& value);

	// Forward to react::MakeSignal
	template
	<
		typename F,
		typename ... TArgs,
		typename S = std::result_of<F(TArgs...)>::type
	>
	static TempSignal<D,S,/*unspecified*/>
		MakeSignal(F&& func, const SignalT<TArgs>& ... args);

	// Forward to react::MakeEventSource
	template <typename E>
	static EventSourceT<E> MakeEventSource();

	static EventSourceT<> MakeEventSource();

	// DoTransaction
	template <typename F>
	static void DoTransaction(F&& func);

	template <typename F>
	static void DoTransaction(TurnFlagsT flags, F&& func);

#ifdef REACT_ENABLE_LOGGING
	static EventLog& Log();
#endif
};
```

# Macros
#### REACTIVE_DOMAIN