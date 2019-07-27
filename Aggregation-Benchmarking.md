This page discusses [pull request #7](https://github.com/dimitrijejankov/plinycompute/pull/7). I have written a benchmark for the Aggregation called BenchmarkAggregationBalanced. I have also written instructions and scripts for running distributed computations on AWS, in the `aws` directory.

# Next Steps

## Segfault bug
The number 1 priority is to figure out the [segfault bug](https://github.com/dimitrijejankov/plinycompute/wiki/Segfault-Bug), because it is stopping us from being able to get benchmark results. This is especially baffling because it just started happening one day even though nothing new had been pushed to master; I used to be able to successfully run distributed queries.

## Old PDB
We also need to find a way to get the old PDB cluster running on AWS. I created an AMI called "Old PDB Benchmark Image" on our AWS account in the Ohio region, and it should have all the dependencies required. But even after following the instructions in the [README](https://github.com/riceplinygroup/plinycompute) exactly, I was unable to successfully run a query. I tried running `TestKMeans`, but all that happened when I ran it was that several `Type has been registered.` printed out, then several `Connection error, to retry...`.

If we're able to run an old PDB cluster, we'll then need to translate BenchAggregationBalanced to work with the old code. This should be relatively straightforward because the interfaces have not changed much. The most nontrivial change which would need to be made is that we'll need to use some different Computations:
* `WriteDepartmentTotal` and `ScanEmployeeSet` can be replaced by using `WriteUserSet` and `ScanUserSet`.
* The old `Employee` is equivalent to the current `Employee`.
* The old `DepartmentTotal` is almost equivalent to the current `DepartmentTotal`, except that the `checkSales` method (which is never used) is different.
* The old `SimpleAggregation` is equivalent to the current `SillyAgg`.

## Larger data size
Once the segfault issue is fixed, we can run BenchAggregationBalanced with really big datasets to see how well it scales. The area to modify this is marked with a TODO in the main() of `BenchAggregationBalanced.cc`. One issue that has happened when I tried this is that when I run a couple queries in a row with 10 million data points, one of the workers prints this out and terminates:
```
terminate called after throwing an instance of 'std::system_error'
  what():  database is locked
```
I have not been able to investigate further because the segfault bug started happening.