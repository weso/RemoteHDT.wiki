## Description of the system

For us to run the experiments we will use a machine proprietary of the [Web Semantic Research Group (WESO)](https://www.weso.es/) of the _University of Oviedo_. The machine has the following characteristics:

* **CPU**: Intel(R) Xeon(R) Silver 4214 CPU @ 2.20GHz (12 cores and 24 threads)
* **RAM**: 40GB
* **OS**: Ubuntu 20.04.3 LTS

## Description of the dataset

We have created the 1-University LUBM dataset, with the following characteristics:

* **Subjects**:
* **Predicates**:
* **Objects**:
* **Triples**:
* **Size**: 8.268 MB

## RemoteHDT Serialization

⚠️ Note that the following is just a comparison between the different released versions, and should not be seen as the actual performance of the program in your system.

| Version |                    Description                   | ZARR Size | Nº Threads | Time (s.) | RAM (GB) | Resulting dump (GB) |     Complexity   |
|:-------:|:------------------------------------------------:|:---------:|:----------:|:---------:|:--------:|:-------------------:|:----------------:|
|  v0.0.1 | Baseline                                         |           |      1     |           |          |                     | O(n<sup>3</sup>) |
|  v0.0.2 | Multi-threaded and cartesian product implemented |           |     16     |           |          |                     | O(n<sup>3</sup>) |
|  v0.0.3 | Multi-threaded and main loop simplified          |           |     16     |  1,920.18 |   38.5   |         4.02        |       O(n)       |

## RemoteHDT Deserialization

## RemoteHDT vs. SPARQL Queries



