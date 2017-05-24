* Easy compose of any-size blocks as Lego
* "This was last time I wrote function that do X in env Y"
  * Connect MY service A to MY service B. Sync protocols. Ensure that all works.
  * Decide where code should be executed. Protocol. Start/restart/stop. Coordinator. Multithread management. Priority. Data locality. CPU cache hidden miss. Perf manual tuning.
  * Write OpenCL kernel
* Prototype and real deploy should be close. Hardware is cheap. Coding time is expensive.
* 80% performance can be reached using simple rules. Local microtuning is still possible.
  * Your data may not fit in your memory. Eat it piece-by-piece.
  * Know cost of operations in hardware (e.g. div, call+ret is expensive; branching, bank conflict on GPU is really bad)
  * Parallel, Async, Data oriented design is your friends.
* Single machine is not enough. Multithreading must have but it's only beginning.
* Single GPU is not enough. Managing multiple kernels on multiple GPU must be easy.
* 2+? level design.
  * Top level pipe scheme
  * May be some intermediate level
  * Low level implementation of blocks
* "Write once debug everywhere" is not bad. At last you "write once".
* 1-space change semantics should be avoided
>     # NOTE. This can't be reached now
>     a +b
>     a + b
>     a+b
>     
>     # NOTE. This is reachable by remove ? binary operator, remove a ? space syntax, and ban a? b func call.
>     a?b:c
>     a? b:c
>     a ? b:c
* Sync and async operations on top level design make no difference.
  * Let compiler decides how to implement it.
  * You can fix it in monitoring.
  * [LATER] You can fix it in special annotations.
* Blocks are not binded to some programming language. So theoretically is possible to do following:
  * FPGA firmware with existing pipeline
  * Generate board gerber files
* Generic operations e.g. filter, sort come separately but can be optimized in source block.
  * Some similar stuff Halide do. You have 2 parts of your code: what to do, how to do.
* NPE should be avoided by type inference.