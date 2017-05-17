# Operators
* Excellent parallel
  * map
  * filter
* Good parallel
  * reduce
* Bad parallel
  * sort
  * unique (alias disctinct)
* Shrinkable
  * skip
  * limit
  * any
  * each
* Debug
  * peek(dst)
  * print (==peek(stdout))
# Frame operators
* Pack N frames into 1. Pack each block to make it operational over N-subblock-frame
