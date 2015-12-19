# Introduction

Swift currently lacks a task-based concurrency model. At the moment, one must
use threads or task queues provided by the operating system, but this only goes
so far. Race conditions are still possible because the operating system cannot
enforce trivial correctness that only the language can and should solve. This
project is an attempt at modeling task-based concurrency at the language level.
For historical reasons, this feature is called "Actors" (see miscellaneous).

## Goals

* No new paradigm — Task-based concurrency has been done "by hand" for decades
  now. The design patterns are well established.
* Familiar — Actors should feel like classes, albeit with a different member
  access policy.
* Easy — Converting acyclic classes to actors should be straightforward, if not
  mechanical.
* Safe — Beyond ensuring that code cannot read or write data without holding a
  lock, the language and standard library should make writing deadlock free
  code feel natural. The same goes for lock ordering.
* Simple — Actors do not need all of the complexity that Unix processes and
  threads provide.
* Efficient — The design must map down to obvious hardware primitives,
  including transactional memory.

## Non-goals

* Data-level parallelism. See SIMD, OpenCL, etc.
* Concurrent containers. A generic actor wrapping a container is probably
  sufficient for most scenarios.
* Cache-coherent NUMA — This is not urgent. It complicates the design, because
  actors must be assigned to nodes.
* Non-cache-coherent NUMA — This feels possible, but requires too much
  speculation right now.

#### Miscellaneous

The name "Actors" comes with a lot of
[baggage](http://en.wikipedia.org/wiki/Actor_model), but so do a lot of other
names. Suggestions are appreciated. At some point, we'll have actor-local
actors/classes, and we'll need a name for these too. Actor-local actors/classes
cannot escape the actor they are created in, and therefore can be more
efficient than classes as they are defined today.
