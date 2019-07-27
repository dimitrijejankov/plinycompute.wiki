This page discusses [pull request #8](https://github.com/dimitrijejankov/plinycompute/pull/8).

# Next Steps
* Run all the Aggregation integration tests using the new AggregateComp interface. I have not been able to successfully do this because of the [segfault bug](https://github.com/dimitrijejankov/plinycompute/wiki/Segfault-Bug).
* Try running the AWS benchmark with the pre-refactor and post-refactor Aggregation to see whether there is a performance impact in the backward-compatible case.
* Write benchmarks that actually require having a resource-intensive ValueClass. We should test the performance with and without the TempValueClass optimization.
* In PreaggregationSink and AggregationCombinerSink, we do an extra copy of the ValueType right before using the adder. Should look into removing it if possible. In both files it's marked with `// TODO: is there a way to do this without doing an extra copy?`.
* Ensure that TestAggregationAllFunctors works for a distributed cluster. This checks that the custom Adder and Converter classes are saved into the shared library. I have also been unable to do this because of the segfault bug.

# Changes
Broadly, I added a few template parameters to AggregateComp to give the user more granular control over the computation. These new template parameters have default values that make the Computation entirely backward-compatible.
## Motivation
There were 2 primary motivators for these changes.
1. As originally designed, AggregateComp used the `+` operator to aggregate the values. This was annoying because if you had already defined `operator+` on your class (or you're aggregating a plain old numeric type) but you want to use a different aggregation function, you'd have to write a wrapper class and define the aggregation over that instead. This is a hassle.
2. A common use case is that the value type will have a much larger memory footprint than the input class. This is problematic because, as AggregateComp is currently implemented, it will expand every input into a value before doing the aggregation, which can take a lot of extra time and space. A more efficient method would be to allow the user to optionally define a TempValueClass along with a conversion function to ValueClass and the requisite addition functions.
## Overview of the changes
Added 4 template parameters to AggregateComp: TempValueClass, VTAdder, VVAdder, and Converter. For full details on their usage, see the docstring for `pdb/src/computations/headers/AggregateComp.h`.

Created `AbstractAdder.h` and `AbstractConverter.h` to serve as base classes for adders/converters. These are template classes with a single method and no member variables. Essentially, the adder/converter is be a function that's defined as a class and is passed into the Aggregation via template parameter. I won't claim that this design is the best possible; if the interface is clunky to use, feel free to try refactoring it.

Modified `PreaggregationSink.h` and `AggregationCombinerSink.h` to use the adders and converter. I used tag dispatching to determine at compile-time whether to use the default `+` and `=` operators or to use the given adder/converter.