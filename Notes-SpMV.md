
* Tpetra::BlockCrsMatrix 
  - it has Mat-Vec product implemented with Kokkos
     - [Code](https://github.com/trilinos/Trilinos/blob/master/packages/tpetra/core/src/Tpetra_BlockCrsMatrix_def.hpp) Lines 539-571
  - the blocks are square
  - the number of rows (and columns) is provided by the graph (so it does not include the block size)
* [Ginkgo Library](https://ginkgo-project.github.io)
  - [Runnning benchmarks](https://github.com/ginkgo-project/ginkgo/blob/develop/BENCHMARKING.md)
* [Evaluating performance of sparse Mat-Vec](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&ved=2ahUKEwi9r8inusTwAhXYG80KHUqFCFMQFjAEegQIAxAD&url=https%3A%2F%2Fwww.icl.utk.edu%2Ffiles%2Fpublications%2F2020%2Ficl-utk-1441-2020.pdf&usg=AOvVaw1zw3Tjn32HtcXeeb2IVqd2)
