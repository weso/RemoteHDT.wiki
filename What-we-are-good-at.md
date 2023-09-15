Recall from the [model description](https://github.com/weso/RemoteHDT/wiki/How-do-we-represent-data%3F#the-model-in-a-nutshell) that we are storing values following a Matrix representation. As such, we can make use of Matrix operations for performing the usual queries. This can potentially increase the computational speed. To put it simply, let us continue with the description that we introduced in the [model description](https://github.com/weso/RemoteHDT/wiki/How-do-we-represent-data%3F#the-model-in-a-nutshell). Note that we will make use of the Subject-Object-Predicate reference system; as such, the Axis(0) will correspond to the Subjects, while the Axis(1) will be the Predicates, and the Axis(2) stands for the Objects in the resulting array. See the image below for more detains on the Axis of Multidimensional Arrays.

<center>
    <img src="https://github.com/weso/RemoteHDT/assets/65736636/d70aea1a-3abd-47bf-9bc5-5f24beda8faf">
</center>

## Select by Subject

What we want to do is to replicate the following SPARQL query using our engine.

```
PREFIX :  <http://example.org/>
SELECT *
WHERE {
    :alan ?predicate ?object .
}
```

For us to achieve so, we will make use of Matrix operations. As such, we will have to perform operations over the Axis(0) (recall what we have mentioned earlier). It can be seen that what we want to do is to discard those sub-views where the subject does not correspond to the one we want to query, while preserving (as-is) the ones that hold. Hence, we can apply the multiplicative identity of the matrix ring, for the latter, and the multiplication of the matrix by the null one for the former.

```
I = Matrix(Predicates x Predicates)
M = Matrix(Predicates x Objects)
I · M = Matrix(Predicates x Objects)

[[1, 0, 0, 0, 0, 0, 0, 0],   [[0, 0, 0, 0, 0, 0, 0, 0, 0],    [[0, 0, 0, 0, 0, 0, 0, 0, 0],
 [0, 1, 0, 0, 0, 0, 0, 0],    [0, 0, 0, 0, 0, 0, 0, 0, 0],     [0, 0, 0, 0, 0, 0, 0, 0, 0],
 [0, 0, 1, 0, 0, 0, 0, 0],    [0, 0, 0, 0, 0, 0, 0, 0, 0],     [0, 0, 0, 0, 0, 0, 0, 0, 0],
 [0, 0, 0, 1, 0, 0, 0, 0], ·  [0, 0, 0, 0, 0, 0, 0, 0, 0],  =  [0, 0, 0, 0, 0, 0, 0, 0, 0],
 [0, 0, 0, 0, 1, 0, 0, 0],    [0, 0, 1, 0, 0, 0, 0, 0, 0],     [0, 0, 1, 0, 0, 0, 0, 0, 0],
 [0, 0, 0, 0, 0, 1, 0, 0],    [0, 0, 0, 0, 0, 0, 0, 0, 0],     [0, 0, 0, 0, 0, 0, 0, 0, 0],
 [0, 0, 0, 0, 0, 0, 1, 0],    [0, 0, 0, 0, 0, 1, 0, 0, 0],     [0, 0, 0, 0, 0, 1, 0, 0, 0],
 [0, 0, 0, 0, 0, 0, 0, 1]]    [0, 0, 0, 0, 1, 0, 0, 0, 0]]     [0, 0, 0, 0, 1, 0, 0, 0, 0]],
```

```
0 = Matrix(Predicates x Predicates)
M = Matrix(Predicates x Objects)
0 · M = Matrix(Predicates x Objects)

[[0, 0, 0, 0, 0, 0, 0, 0],   [[0, 0, 0, 0, 0, 0, 0, 0, 0],    [[0, 0, 0, 0, 0, 0, 0, 0, 0],
 [0, 0, 0, 0, 0, 0, 0, 0],    [0, 0, 0, 0, 0, 0, 0, 0, 0],     [0, 0, 0, 0, 0, 0, 0, 0, 0],
 [0, 0, 0, 0, 0, 0, 0, 0],    [0, 0, 0, 0, 0, 0, 0, 0, 0],     [0, 0, 0, 0, 0, 0, 0, 0, 0],
 [0, 0, 0, 0, 0, 0, 0, 0], ·  [0, 0, 0, 0, 0, 0, 0, 0, 0],  =  [0, 0, 0, 0, 0, 0, 0, 0, 0],
 [0, 0, 0, 0, 0, 0, 0, 0],    [0, 0, 1, 0, 0, 0, 0, 0, 0],     [0, 0, 0, 0, 0, 0, 0, 0, 0],
 [0, 0, 0, 0, 0, 0, 0, 0],    [0, 0, 0, 0, 0, 0, 0, 0, 0],     [0, 0, 0, 0, 0, 0, 0, 0, 0],
 [0, 0, 0, 0, 0, 0, 0, 0],    [0, 0, 0, 0, 0, 1, 0, 0, 0],     [0, 0, 0, 0, 0, 0, 0, 0, 0],
 [0, 0, 0, 0, 0, 0, 0, 0]]    [0, 0, 0, 0, 1, 0, 0, 0, 0]]     [0, 0, 0, 0, 0, 0, 0, 0, 0]],
```

## Select by Predicate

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
0 = Matrix(Predicates x Predicates)
M = Matrix(Predicates x Objects)
0 · M = Matrix(Predicates x Objects)

[[0, 0, 0, 0, 0, 0, 0, 0],   [[0, 0, 0, 0, 0, 0, 0, 0, 0],    [[0, 0, 0, 0, 0, 0, 0, 0, 0],
 [0, 0, 0, 0, 0, 0, 0, 0],    [0, 0, 0, 0, 0, 0, 0, 0, 0],     [0, 0, 0, 0, 0, 0, 0, 0, 0],
 [0, 0, 0, 0, 0, 0, 0, 0],    [0, 0, 0, 0, 0, 0, 0, 0, 0],     [0, 0, 0, 0, 0, 0, 0, 0, 0],
 [0, 0, 0, 0, 0, 0, 0, 0], ·  [0, 0, 0, 0, 0, 0, 0, 0, 0],  =  [0, 0, 0, 0, 0, 0, 0, 0, 0],
 [0, 0, 0, 0, 0, 0, 0, 0],    [0, 0, 1, 0, 0, 0, 0, 0, 0],     [0, 0, 0, 0, 0, 0, 0, 0, 0],
 [0, 0, 0, 0, 0, 0, 0, 0],    [0, 0, 0, 0, 0, 0, 0, 0, 0],     [0, 0, 0, 0, 0, 0, 0, 0, 0],
 [0, 0, 0, 0, 0, 0, 1, 0],    [0, 0, 0, 0, 0, 1, 0, 0, 0],     [0, 0, 0, 0, 0, 1, 0, 0, 0],
 [0, 0, 0, 0, 0, 0, 0, 0]]    [0, 0, 0, 0, 1, 0, 0, 0, 0]]     [0, 0, 0, 0, 0, 0, 0, 0, 0]],
```

In case we would like to select any predicate, we would have to do the same, but multiplying the Predicate-Object matrix by the desired vector. In this case, instead of a row vector, we would have to use a columnar-vector.

## Select by Object

```
PREFIX :  <http://example.org/>
SELECT *
WHERE {
    ?subject ?predicate :human .
}
```

```
M = Matrix(Predicates x Objects)
0 = Matrix(Objects x Objects)
M · 0 = Matrix(Predicates x Objects)

[[0, 0, 0, 0, 0, 0, 0, 0, 0],   [[0, 0, 0, 0, 0, 0, 0, 0, 0],    [[0, 0, 0, 0, 0, 0, 0, 0, 0],
 [0, 0, 0, 0, 0, 0, 0, 0, 0],    [0, 0, 0, 0, 0, 0, 0, 0, 0],     [0, 0, 0, 0, 0, 0, 0, 0, 0],
 [0, 0, 0, 0, 0, 0, 0, 0, 0],    [0, 0, 0, 0, 0, 0, 0, 0, 0],     [0, 0, 0, 0, 0, 0, 0, 0, 0],
 [0, 0, 0, 0, 0, 0, 0, 0, 0], ·  [0, 0, 0, 0, 0, 0, 0, 0, 0],  =  [0, 0, 0, 0, 0, 0, 0, 0, 0],
 [0, 0, 1, 0, 0, 0, 0, 0, 0],    [0, 0, 0, 0, 0, 0, 0, 0, 0],     [0, 0, 0, 0, 0, 0, 0, 0, 0],
 [0, 0, 0, 0, 0, 0, 0, 0, 0],    [0, 0, 0, 0, 0, 1, 0, 0, 0],     [0, 0, 0, 0, 0, 0, 0, 0, 0],
 [0, 0, 0, 0, 0, 1, 0, 0, 0],    [0, 0, 0, 0, 0, 0, 0, 0, 0],     [0, 0, 0, 0, 0, 1, 0, 0, 0],
 [0, 0, 0, 0, 1, 0, 0, 0, 0]]    [0, 0, 0, 0, 0, 0, 0, ', 0],     [0, 0, 0, 0, 0, 0, 0, 0, 0]],
                                 [0, 0, 0, 0, 0, 0, 0, 0, 0]]
```
