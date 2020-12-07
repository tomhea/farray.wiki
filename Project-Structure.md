Overview of the project structure:

### file farray1.hpp:
* `namespace Farray1Direct` - 1bit implementation of fill, read, write, writtenSize, begin/end, <br/>
and an interior `namespace defines` for the interior functions.
* `class Farray1` - The wrapper for the 1bit functions (proxy operator[], operator=, iterator, no need for A,n,flag each call).

### file farray.hpp:
* `class Farray` - The implementation of the log(n) bits (b and def outside), with all ([], =, iterator, ...).

### file nfarray.hpp:
* `class NFarray : public Farray` - extends `Farray` with numerical features:<br/>
++,--,+=,-=,*=,/=, (for proxy, and for the whole Array), and maintaining the sum of all vars. All ops are still O(1).