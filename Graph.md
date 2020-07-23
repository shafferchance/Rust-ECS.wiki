## Graph Data structure
Adjacency Matrix and Adjacency List seem to be the two most popular implementations on the internet. While they both have their tradeoffs it may be better to go with the Adjacency List for this project. While it is slower due to having to iterate through the items in the list. It may work better in the end as running mutations may be simpler with the Rust's smart pointers. Than editing a large vector, which not having to fight Rust's strong typing that would become an issue.

### Why?
Graph data structures are going to mimic closer for ABM type models and interactions. However, the major pro they give over a regular list is that a relationship between the entities can now exist via pointers rather than iterating for a matching id over the entire list. Instead, one will iterate over just this entity and look for its connecting piece. If a hash map is implemented this might lose its advantage outside of the capabilities within threading it brings to the table.

***

### Adjacency List
Think a Map of Linked List where the Key is the id of the node and the pointer is to the "nearest" connection(this part will still have to be figured out). The major advantage of this approach is that Traits, Smart Pointers, and Channels will easily be much more compatible with the Adjacency List model than a two-dimensional vector where typings will quickly become an issue.

#### Test Plans
1. Going to start with a basic linked list
1. Make into a doubly-linked list
1. Put these lists into Hash Map of some sort (maybe Rust has a built-in map?)
1. Create query functions around the Hash Map
1. Create mutation functions within relationships of components within a Hash Map.