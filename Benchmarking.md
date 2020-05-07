# Generating initial data
When running a benchmark, we need the ability to specify the percentage of the multi-home vs. single-home transactions, the percentage of single-partition vs. multi-partition transactions, etc. Therefore, the benchmarking tool need to know which replica the key is mastered and which partition it belongs to. To that end, we use the `gen_data` tool to deterministically generate data across the cluster as well as make a copy on the local machine to be used by the benchmarking tool. 

## Generating data on the local machine
The `-h` shows the complete parameters that can be set for `gen_data`. The following are a few examples to get started.

Generate a dataset of size 100MB per replica. Note that the `data` directory must exist before running the command.
```
python3 tools/gen_data.py -c slog.conf -s 100 -su mb ./data
```

Generate the same dataset above but with in human-readable format.
```
python3 tools/gen_data.py -c slog.conf -s 100 -su mb --as-text ./data
```

If you are [running the whole cluster locally](https://github.com/ctring/SLOG/wiki/Using-the-Admin-tool#operating-on-a-local-machine-cluster). The initial data to be read by the cluster must be put in `/var/tmp`. For example, the following command generates a 1GB per replica dataset .
```
python3 tools/gen_data.py -c examples/cluster.conf -s 1 -su gb /var/tmp
```

## Generating data on remote machines

The [Admin tool](https://github.com/ctring/SLOG/wiki/Using-the-Admin-tool) has the `gen_data` commands with the same functionality as the `gen_data` tool. To run this command, your Docker image must contain the `gen_data` tool. For example, to generate a 100MB per replica dataset across the cluster, run the following command
```
python3 tools/admins.py gen_data slog.conf -s 100 -su mb
```

# Running a benchmark