# Contents
* [Usage](#usage)
* [Details](#details)
  - [Concept](#concept)
  - [Update policies](#update-policies)


Usage
=====

### Synopsis
``` C++
#include "react/engine/ToposortEngine.h"
```
``` C++
namespace react
{
	// Update policy tags
	struct sequential;
	struct sequential_queue;
	struct parallel;
	struct parallel_queue;
	struct parallel_pipeline;

	// Engines
	template <typename UpdatePolicy>
	class ToposortEngine;

	// Single-threaded sequential updating
	template <> class ToposortEngine<sequential>;

	// Multi-threaded parallel updating
	template <> class ToposortEngine<parallel>;

	// Queuing of input from multiple threads
	template <> class ToposortEngine<sequential_queue>;
	template <> class ToposortEngine<parallel_queue>;

	// Pipelining of input from multiple threads (experimental)
	template <> class ToposortEngine<parallel_pipeline>;
}
```
### Example
``` C++
#include "react/Signal.h"
#include "react/engine/ToposortEngine.h"

using namespace react;

void main()
{
    // Sequential
    {
        REACTIVE_DOMAIN(D, ToposortEngine<sequential>);

        auto a = D::MakeVar(1);
        auto b = D::MakeVar(2);
        auto c = D::MakeVar(3);

        auto x = (a + b) * c;

        b <<= 20;
    }

    // Parallel
    {
        REACTIVE_DOMAIN(D, ToposortEngine<parallel>);

        auto in = D::MakeVar(0);

        auto op1 = in ->* [] (int in)
        {
            int result = in /* Costly operation #1 */;
            return result;
        };

        auto op2 = in ->* [] (int in)
        {
            int result = in /* Costly operation #2 */;
            return result;
        };

        auto out = op1 + op2;

        // op1 and op2 can be recalculated in parallel
        in <<= 123456789;
    }

    // Queuing
    {
        REACTIVE_DOMAIN(D, ToposortEngine<sequential_queue>);

        auto a = D::MakeVar(1);
        auto b = D::MakeVar(2);
        auto c = D::MakeVar(3);

        auto x = (a + b) * c;

        // Thread-safe input from multiple-threads (note: unspecified order)
        std::thread t1{ [&] { a <<= 10; } };
        std::thread t2{ [&] { b <<= 100; } };
        std::thread t3{ [&] { c <<= 1000; } };
        std::thread t4{ [&] { a <<= 10000; } };

        t1.join();
        t2.join();
        t3.join();
        t4.join();
    }
}
```

Details
=======

## Concept
The toposort engine uses a topological sorting to order node updates. Each node is assigned a level, which is the maximum level of its predecessors plus 1. Nodes without any predecessors are at level 0.

This figure shows how the update propagation proceeds in level iterations after a node has been changed:

<img src="images/toposort1.png" alt="Drawing" width="75%"/>

## Update policies

### Sequential
##### Algorithm
```
Q = Successors of changed input nodes

While Q is not empty:
  P = {}
  Find minimum level m in Q
  Move nodes with level m from Q to P
  Update nodes in P
  Add successors of changed nodes to Q
```

### Parallel
##### Algorithm
```
Q[t] = Successors of changed input nodes

While any Q[t] is not empty:
  P = {}
  Find global minimum level m over all Q[t]
  Move nodes with level m from each Q[t] to P
  Map nodes in P to tasks and update them in parallel
  Add successors of changed nodes to Q[t]
```
##### Task mapping
<img src="images/toposort2.png" alt="Drawing" width="50%" />