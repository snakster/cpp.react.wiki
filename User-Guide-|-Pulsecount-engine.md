* [Motivation](#motivation)
* [Usage](#usage)
* [Details](#details)
  - [Concept](#concept)
  - [Update policies](#update-policies)
  - [Issues](#issues)

# Motivation
The _Pulsecount_ engine supports parallel updating and aims to maximize utilization. Unlike parallel toposort, it allows independent progress in unrelated regions of the graph, at the cost of additional synchronization overhead. 

# Usage
The basic class template is `PulsecountEngine<mode_tag>`. The following modes are supported:

Mode tag            | Parallel updating | Concurrent input  | Concurrent turns
:-------------------|:------------------|:------------------|:--------------
parallel            | Yes               | No                | No
parallel_queue      | Yes               | Yes               | No

# Details
## Concept
The graph is traversed in parallel by forking on multiple outgoing edges and joining on multiple incoming edges.

## Algorithm
TODO