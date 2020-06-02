When running a benchmark, we need the ability to specify the percentage of the multi-home vs. single-home transactions, the percentage of single-partition vs. multi-partition transactions, etc. Therefore, the benchmarking tool needs to know which replica a key is mastered and which partition it belongs to. To that end, we use the `gen_data` tool to deterministically generate data across the cluster as well as make a copy on the local machine to be used by the benchmarking tool.

# Generate initial data

## Generate data on the local machine
The `-h` option shows the complete parameters that can be set for `gen_data`. The following are a few examples to get you started.

Generate a dataset of size 100MB per replica. The `data` directory must exist before running the command.
```
python3 tools/gen_data.py -c slog.conf -s 100 -su mb ./data
```

Generate the same dataset above but with in human-readable format (but not readable for the machines).
```
python3 tools/gen_data.py -c slog.conf -s 100 -su mb --as-text ./data
```

If you are [running the cluster locally](https://github.com/ctring/SLOG/wiki/Using-the-Admin-tool#operating-on-a-local-machine-cluster). The initial data to be read by the cluster must be put in `/var/tmp`. You also must use the configuration file containing the correct IP addresses. For example, the following command generates a 1GB per replica dataset.
```
python3 tools/gen_data.py -c custom.conf -s 1 -su gb /var/tmp
```

## Generate data on remote machines

The [Admin tool](https://github.com/ctring/SLOG/wiki/Using-the-Admin-tool) has a `gen_data` command with the same functionalities as the `gen_data` tool. For example, to generate a 100MB per replica dataset across the cluster, run the following command
```
python3 tools/admin.py gen_data slog.conf -s 100 -su mb
```
Note that to run this command, your Docker image must [contain the `gen_data` tool](https://github.com/ctring/SLOG/wiki/Using-the-Admin-tool#build-a-docker-image). 

# Run a benchmark
You can run different kinds of workload with the benchmarking tool. For currently available workloads, see the source code in `benchmark.cpp`. The parameters of a workload can be found near the beginning of its source code in the `workload` directory. When the benchmark finishes, some csv files containing data to be analyzed later will be created in the current working directory. The following are a couple of examples to show how to use the benchmarking tool.

Run a benchmark that will send 1000 transactions using the "basic" workload with 50% chance of a transaction being multi-home, each transaction has 10 records.
```
build/benchmark -data_dir ./data -config slog.conf -num_txns=1000 -wl=basic -params="mh=50,num_records=10"
``` 

Run a benchmark similar to above but with only 5 transactions, none of which is actually sent to SLOG, and the content of the transactions are printed out. This is for debugging the benchmarking tool itself.
```
build/benchmark -data_dir ./data -config slog.conf -num_txns=5 -wl=basic -params="mh=50,num_records=10" -dry_run -print_txn
```

Run a benchmark in 10 seconds using the "1machine" workload and send all transactions to the machine at replica 1, partition 1. This workload ensures that the transactions are single-home, single-partition and only the targeted machine is involved in processing the transactions.
```
build/benchmark -data_dir ./data -config slog.conf -duration=10 -wl=1machine -params="rep=1,part=1"
```

Note: If you are benchmarking a local cluster, make sure you use the [conf with real ip addresses](https://github.com/ctring/SLOG/wiki/Using-the-Admin-tool#operate-on-a-local-machine-cluster).