* [Motivation](#motivation)
* [Usage](#usage)
* [Details](#details)
  - [Concept](#concept)
  - [Update policies](#update-policies)
  - [Issues](#issues)

Motivation
==========

The _Pulsecount_ engine supports parallel updating and aims to maximize utilization. Unlike parallel toposort, it allows independent progress in unrelated regions of the graph, at the cost of additional synchronization overhead. 

Usage
=====

### Synopsis
``` C++
#include "react/engine/PulsecountEngine.h"
```
``` C++
namespace react
{
	// Multi-threaded parallel updating
	class PulsecountEngine<parallel>;

	// Queuing of input from multiple threads
	class PulsecountEngine<parallel_queue>;
}
```

Details
=======

## Concept
The graph is traversed in parallel by forking on multiple outgoing edges and joining on multiple incoming edges.

## Algorithm
TODO