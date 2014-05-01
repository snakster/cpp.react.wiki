Contents
========

* [Motivation](#motivation)
* [Usage](#usage)
* [Details](#details)
  - [Concept](#concept)
  - [Sequential algorithm](#sequential-algorithm)
  - [Parallel algorithm](#sequential-algorithm)
  - [Issues](#issues)

Motivation
==========

Toposort is the strategy used by many reactive programming implementations to ensure that no node is updated before any successors that would be updated in the same turn. It is the primary (and only) engine for single-threaded updating, but supports parallel updates as well.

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

<img src="images/toposort1.png" alt="Drawing" width="65%"/>

## Sequential algorithm
Sequential toposort executes updates in the same thread that triggered the input. It can be implemented with a priority queue that's ordered by node level, but to reduce the number of swaps, we use the following algorithm:
```
Q = Successors of changed input nodes

While Q is not empty:
  P = {}
  Find minimum level m in Q
  Move nodes with level m from Q to P
  Update nodes in P
  Add successors of changed nodes to Q
```
`Q` contains all nodes that are scheduled to be updated eventually. `P` contains all nodes with the same level that are to be updated next. Selecting and moving nodes from `Q` to `P` can be done efficiently by partitioning `Q`, which only has to be done once per iteration.

## Parallel algorithm
Parallel toposort allows to update nodes on the same level in parallel, i.e. by doing a `parallel_for` over `P`. This means that multiple threads might add successors of changed nodes to `Q`. To avoid contention, a thread-local data structure holds a buffer `Q[t]` and keeps track of its own minimum level. The algorithm is summarized here:
```
Q[t] = Successors of changed input nodes

While any Q[t] is not empty:
  P = {}
  Find global minimum level m over all Q[t]
  Move nodes with level m from each Q[t] to P
  Map nodes in P to tasks and update them in parallel
  Add successors of changed nodes to Q[t]
```
The `parallel_for` over `P` maps the total range of nodes to tasks based on node weights, which indicates how computationally expensive their update is. The range is recursively split as shown in this example:

<img src="images/toposort2.png" alt="Drawing" width="50%" />

This also means that if a range does not exceed a certain weight threshold and is thus not splittable, there is no need to spawn additional tasks.

## Issues

Parallel toposort can only advance to the next level after all updates of the current level are done. This can introduce unnecessary waiting, which results in sub-optimal parallel utilization. The following example shows this:

<img src="images/toposort3.png" alt="Drawing" width="150px"/>

`op2` represents a computationally expensive operation, while `op1` finishes quickly. Nonetheless, the successor of `op1` can not be updated unless `op2` has completed as well, even though there's no dependency relation between the two.