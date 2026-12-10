# **Complete List of Data Structures and Their Categories**

# **1. Primitive Data Structures**

Basic data types provided by programming languages.

| No. | Data Structure | Description                           |
| --- | -------------- | ------------------------------------- |
| 1   | Integer        | Stores whole numbers                  |
| 2   | Float          | Stores decimal numbers                |
| 3   | Double         | Stores high-precision decimal numbers |
| 4   | Character      | Stores a single character             |
| 5   | Boolean        | Stores true or false                  |
| 6   | Pointer        | Stores a memory address               |
| 7   | Reference      | Refers to an existing object          |
| 8   | Enum           | Represents a set of named constants   |

# **2. Non-Primitive Data Structures**

Non-primitive data structures are categorized into linear and non-linear structures.

## **2.1 Linear Data Structures**

Elements are organized sequentially.

| No. | Data Structure              | Description                                        |
| --- | --------------------------- | -------------------------------------------------- |
| 1   | Array                       | Collection of elements stored in indexed positions |
| 2   | Dynamic Array               | Resizable array                                    |
| 3   | Multidimensional Array      | Array with multiple dimensions                     |
| 4   | String                      | Sequence of characters                             |
| 5   | Linked List                 | Collection of nodes connected through pointers     |
| 6   | Singly Linked List          | Each node points to the next node                  |
| 7   | Doubly Linked List          | Each node points to previous and next nodes        |
| 8   | Circular Linked List        | Last node points to the first node                 |
| 9   | Circular Doubly Linked List | Doubly linked circular structure                   |
| 10  | Stack                       | Follows Last In First Out (LIFO)                   |
| 11  | Queue                       | Follows First In First Out (FIFO)                  |
| 12  | Circular Queue              | Queue with circular arrangement                    |
| 13  | Deque                       | Double-ended queue                                 |
| 14  | Input Restricted Deque      | Insertion restricted to one end                    |
| 15  | Output Restricted Deque     | Deletion restricted to one end                     |
| 16  | Priority Queue              | Elements processed according to priority           |

## **2.2 Non-Linear Data Structures**

Elements are organized hierarchically or as interconnected networks.

### **A. Tree Data Structures**

| No. | Data Structure             | Description                                                               |
| --- | -------------------------- | ------------------------------------------------------------------------- |
| 1   | General Tree               | Tree with any number of children                                          |
| 2   | Binary Tree                | Each node has at most two children                                        |
| 3   | Full Binary Tree           | Every node has either zero or two children                                |
| 4   | Complete Binary Tree       | All levels filled except possibly the last, which is filled left to right |
| 5   | Perfect Binary Tree        | All internal nodes have two children and leaves are at the same level     |
| 6   | Balanced Binary Tree       | Maintains bounded height                                                  |
| 7   | Degenerate Tree            | Each parent has only one child                                            |
| 8   | Skewed Binary Tree         | Nodes lean toward one side                                                |
| 9   | Binary Search Tree (BST)   | Maintains ordered values                                                  |
| 10  | AVL Tree                   | Self-balancing binary search tree                                         |
| 11  | Red-Black Tree             | Self-balancing binary search tree                                         |
| 12  | Splay Tree                 | Moves accessed nodes toward the root                                      |
| 13  | Treap                      | Combines BST and heap properties                                          |
| 14  | Threaded Binary Tree       | Uses null pointers for traversal links                                    |
| 15  | Expression Tree            | Represents mathematical expressions                                       |
| 16  | Decision Tree              | Represents decision paths                                                 |
| 17  | Segment Tree               | Supports efficient range queries                                          |
| 18  | Fenwick Tree               | Supports prefix-sum queries                                               |
| 19  | Interval Tree              | Stores and searches intervals                                             |
| 20  | Order Statistic Tree       | Supports rank and selection queries                                       |
| 21  | Cartesian Tree             | Satisfies heap and inorder properties                                     |
| 22  | Merkle Tree                | Tree of cryptographic hashes                                              |
| 23  | Syntax Tree                | Represents programming language syntax                                    |
| 24  | Abstract Syntax Tree (AST) | Represents program structure                                              |
| 25  | Huffman Tree               | Represents variable-length encoding                                       |

### **B. Heap Data Structures**

| No. | Data Structure | Description                                   |
| --- | -------------- | --------------------------------------------- |
| 1   | Binary Heap    | Complete binary tree with heap ordering       |
| 2   | Min Heap       | Parent is smaller than or equal to children   |
| 3   | Max Heap       | Parent is greater than or equal to children   |
| 4   | Binomial Heap  | Collection of binomial trees                  |
| 5   | Fibonacci Heap | Heap with efficient amortized operations      |
| 6   | Pairing Heap   | Heap based on multiway trees                  |
| 7   | Leftist Heap   | Maintains leftist property                    |
| 8   | Skew Heap      | Self-adjusting mergeable heap                 |
| 9   | d-ary Heap     | Each node has up to d children                |
| 10  | Min-Max Heap   | Supports both minimum and maximum efficiently |

### **C. Trie Data Structures**

| No. | Data Structure            | Description                              |
| --- | ------------------------- | ---------------------------------------- |
| 1   | Trie                      | Prefix tree for storing strings          |
| 2   | Binary Trie               | Stores binary representations            |
| 3   | Compressed Trie           | Compresses single-child paths            |
| 4   | Radix Tree                | Compact prefix tree                      |
| 5   | Patricia Trie             | Space-efficient binary trie              |
| 6   | Suffix Trie               | Stores all suffixes of a string          |
| 7   | Ternary Search Tree       | Combines trie and BST concepts           |
| 8   | X-fast Trie               | Fast integer predecessor structure       |
| 9   | Y-fast Trie               | Space-efficient integer search structure |
| 10  | Adaptive Radix Tree (ART) | Adaptive compressed radix tree           |

### **D. B-Tree Family**

| No. | Data Structure | Description                                         |
| --- | -------------- | --------------------------------------------------- |
| 1   | B-Tree         | Balanced multiway search tree                       |
| 2   | B+ Tree        | Stores records or record pointers at leaves         |
| 3   | B\* Tree       | Improves node space utilization                     |
| 4   | 2-3 Tree       | Nodes have two or three children                    |
| 5   | 2-3-4 Tree     | Nodes have two, three, or four children             |
| 6   | T-Tree         | Balanced search tree historically used in databases |
| 7   | B-Link Tree    | B-tree variant with sibling links                   |

### **E. Graph Data Structures**

| No. | Data Structure               | Description                                       |
| --- | ---------------------------- | ------------------------------------------------- |
| 1   | Undirected Graph             | Edges have no direction                           |
| 2   | Directed Graph               | Edges have direction                              |
| 3   | Weighted Graph               | Edges have weights                                |
| 4   | Unweighted Graph             | Edges have no associated weights                  |
| 5   | Connected Graph              | Every vertex is reachable from every other vertex |
| 6   | Disconnected Graph           | Contains multiple components                      |
| 7   | Complete Graph               | Every pair of vertices is connected               |
| 8   | Bipartite Graph              | Vertices can be divided into two independent sets |
| 9   | Directed Acyclic Graph (DAG) | Directed graph without cycles                     |
| 10  | Cyclic Graph                 | Contains at least one cycle                       |
| 11  | Tree Graph                   | Connected acyclic graph                           |
| 12  | Multigraph                   | Allows multiple edges between vertices            |
| 13  | Pseudograph                  | May contain self-loops and multiple edges         |
| 14  | Hypergraph                   | Edges can connect more than two vertices          |

### **Graph Representation Data Structures**

| No. | Data Structure                 | Description                           |
| --- | ------------------------------ | ------------------------------------- |
| 1   | Adjacency Matrix               | Two-dimensional matrix representation |
| 2   | Adjacency List                 | List of neighboring vertices          |
| 3   | Edge List                      | Collection of graph edges             |
| 4   | Incidence Matrix               | Vertex-edge relationship matrix       |
| 5   | Compressed Sparse Row (CSR)    | Compact graph representation          |
| 6   | Compressed Sparse Column (CSC) | Column-oriented sparse representation |

# **3. Hash-Based Data Structures**

Used for fast lookup, insertion, deletion, and membership checking.

| No. | Data Structure        | Description                                        |
| --- | --------------------- | -------------------------------------------------- |
| 1   | Hash Table            | Stores key-value pairs                             |
| 2   | Hash Map              | Maps keys to values                                |
| 3   | Hash Set              | Stores unique elements                             |
| 4   | Hash Multimap         | Maps keys to multiple values                       |
| 5   | Hash Multiset         | Stores elements with occurrence counts             |
| 6   | Ordered Hash Map      | Maintains insertion order                          |
| 7   | Concurrent Hash Map   | Supports concurrent access                         |
| 8   | Perfect Hash Table    | Provides collision-free lookup for a fixed key set |
| 9   | Cuckoo Hash Table     | Uses multiple possible hash positions              |
| 10  | Robin Hood Hash Table | Balances probe lengths                             |
| 11  | Extendible Hashing    | Dynamically grows using a directory                |
| 12  | Linear Hashing        | Dynamically expands hash buckets                   |

# **4. Set-Based Data Structures**

Used to manage collections of unique elements and relationships.

| No. | Data Structure           | Description                        |
| --- | ------------------------ | ---------------------------------- |
| 1   | Set                      | Collection of unique elements      |
| 2   | Ordered Set              | Maintains sorted elements          |
| 3   | Multiset                 | Allows duplicate elements          |
| 4   | Disjoint Set             | Collection of non-overlapping sets |
| 5   | Disjoint Set Union (DSU) | Supports union and find operations |
| 6   | Union-Find Structure     | Tracks connected components        |
| 7   | Persistent Set           | Maintains historical versions      |
| 8   | Concurrent Set           | Supports concurrent operations     |

# **5. Range Query and Specialized Data Structures**

Used for efficient range queries, updates, and computational problems.

| No. | Data Structure            | Description                          |
| --- | ------------------------- | ------------------------------------ |
| 1   | Segment Tree              | Range queries and updates            |
| 2   | Lazy Segment Tree         | Efficient range updates              |
| 3   | Persistent Segment Tree   | Maintains multiple versions          |
| 4   | Dynamic Segment Tree      | Creates nodes dynamically            |
| 5   | 2D Segment Tree           | Two-dimensional range queries        |
| 6   | Fenwick Tree (BIT)        | Prefix sums and updates              |
| 7   | 2D Fenwick Tree           | Two-dimensional prefix queries       |
| 8   | Sparse Table              | Static range queries                 |
| 9   | Disjoint Sparse Table     | Static associative range queries     |
| 10  | Wavelet Tree              | Range frequency and order statistics |
| 11  | Wavelet Matrix            | Compact wavelet-based structure      |
| 12  | Merge Sort Tree           | Range order-statistic queries        |
| 13  | Sqrt Decomposition        | Divides data into blocks             |
| 14  | Mo's Algorithm Structure  | Offline range query organization     |
| 15  | Heavy-Light Decomposition | Tree path queries                    |
| 16  | Centroid Decomposition    | Tree distance queries                |
| 17  | Link-Cut Tree             | Dynamic forest operations            |

# **6. String-Based Data Structures**

| No. | Data Structure              | Description                          |
| --- | --------------------------- | ------------------------------------ |
| 1   | String Array                | Stores multiple strings              |
| 2   | Character Array             | Stores characters                    |
| 3   | Trie                        | Prefix-based string storage          |
| 4   | Suffix Tree                 | Stores string suffixes               |
| 5   | Suffix Array                | Sorted suffix positions              |
| 6   | Suffix Automaton            | Represents substring information     |
| 7   | Suffix Array with LCP Array | Supports efficient substring queries |
| 8   | Ternary Search Tree         | String search structure              |
| 9   | Aho-Corasick Automaton      | Multi-pattern matching structure     |
| 10  | Rope                        | Efficient large-string editing       |
| 11  | Piece Table                 | Efficient text editor storage        |
| 12  | Gap Buffer                  | Efficient local text editing         |
| 13  | FM-Index                    | Compressed full-text search index    |

# **7. Probabilistic Data Structures**

These structures provide approximate answers while reducing memory consumption.

| No. | Data Structure        | Description                                |
| --- | --------------------- | ------------------------------------------ |
| 1   | Bloom Filter          | Probabilistic membership testing           |
| 2   | Counting Bloom Filter | Supports approximate deletion              |
| 3   | Cuckoo Filter         | Approximate membership with deletion       |
| 4   | Quotient Filter       | Compact approximate membership structure   |
| 5   | Count-Min Sketch      | Approximate frequency counting             |
| 6   | HyperLogLog           | Approximate distinct element counting      |
| 7   | MinHash               | Estimates set similarity                   |
| 8   | SimHash               | Estimates similarity using fingerprints    |
| 9   | T-Digest              | Approximate quantile estimation            |
| 10  | KLL Sketch            | Approximate quantile summaries             |
| 11  | Reservoir Sampling    | Maintains a random sample of a stream      |
| 12  | Theta Sketch          | Approximate set operations and cardinality |

# **8. Spatial and Geometric Data Structures**

Used in geographical systems, maps, graphics, image processing, and spatial databases.

| No. | Data Structure                  | Description                      |
| --- | ------------------------------- | -------------------------------- |
| 1   | KD-Tree                         | Multidimensional point searching |
| 2   | Quadtree                        | Divides two-dimensional space    |
| 3   | Octree                          | Divides three-dimensional space  |
| 4   | R-Tree                          | Spatial indexing                 |
| 5   | R+ Tree                         | Spatial indexing variant         |
| 6   | R\* Tree                        | Improved R-tree variant          |
| 7   | Bounding Volume Hierarchy (BVH) | Spatial object hierarchy         |
| 8   | Ball Tree                       | Nearest-neighbor searching       |
| 9   | VP-Tree                         | Metric-space searching           |
| 10  | Geohash                         | Spatial grid encoding            |
| 11  | Grid Index                      | Divides space into cells         |
| 12  | Interval Tree                   | Searches overlapping intervals   |
| 13  | Range Tree                      | Multidimensional range queries   |
| 14  | Point Quadtree                  | Organizes spatial points         |
| 15  | BSP Tree                        | Binary space partitioning        |

# **9. Cache and Memory Management Data Structures**

| No. | Data Structure          | Description                             |
| --- | ----------------------- | --------------------------------------- |
| 1   | LRU Cache               | Least Recently Used cache               |
| 2   | LFU Cache               | Least Frequently Used cache             |
| 3   | FIFO Cache              | First In First Out cache                |
| 4   | MRU Cache               | Most Recently Used cache                |
| 5   | ARC Cache               | Adaptive Replacement Cache              |
| 6   | CLOCK Cache             | Clock-based replacement                 |
| 7   | Segmented LRU           | Divides cache into segments             |
| 8   | Direct-Mapped Cache     | Single cache location per memory block  |
| 9   | Set-Associative Cache   | Multiple possible cache locations       |
| 10  | Fully Associative Cache | Any block can occupy any cache location |
| 11  | Free List               | Tracks available memory blocks          |
| 12  | Buddy Allocator         | Manages memory in power-of-two blocks   |
| 13  | Slab Allocator          | Manages fixed-size object caches        |
| 14  | Memory Pool             | Preallocated memory blocks              |
| 15  | Arena Allocator         | Allocates memory from a region          |

# **10. Database and Storage Data Structures**

| No. | Data Structure       | Description                                |
| --- | -------------------- | ------------------------------------------ |
| 1   | B-Tree Index         | Database indexing                          |
| 2   | B+ Tree Index        | Database range indexing                    |
| 3   | Hash Index           | Hash-based lookup                          |
| 4   | Bitmap Index         | Bit-based database indexing                |
| 5   | Inverted Index       | Maps terms to documents                    |
| 6   | Clustered Index      | Organizes records by index order           |
| 7   | Non-Clustered Index  | Separate index referencing records         |
| 8   | LSM Tree             | Write-optimized storage structure          |
| 9   | SSTable              | Sorted String Table                        |
| 10  | MemTable             | In-memory sorted data structure            |
| 11  | Skip List Index      | Ordered indexing                           |
| 12  | Bloom Filter Index   | Reduces unnecessary disk lookups           |
| 13  | Zone Map             | Stores block-level value ranges            |
| 14  | BRIN Index           | Block Range Index                          |
| 15  | Log-Structured Index | Index built around append-oriented storage |

# **11. Concurrent and Thread-Safe Data Structures**

| No. | Data Structure                   | Description                             |
| --- | -------------------------------- | --------------------------------------- |
| 1   | Concurrent Queue                 | Thread-safe queue                       |
| 2   | Concurrent Stack                 | Thread-safe stack                       |
| 3   | Concurrent Hash Map              | Thread-safe key-value structure         |
| 4   | Concurrent Set                   | Thread-safe set                         |
| 5   | Blocking Queue                   | Queue with waiting behavior             |
| 6   | Lock-Free Queue                  | Queue without traditional locks         |
| 7   | Lock-Free Stack                  | Stack without traditional locks         |
| 8   | Wait-Free Queue                  | Queue with bounded operation progress   |
| 9   | Concurrent Deque                 | Thread-safe double-ended queue          |
| 10  | Concurrent Skip List             | Concurrent ordered structure            |
| 11  | Read-Copy-Update (RCU) Structure | Read-optimized synchronization approach |
| 12  | MPMC Queue                       | Multiple producers and consumers        |
| 13  | SPSC Queue                       | Single producer and consumer            |
| 14  | MPSC Queue                       | Multiple producers, single consumer     |
| 15  | SPMC Queue                       | Single producer, multiple consumers     |

# **12. Persistent and Immutable Data Structures**

These structures preserve previous versions when modifications are made.

| No. | Data Structure          | Description                         |
| --- | ----------------------- | ----------------------------------- |
| 1   | Persistent Array        | Maintains historical array versions |
| 2   | Persistent Linked List  | Immutable linked list               |
| 3   | Persistent Stack        | Versioned stack                     |
| 4   | Persistent Queue        | Versioned queue                     |
| 5   | Persistent BST          | Versioned search tree               |
| 6   | Persistent Segment Tree | Versioned range-query tree          |
| 7   | Persistent Trie         | Versioned prefix tree               |
| 8   | Immutable Map           | Unmodifiable key-value structure    |
| 9   | Immutable Set           | Unmodifiable set                    |
| 10  | Finger Tree             | Persistent sequence structure       |

# **13. Graph-Related Specialized Data Structures**

| No. | Data Structure            | Description                      |
| --- | ------------------------- | -------------------------------- |
| 1   | Adjacency Matrix          | Matrix-based graph storage       |
| 2   | Adjacency List            | List-based graph storage         |
| 3   | Edge List                 | Edge collection                  |
| 4   | Incidence Matrix          | Vertex-edge representation       |
| 5   | CSR Graph                 | Compressed sparse row graph      |
| 6   | CSC Graph                 | Compressed sparse column graph   |
| 7   | Forward Star              | Compact graph representation     |
| 8   | Reverse Star              | Reverse adjacency representation |
| 9   | Link-Cut Tree             | Dynamic forest representation    |
| 10  | Euler Tour Tree           | Dynamic forest operations        |
| 11  | Union-Find                | Dynamic connectivity             |
| 12  | Heavy-Light Decomposition | Tree path decomposition          |

# **14. Overall Data Structure Classification**

This is a useful high-level classification for organizing your data structures syllabus.

## **Data Structures Hierarchy**

**DATA STRUCTURES**

**Primitive**

Integer, Float, Boolean, Character, Pointer

**Non-Primitive**

Linear and Non-Linear

**Linear**

- Arrays
- Strings
- Linked Lists
- Stacks
- Queues
- Deques

**Non-Linear**

- Trees
- Heaps
- Graphs
- Tries
- B-Trees

**Other specialized classifications**

Hash-Based

Set-Based

Range Query

String-Based

Probabilistic

Spatial

Cache & Memory

Database & Storage

Concurrent

Persistent & Immutable

# **15. Advanced and Specialized Structures

- Disjoint Set (Union-Find)
- Bloom Filter
- Cuckoo Filter
- Skip List
- LRU Cache
- LFU Cache
- Deque
- Circular Buffer
- Sparse Matrix
- Suffix Array
- Suffix Tree
- Rope
- Inverted Index
- R-Tree
- KD-Tree
- Quad Tree
- Octree
- Merkle Tree
- Persistent Data Structures

# **16. Recommended Learning Order**

| Priority | Category            | Important Data Structures                 |
| -------- | ------------------- | ----------------------------------------- |
| 1        | Basic               | Arrays, Strings                           |
| 2        | Linear              | Linked Lists, Stacks, Queues              |
| 3        | Hash-Based          | Hash Tables, Hash Maps, Hash Sets         |
| 4        | Trees               | Binary Trees, BST                         |
| 5        | Heaps               | Min Heap, Max Heap, Priority Queue        |
| 6        | Graphs              | Directed, Undirected, Weighted Graphs     |
| 7        | Trie                | Trie, Radix Tree                          |
| 8        | Balanced Trees      | AVL, Red-Black Tree                       |
| 9        | Database Trees      | B-Tree, B+ Tree                           |
| 10       | Range Queries       | Segment Tree, Fenwick Tree                |
| 11       | Connectivity        | Disjoint Set Union                        |
| 12       | Advanced            | Suffix Tree, KD-Tree, R-Tree              |
| 13       | Probabilistic       | Bloom Filter, HyperLogLog                 |
| 14       | Distributed Systems | Consistent Hashing, Merkle Tree           |
| 15       | Systems Programming | Lock-Free Queues, Memory Pools, LRU Cache |


