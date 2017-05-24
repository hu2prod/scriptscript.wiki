# Sync
## 1-frame
Simplest example

    "hello world" | stdout
All scalars are implicitly wrapped into 1-length array, so previous code is equivalent to

    ["hello world"] | stdout

This code will have coffee-script equivalent
    
    for v in ["hello world"]
      console.log v

and can be optimized to

    console.log "hello world"

because we detected that frame count == 1
## Alias
You can use identifier for sources, sinks and intermediate connections. There are equivalent pipelines:


    src = "hello world"
    src | stdout

Same

    "hello world" | dst
    dst | stdout

## Split
You can make some calculation once and reuse it with alias

    gramm | (t)->t/1000 | kilogramm
    gramm | (t)->t/100000 | ton

You can code less with joined pipes. Here is split example

    gramm | (t)->t/1000 | kilogramm
          | (t)->t/100000 | ton

This can make your code 1 useless variable less.
## Clocking
Clocking is important for understanding how pipeline will be unrolled into sequentian code.
Let's try multiframe example

    [1,2,3] | stdout

This code will have coffee-script equivalent
    
    for v in [1,2,3]
      console.log v

We can add multiple functions. All functions by default accept 1 frame and produce 1 frame, so count frame in == count frame out.

    [1,2,3] | (t)->t+1 | stdout

This code will have coffee-script equivalent

    for v in [1,2,3]
      res2 = v+1
      console.log res2

Nothing special we just applied `(t)->t+1` to all elements in array (in pipeline terms to all frames in stream).
Let's meet reduce

    [1,2,3] | reduce0 0, (a,b)->a+b | stdout
    [1,2,3] | reduce0 0, (+) | stdout # same with syntax sugar


This code will have coffee-script equivalent

    reduce_accumulator1 = 0
    for v in [1,2,3]
      reduce_accumulator1 += v
    console.log reduce_accumulator1

Note that some code generated before main loop and some after. That's because initial pipeline has different frame count on different stages.

    [1,2,3] | reduce0 0, (a,b)->a+b | stdout
    # 3     | 3                   1 | 1

Things became more complex with split/join

    [1,2,3] | 
