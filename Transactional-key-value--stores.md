## Requirements

We need atomic multi-reader, single-writer semantics.

For multiple readers nothing ever changes: they keep on seeing the same keys and values as when they started their read transaction.

Write transactions are serialized -- changes are visible only to a single writer.  But once the writer commits the new transaction it becomes visible to subsequent readers and writers.

We also get a historical record of all of the data and the transactions that created it.  Transactions can include deletions and modifications, so by searching in newest files first we get the most recent view of the data.  Older views remain available.

## Implementation

Data is appended to pairs of files: a key file and a values file.  The data store is created block by block, with the execution of each block being a transaction, and each transaction creating a new pair of files.

Transactional state is maintained in a master file listing the current and historical pairs of files.  Transactions are committed by atomically replacing the current master file with a new one.

## Transaction Processing

### Initialize

Create new key and value files.

Make historical and working copies of transaction file.

Append paths to key and value files to working copy of transaction file.

### Process

* Append values to values files.
* Insert keys into key files.
* On failure, roll back: unlink all files and copies of files.
* On success, commit: replace current copy of transaction file with working copy.

### Data Structures

Value files are simple flat files of data records.  There are two kinds of key files: binary trees and b-trees.

#### Binary Trees

Binary trees are used for read-write data arriving in arbitrary order.  The key file is organized as a tree of records ordered on Key:

* Key
* Path to and offset of data
* Link to record with smaller key
* Link to record with larger key

The links form a binary tree with the usual insertion and other algorithms available.
The keys are assumed to be well-distributed enough that the tree remains well-balanced.

#### B-trees

B-trees are used for append-only data with fixed-size keys.  The key file is organized as a B-tree of branch and leaf pages.

Branch page records contain only Keys and are sorted by Key.

* Key

Leaf records contain key and data links and are ordered on key.

* Key
* Path to and offset of data

Since the data arrives all at once in sorted order the tree can be layed out deterministically with no links and minimal wasted space.

### Implementation efficiency

If possible, the key file should be mmapped.

To minimize searching in the key files the transaction file should provide some sort of indexing.  Compressed bitmaps?  Bloom filters?

Note that there are no free lists.  Append-only b-trees don't need them.  The binary trees described here simply waste unused space.  If the wastage is a problem a background process can traverse the trees and create more compact ones as a background task.  If desired the compaction task can eliminate historical (deleted or modified) data.
