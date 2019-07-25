This page discusses [pull request #8](https://github.com/dimitrijejankov/plinycompute/pull/8).

# Changes
Broadly, we added a few template parameters to the AggregateComp to give the user more granular control over the computation. These new template parameters have default values that make the Computation entirely backward-compatible. For more information please see the docstring in AggregateComp.h.

# Next Steps
* Run all the Aggregation integration tests using the new AggregateComp interface.
* Try running the AWS benchmark with the pre-refactor and post-refactor Aggregation to see whether there is a performance impact in the backward-compatible case.
* Write a benchmark that actually requires having a wrapper TempValueClass and a resource-intensive ValueClass.
* Look into getting rid of the extra copies that we're currently doing in PreaggregationSink and AggregationCombinerSink. 
* Ensure that custom Adder and Converter classes can be easily saved into the shared library file.
