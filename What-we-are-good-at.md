Recall from the [model description](https://github.com/weso/RemoteHDT/wiki/How-do-we-represent-data%3F#the-model-in-a-nutshell) that we are storing values following a Matrix representation. As such, we can make use of Matrix operations for performing the usual queries. This can potentially increase the computational speed for performing those queries. To put it simply, let us see an example. Let us continue with the description that we introduced in the [model description](https://github.com/weso/RemoteHDT/wiki/How-do-we-represent-data%3F#the-model-in-a-nutshell).

## First query example

What we want to do is to replicate the following SPARQL query using our engine.

```
SELECT DISTINCT ?predicate {
    ?s ?predicate ?o
}
ORDER BY ?predicate
```

For us to achieve so, we just have to retrieve all the predicates from the auxiliary dictionary encoding the URIs. Note that we could do the same for the other two dimensions. This task will be performed in constant time. Refer to [performance in collections in Rust.](https://doc.rust-lang.org/stable/std/collections/index.html#performance)

```
== Predicates ===================================================
0 --> <http://example.org/employer>
1 --> <http://example.org/country>
2 --> <http://example.org/placeOfDeath>
3 --> <http://example.org/placeOfBirth>
4 --> <http://example.org/manufacturer>
5 --> <http://example.org/dateOfBirth>
6 --> <http://example.org/discoverer>
7 --> <http://example.org/instanceOf>
```

## Second query example

A more complex and interesting example is finding all the triples matching a certain predicate. What we are going to do is to retrieve all the triples where the predicate is `:instaceOf`. That is, we are willing to replicate the following SPARQL query:

```
PREFIX :  <http://example.org/>
SELECT *
WHERE {
    ?subject :instanceOf ?object .
}
```

The way this is achieved using our engine is as follows. Recall the resulting array in the aforementioned example. We want to match the triples where there's a 1 in the 7th row. That is, we have to multiply the vector `[0, 0, 0, 0, 0, 0, 0, 1]` by each Predicate-Object matrix. Note that the order is crucial. To put an example, let us simplify it using only the matrix corresponding to the first Subject.

```
                           [[0, 0, 0, 0, 0, 0, 0, 0, 0],    [[0, 0, 0, 0, 0, 0, 0, 0, 0],
                            [0, 0, 0, 0, 0, 0, 0, 0, 0],     [0, 0, 0, 0, 0, 0, 0, 0, 0],
                            [0, 0, 0, 0, 0, 0, 0, 0, 0],     [0, 0, 0, 0, 0, 0, 0, 0, 0],
[0, 0, 0, 0, 0, 0, 0, 1] ·  [0, 0, 0, 0, 0, 0, 0, 0, 0],  =  [0, 0, 0, 0, 0, 0, 0, 0, 0],
                            [0, 0, 1, 0, 0, 0, 0, 0, 0],     [0, 0, 0, 0, 0, 0, 0, 0, 0],
                            [0, 0, 0, 0, 0, 0, 0, 0, 0],     [0, 0, 0, 0, 0, 0, 0, 0, 0],
                            [0, 0, 0, 0, 0, 1, 0, 0, 0],     [0, 0, 0, 0, 0, 0, 0, 0, 0],
                            [0, 0, 0, 0, 1, 0, 0, 0, 0]]     [0, 0, 0, 0, 1, 0, 0, 0, 0]],

```

In case we would like to select any predicate, we would have to do the same, but multiplying the Predicate-Object matrix by the desired vector. In this case, instead of a row vector, we would have to use a columnar-vector.
