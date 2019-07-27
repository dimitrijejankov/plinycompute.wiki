This bug occurs when trying to send a query to a PDB cluster running on AWS. It might also occur in other environments but I haven't tested anywhere other than AWS.

# How to replicate
The full instructions for setting up and running a PDB cluster on AWS can be found at `aws/README.md`; the most up-to-date instructions are in the `vicram/benchmarks_from_lda-work` branch at time of writing. The short version is:
1. Start up some number of instances, each using the "PDB Benchmark Image" AMI. Follow the network configuration instructions in `aws/README.md` to ensure that the instances can communicate with each other. (Of course, if you only use a single instance then that isn't necessary.)
2. Run these commands:
```
cd plinycompute
git pull # Also ensure you're on the right branch. I tested on master.
cmake .
make pdb-node -j
```
Note that at the time of writing, on `master`, the top-level `CMakeLists.txt` still has a dependency on the Boost `stacktrace_basic` package (see line 167), which causes a build error. You'll need to remove that before running `cmake .`.

3. Start up the manager and worker(s).
4. On the manager node, build and run an integration test or application. I tested using `TestAggregation`.

When I run `./bin/TestAggregation`, it exits immediately and the manager node also exits with the message `Segmentation fault (core dumped)`. The worker(s) keeps running as if nothing happened. I have tested this with the manager and worker on different machines and on the same machine, as well as with/without a mounted NVMe drive.