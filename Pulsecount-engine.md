Contents
========

* [Motivation](#motivation)
* [Usage](#usage)
* [Details](#details)
  - [Concept](#concept)
  - [Update policies](#update-policies)
  - [Issues](#issues)

Motivation
==========



Usage
=====

### Synopsis
``` C++
#include "react/engine/PulsecountEngine.h"
```
``` C++
namespace react
{
	// Update policy tags
	struct parallel;
	struct parallel_queue;

	// Engines
	template <typename UpdatePolicy>
	class PulsecountEngine;

	// Multi-threaded parallel updating
	template <> class PulsecountEngine<parallel>;

	// Queuing of input from multiple threads
	template <> class PulsecountEngine<parallel_queue>;
}
```