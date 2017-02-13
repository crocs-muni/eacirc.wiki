Exemplary config file:

```json
{
    "notes" : "./block/AES_r03",
    "seed" : null,

    "num-of-epochs" : 300,
    "significance-level" : 1,
    "tv-size" : 16,
    "tv-count" : 1000,
    "stream-a" : {
        "type" : "block",
        "generator" : "pcg32",
        "init-frequency" : "only-once",
        "algorithm" : "SINGLE-DES",
        "round" : 20,
        "block-size" : 16,
        "plaintext" : {
            "type" : "counter"
        },
        "key-size" : 16,
        "key" : {
            "type" : "pcg32-stream"
        },
        "mode" : "ECB",
        "iv" : {
            "type" : "false-stream"
        }
    },
    "stream-b" : {
        "type" : "pcg32-stream"
    },

    "backend" : {
        "type" : "circuit",
        "solver" : {
            "type" : "global-search",
            "internal" : "simulated-annealing",
            "initial-temperature" : 500,
            "cooling-ratio" : 0.9
        },

        "function-set" : [ "NOP", "CONS", "NOT",
                           "AND", "NAND", "OR", "XOR", "NOR",
                           "SHIL", "SHIR", "ROTL", "ROTR",
                           "MASK" ],
        "num-of-generations": 100,

        "initializer" : {
            "type" : "basic-initializer"
        },
        "mutator" : {
            "type" : "basic-mutator",
            "changes-of-functions" : 2,
            "changes-of-arguments" : 2,
            "changes-of-connectors" : 3
        },
        "evaluator" : {
            "type" : "weight-evaluator",
            "num-of-categories" : 8
        }
    }
}
```

Project-specific settings are added separate subtrees linked to the root element. Their structure is described in [project documentation](Home#stream-specific-documentation).

* `notes` developer notes (descriptive only)
* `seed` numerical value of seed to use. EACirc have to be seeded with 64-bits values.  
  seed value can be `null` for random seed computations (common settings, if you do not need experiment reproduction)

* `num-of-epochs` number of epoch to compute in the selected metaheuristics
* `significance-level` critical value alpha for KS test in the end of computation
* `tv-size` number of test vectors in a test set (per set)
* `stream-a`  
* `stream-b`  
    JSON subtree with specification of stream for test vectors generation  
    see [**Streams for data generation**](Streams) documentation
* `backend` JSON subtree with backend specification
  * `type` which [backend representation](Circuit-back-end) will be used, currently supported only `circuit` backed
  * `solver` JSON subtree for metaheuristic specification
    * `type` name of the metaheuristic, TODO write all possible values and description (probably to alone page)
    * `internal` metaheuristic used for each epoch
  * `function-set` JSON array with list of binary functions used in circuit. See [available list of functions](Gate-circuits)
  * `num-of-generations` number on generations per epoch
  * `initializer`, `mutator` and `evaluator` subtrees for circuit creation setup