If $A$ and $B$ are two square matrices with dimensions $n$ x $n$, their product is another $n$ x $n$ matrix $C$:

$$C = AB$$

Such that every entry $c_{ij}$ in $C$ is given by

$$c_{ij} = \sum_{k=0}^{n} a_{ik} b_{kj}$$

Matrix multiplication is a common operation in a wide range of applications, such as image processing and simulation. As such, there's been a lot of research into improving it's performance in computers, especially for large $n$.

Matrix multiplication can be optimized in different ways:

1. Algorithm choice: a simple iterative implementation has $O(n^3)$ complexity, but other algorithms offer better performance with an exponent smaller than 3, such as Strassen's algorithm. However, these algorithms have more complex implementations and aren't viable for some applications.

2. Parallelization: if the algorithm follows a divide-and-conquer approach, it could also be parallelized. This way, it can take advantage of multicore systems.

3. Memory access patterns: most current CPUs have memory architectures with multiple levels, and the time to access data can be very different between levels. For instance, accessing main memory can be 10x-100x slower than accessing cache. Ensuring that the implementation takes advantage of the available cache helps ensure execution time is dominated by actual floating point operations, instead of waiting for memory accesses.