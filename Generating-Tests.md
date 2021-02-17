The `gen` command will generate data that you can use with the [run command](Running-Tests).

## Usage

`gen [config]`

Where `[config]` is the name of the config file, located in the `config/` directory.

The test data is saved to the `data/` directory with the name specified in its configuration.

## Configuration

Test configurations are kept in the `config/` directory. There are two examples that explain how to make a config file: `heap-example.txt` and `graph-example.txt`.

The following test types are available:

1. `graph` Generate a graph to run graph algorithms on
2. `heap` Generate a list of heap operations that can be executed one after the other

Config files should be encoded in UTF-8 and can use any extension (including no extension).

Parameters should be specified each at the start of a new line with a space separating the parameter and the value. If a parameter is not included, a default value is used instead. Values should not have commas or other decoration (i.e. `1000` instead of `1,000`).

## Graph

A random weighted, undirected, and connected graph with no self-edges or multi-edges.

- Unweighted graphs can be made by making the minimum and maximum weights equal and non-zero (e.g. all weights are 1)
- Trees can be made by setting the number of edges to be less than the number of vertices (e.g. 0 edges)

### Graph Parameters

1. `type graph` This is required.
2. `name` If omitted, defaults to the config filename. This is the name you would use with the `run` command.
3. `vertices` Number of vertices. Defaults to 10^5.
4. `edges` Number of edges. A minimum of (vertices - 1) edges will be used to connect the graph. Defaults to 10^6.
5. `minweight` The minimum edge weight. Dijkstra's algorithm only works with non-negative weights. Defaults to 0.
6. `maxweight` The maximum edge weight. Defaults to 10^9.

## Heap

A random sequence of add, extract-minimum, and decrease-key operations.

- Operations are randomly chosen by weight. The chance that an operation is chosen is (weight) / (sum of weights).
- If the heap becomes empty, an add operation will be forced.

### Heap Parameters

1. `type heap` This is required.
2. `name` If omitted, defaults to the config filename. This is the name you would use with the run command.
3. `size` Initial heap size (the test begins with add operations to reach this size). Defaults to 0.
4. `op` Number of operations (add, decrease key, pop min). Defaults to 10^6.
5. `addfreq` Weight given to add operations. Defaults to 1.
6. `decfreq` Weight given to decrease-key operations. Defaults to 1.
7. `popfreq` Weight given to extract-minimum operations. Defaults to 1.
8. `minval` Minimum value to store in the heap. Defaults to -10^9.
9. `maxval` Maximum value to store in the heap. Defaults to 10^9.

## Configurations included by this repository

There are a few config files included already.

### Included graph configs

In decreasing order of density. `dense` and `complete` use smaller graphs so that they don't take too long.

1. `complete`
2. `dense`
3. `big` (very large and takes several minutes)
4. `sparse`
5. `tree`

### Included heap configs

Comes in two flavors: mostly decrease-key operations, and nearly all decrease-key operations.

1. `decrease-light`
2. `decrease-heavy`
