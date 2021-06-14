
* KokkosSparse::Experimental::BlockCrsMatrix
  - Kokkos_BlockCrsMatrix is local (so no MPI).
  - Kokkos::StaticCrsGraph is part of Kokkos/containers
  - Numerical entries are stored in `Kokkos::View<value_type*, Kokkos::LayoutRight, device_type, MemoryTraits>` (i.e. `values_type values`)
  - `spmv` should handle the operation $Y <- alpha A^{op} X + beta Y$, where $op$ means ${}$, $conjugate$, $T$, $H$.
  - The number of rows and columns for the actual matrix are multiple of the block size. Note that the functions numRows() and numCols() from BlockCrsMatrix return the rows for the CrsGraph object, which amounts to the number of blocks in the row dimension and the number of blocks in the column dimension. For example, if A is 6 x 8 with block size 2, the CrsGraph will have 3 rows and 4 columns. The function BlockCrsMatrix::numRows() will return 3 and BlockCrsMatrix::numRows() will return 4.
  - The numerical values for the BlockCrsMatrix object is stored similarly to a CrsMatrix object. In particular, for a specific block in the matrix, the entries are stored column-wise with a stride equal to the total number of non-zero entries on that matrix row for accessing the next row in the block.
  - Constructor from CrsMatrix: the CrsMatrix object should store zero entries in a block to transmit the correct block structure.


### Tpetra


* Tpetra::BlockCrsMatrix 
  - it has Mat-Vec product implemented with Kokkos
     - [Code](https://github.com/trilinos/Trilinos/blob/master/packages/tpetra/core/src/Tpetra_BlockCrsMatrix_def.hpp) Lines 539-571
  - the blocks are square
  - the number of rows (and columns) is provided by the graph (so it does not include the block size)
  - The numerical values in one block are stored $contiguously$ in a row-major format in a $blockSize^2$ memory space
(see [storage description](https://github.com/trilinos/Trilinos/blob/a6d3274e2f75876e7d682e34f92b12dded96f014/packages/tpetra/core/src/Tpetra_BlockCrsMatrix_decl.hpp#L74) )


### References


* [Ginkgo Library](https://ginkgo-project.github.io)
  - [Runnning benchmarks](https://github.com/ginkgo-project/ginkgo/blob/develop/BENCHMARKING.md)

* [Evaluating performance of sparse Mat-Vec](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&ved=2ahUKEwi9r8inusTwAhXYG80KHUqFCFMQFjAEegQIAxAD&url=https%3A%2F%2Fwww.icl.utk.edu%2Ffiles%2Fpublications%2F2020%2Ficl-utk-1441-2020.pdf&usg=AOvVaw1zw3Tjn32HtcXeeb2IVqd2)
