Example:
```C++
using namespace std;
using namespace react;

REACTIVE_DOMAIN(MyDomain);

auto width  = MyDomain::MakeVar(1);
auto height = MyDomain::MakeVar(2);
auto depth  = MyDomain::MakeVar(3);

auto area   = width * height;
auto volume = area * depth;

cout << "area: "   << area()   << endl; // => area: 2
cout << "volume: " << volume() << endl; // => volume: 6

width <<= 10;

cout << "area: "   << area()   << endl; // => area: 20
cout << "volume: " << volume() << endl; // => volume: 60
```

```C++
Observe(area  , [] (int newArea)   { cout << "area changed: "   << newArea   << endl; };
Observe(volume, [] (int newVolume) { cout << "volume changed: " << newVolume << endl; };

height <<= 20;
```

Reference:
```C++
using std::decay;
using std::enable_if;

template
<
	typename Domain,
	typename V,
	typename S = decay<V>::type,
	class = enable_if<
		! IsSignalT<Domain,S>::value>::type
>
RVarSignal<Domain,S> MakeVar(V&& value);

template
<
	typename Domain,
	typename V,
	typename S = decay<V>::type,
	typename TInner = S::ValueT,
	class = enable_if<
		IsSignalT<Domain,S>::value>::type
>
RVarSignal<Domain,RSignal<Domain,TInner>> MakeVar(V&& value);
```
### Signals

### Event streams

### Transactions

### Propagation engines