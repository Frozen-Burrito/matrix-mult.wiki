## Definition

If $A$ and $B$ are two square matrices with dimensions $n$ x $n$, their product is another $n$ x $n$ matrix $C$:

$$C = AB$$

Such that every entry $c_{ij}$ in $C$ is given by

$$c_{ij} = \sum_{k=0}^{n} a_{ik} b_{kj}$$

## Optimization strategies

Matrix multiplication is a very common operation, and is part of a wide range of applications, such as image processing and simulation. As such, it's implementations and performance are well studied. Matrix multiplication can be optimized in different ways:

1. Algorithm choice: a simple implementation has $O(n^3)$ complexity, but other algorithms offer better performance with an exponent smaller than 3, such as Strassen's algorithm. However, these algorithms are usually more difficult to implement, and might not be the best option for some applications.

2. Parallelization: if the algorithm follows a divide-and-conquer approach and will run on a multicore system, it could also be parallelized. At least on paper, the performance would be multiplied by the number of cores used.

3. Memory access patterns: most current CPUs have memory architectures with multiple levels, and the time to access data can be very different depending on which level it resides. For instance, accessing main memory is typically 10x-100x slower than accessing cache. Ensuring that the implementation takes advantage of the available cache helps ensure execution time is dominated by floating point operations, instead of waiting for memory accesses.

4. Vectorization: most current CPUs also include some form of SIMD acceleration, which allows them to perform floating point instructions on multiple data elements at once. Autovectorization and intrinsics are simple ways to enable an application to take advantage of SIMD hardware.