I wanted a rough idea of where we are with performance. The data below suggest a few things:

* Filer is currently about 2-3 (probably closer to 3) orders of magnitude slower than Node's fs API.
* Filer performance in Chrome is not bound by IndexedDB (assuming the memory provider implementation is optimal, which is probably false), though chances are it will be once I start making performance improvements in Filer.

See data below.

## Chrome
### ?filer-providerType=indexeddb&iterations=20
````
mean	231.75 ms
min	177
max	322
med_abs_dev	11
````

### ?filer-providerType=memory&iterations=20
````
mean	260.45 ms
min	257
max	270
med_abs_dev	0.5
````

## Firefox
### ?filer-providerType=indexeddb&iterations=20
````
mean	514 ms
min	469
max	600
med_abs_dev	14
````

### ?filer-providerType=memory&iterations=20
````
mean	274.6 ms
min	268
max	342
med_abs_dev	1
````

## Node.js
````
mean: 0.27 ms
min: 0
max: 3
med_abs_dev: 0
````

## High-level cost breakdown
This is the cost for each operation in the benchmark running in Chrome on the memory provider.
````
mkdir 49
stat 19
open 40
write 24
close 0
stat 28
open 25
read 10
close 0
unlink 43
rmdir 40
````

## Investigation
#### Is internal queuing expensive?
In the cost breakdown above, `close` is inexpensive in spite of being invoked by `queueOrRun`.

#### asyncCallback
I replaced asyncCallback in the memory provider with this

````
// var asyncCallback = require('async').nextTick;
var asyncCallback = function(fn) { fn.call(); };
````

All unit tests pass and the perf results look like this (100 iterations in Chrome):

````
mean	8.19 ms
min	5
max	16
med_abs_dev	1
````