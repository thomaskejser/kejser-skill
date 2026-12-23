---
name: design-rules
description: General design rules for code: ask before adding third-party libraries, no home-made lock-free structures, async work passed between states through queues, atomic-counter instrumentation, poll()/wait() APIs, and unbuffered direct I/O. Use whenever designing or writing code that adds a dependency, runs concurrently, measures itself, exposes a work-submission API, or does file I/O.
---

# Design rules

General design rules for code.

Related Skills: `kejser-code:code-style`, `kejser-code:design-process`

## 3rd Party Libraries

- Never pull in 3rd party libraries without prompting the user first
- Reduce external dependencies when possible
- Do not suggest pulling in libraries when only consuming a single function, copy over that function instead.

## Lock Free Programming

- Never invent lock free data structures unless explicitly prompted to
- Use either 3rd party libraries for lock free data structures or rely on published papers
  - Read the algorithms closely in these papers and do not attempt to modify without prompting user

## Async Programming

- Prefer async programming unless the problem is embarrassingly parallel and cleanly splittable between cores
- Do not create long, async, chained calls.
  Put work into queues instead.
- When transitioning between states, each state is entered via a queue.
  - The state pops the queue
  - The state is allowed to piggyback on the thread enqueuing to take work

## No background cleanup tasks

- Never defer work to a background task (for example, checkpoints or garbage collection)
- Instead: Have each piece of work either do the cleanup or contribute towards it
- Measure worst case cleanups and design to handle it

## Distributed Synchronisation

- Never invent distributed synchronisation primitives unless instructed to
  - This includes distributed locking as well as synchronous and asynchronously replicated storage
- Instead: Rely on libraries that have already had extensive testing

## Minimise use of Microservices

- Prefer separation via libraries over separation over process boundaries
- Only add microservices when it aids scaling (by allowing multiple workers to collaborate)

## Bring the filter to the data

- When possible, have the service delivering data filter it before it leaves on the network
- Push down filtering as close as possible to storage

## Instrument

- Always instrument code to measure runtimes
- Instrumentation should use atomic counters
- If single atomics used for instrumentation show up in call traces - partition the counters (while avoiding shared cache lines)
- Use the OS clock if measurements are infrequent and a steady, low cost clock, if measurements are frequent
  - Profiling determines which ones to use

## Caching is a last resort

- Only add caches when the data layer has been fully tuned and more performance is still required

## Batch Operations and replies

- Minimise round trips by batching operations in one trip
- Have response values from services provide meaningful information that can save the caller future round trip.

## GPRC as the protocol

- When communicating over the network, use GRPC

## Poll and Wait

- Design high speed libraries so consumers can submit work and then either `poll()` or `wait()` for that work to be completed.
- When calling `wait()`, the caller supplies a callback.
- `poll()` returns immediately with either data or an indication that data is not yet ready.

## I/O

- Use `O_DIRECT` on Linux and `FILE_FLAG_NO_BUFFERING` on Windows
- If benchmarking programs that benefit from file system cache, clear this cache before starting each benchmark
- Benchmark I/O subsystems with `fio`
- Avoid designs that create thousands of files in a single directory, build a hierarchy instead

## Avoid raw types in interfaces

- Interface functions and methods should generally have arguments typed as structs or typedefs
- The name of the type serves as a check for the compiler and documentation to the user
- Only use raw types when it is obvious what the type means
  - Example: strings for names
  - Integers for counting things

## Updating this skill

Don't edit this skill yourself.
Send the change to a running skill agent, as `kejser-code:skill-updates` describes.
The skill agent replaces the matching _TBD_ bullet with the concrete rule and moves it into the settled sections.
