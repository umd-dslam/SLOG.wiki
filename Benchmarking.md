# Run a benchmark
You can run different kinds of workload with the benchmarking tool. For available workloads, see the latest code in [`benchmark.cpp`](https://github.com/ctring/SLOG/blob/master/service/benchmark.cpp#L63). The parameters of a workload can be found near the beginning of its source code in the `workload` directory ([example](https://github.com/ctring/SLOG/blob/master/workload/basic_workload.cpp#L25)). When the benchmark finishes, csv files containing data to be analyzed later will be created in the directory specified with `-out-dir` flag. A benchmark can be run with closed-loop clients or with constant sending rate.

## Closed-loop clients

In this mode, the benchmark spawns a set of parallel clients. Each client sends transactions in such a way that it does not send a new transaction until it receives the response for the one it's just sent. This running mode is used when the `-duration` and `-clients` arguments are specified. If the number of generated transactions specified with the `-txns` is positive (default is 100), the transactions will be pre-generated and looped over until the end of the benchmarking duration; if it is set to 0, the transactions are generated on-the-fly.

For example:

```
build/benchmark -config slog.conf -duration 10 -clients 5 -txns 100 -wl basic -params="mh=50,records=10" -out-dir .
``` 

This command starts a benchmark which runs for 10 seconds using 5 clients with the "basic" workload, 50% chance of a transaction being multi-home, and each transaction has 10 records. Each client will pre-generate 100 transactions and loop through these transactions until the end of the duration.

In the above example, all clients run on a single thread. To use more threads, specify the number of threads with the `-generators` argument. 

## Sending at constant rate

In this mode, the benchmark sends transactions at a constant rate regardless of the processing speed of the system. This running mode is used when the `-rate` argument is used. Additionally, if `-duration` is not zero, the benchmark runs until the end of the duration, otherwise, it sends as many transactions as specified with the `-txns` flag.

For example:

```
build/benchmark -config slog.conf -rate 200 -duration 0 -txns 10000 -wl basic -params="mh=0,mp=100,records=10" -out-dir .
```

This command starts a benchmark that sends 10000 transactions at the rate of 200 txns per second. The "basic" workload is used with only single-home and multi-partition transactions, and each transaction has 10 records.

Again, the `-generators` can be used to run the benchmark with more threads.

# Generate initial data

If [HashPartitioning](https://github.com/ctring/SLOG/blob/2b1c7be51c4fe91e5d8b08c6a5a2662a3d02017d/proto/configuration.proto#L37) is used, you need to use the `gen_data` tool to generate data across the cluster as well as make a copy on the local machine to be used by the benchmarking tool.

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
python3 tools/admin.py gen_data slog.conf -s 100 -su mb --image <image>
```
Note that to run this command, your Docker image must [contain the `gen_data` tool](https://github.com/ctring/SLOG/wiki/Using-the-Admin-tool#build-a-docker-image). 