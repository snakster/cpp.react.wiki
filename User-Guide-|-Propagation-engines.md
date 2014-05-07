##### Single-threaded
* ToposortSTEngine

##### Multi-threaded
* ToposortEngine: Nodes on the same level are updated in parallel
* ToposortO1Engine: Experimental support for pipelining of concurrent turns
* FloodingEngine: Greedy parallelization with redundant updates
* ELMEngine: Parallel updating similar to ELM
* PulseCountEngine: Parallel updating that marks reachable nodes
* SourceSetEngine: Parallel updatding similar to SID-UP