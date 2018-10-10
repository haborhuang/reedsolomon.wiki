Welcome to the reedsolomon wiki!

## Principles

```reedsolomon.New``` will return a ```reedSolomon``` struct which implements ```reedsolomon.Encoder``` interface.

Struct definitions:
```
type reedSolomon struct {
	DataShards   int // Number of data shards, should not be modified.
	ParityShards int // Number of parity shards, should not be modified.
	Shards       int // Total number of shards. Calculated, and should not be modified.
	m            matrix // The 'Distribution Matrix' for encoding.

	// A tree to store inverse matrixes for decoding.
	// It is indexed by rows of corrupted shards.
	tree         inversionTree 

	// The parity part of reedSolomon.m, i.e. a matrix of 'reedSolomon.ParityShards' rows.
	parity       [][]byte

	o            options
}
```

A ```reedSolomon``` object created by ```reedsolomon.New``` is concurrency-safe and can be used by all encoding and decoding operators which have the same shards counts of data and parity.

### Inverse matrixes tree

```reedSolomon.tree``` is a tree to store inverse matrixes for decoding. A ```sync.RWMutex``` is used to access this shared resource.

It is initialized by ```reedsolomon.New``` with a root node whose matrix is the identity one. Node may be inserted into the tree at the first time when ```reedSolomon.ReconstructData``` or ```reedSolomon.Reconstruct``` is invoked and some shards are corrupted. The cached node will be used for reconstructions with the same corrupted shards.

For a tree serving 4 shards, it has a logic view as following:

![logic view of the tree](https://raw.githubusercontent.com/haborhuang/reedsolomon/hx-dev/images/logic-view-of-tree.png)

The features of the tree:
* Matrix of root node is the identity one and will be used when no corrupted data shards exist.
* Each of the non-root nodes is associated with a row number which is less than any of its children and greater than its parent.
* Each of the non-root nodes is associated with a inverse matrix inverted from a DataShards-order square matrix which is calculated by removing the Distribution Matrix's rows which are specified by the associated numbers of the current tree node and all of its non-root ancestors.

The previous picture is just used to demonstrate the logic. There will be less nodes actually because:
* Some nodes cannot be associated with a DataShards-order square matrix, e.g. there will be only one level non-root nodes if parity is 1.
* Some square matrixes can substitute for others, e.g. matrix of node(1) can substitute for the one of node(1-7-8)  if data is 5 and parity is 3 because there are enough shards for the reconstruction.