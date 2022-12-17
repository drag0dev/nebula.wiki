# Bloom filter

The _bloom filter_ is a **probabilistic data structure** that is used to test <ins>whether an element is a member of a set</ins>.

It works by mapping the elements of the set to a bit array, and setting the bits at the positions corresponding to the elements to 1. When we want to test whether an element is a member of the set, we map the element to the same bit array and check whether the bits at the corresponding positions are set to 1.

One of the main benefits of using a bloom filter is that it allows for very fast membership tests, as it only requires a single hash function evaluation and a few bit array look-ups. Additionally, bloom filters use very little space compared to other data structures such as hash tables, making them useful for situations where memory is limited.

Since this structure is **probabilistic**, it may produce **false positives** (incorrectly identifying an element as being a member of the set). This is because the same element may map to multiple positions in the bit array, and if any of those positions are set to 1, the bloom filter will incorrectly identify the element as being a member of the set. However, the probability of a false positive can be controlled by adjusting the size of the bit array and the number of hash functions used.


This implementation uses the general-purpose hashing function _MurmurHash3_ to produce 128-bit hashes.
The functions are seeded by seeds saved in `bf-seeds.txt`, if this file is missing, the seeds are generated during runtime and saved to a file by that name.

***

The size `m` of the bit array is determined using the formula:
$$\Huge{m = -\left \lfloor {\frac{n\ln{p}}{(\ln{2})^2}\}\right \rceil}$$
 The number of hash functions `k` is determined using the formula:
$$\Huge{k = \left \lfloor {\frac{m}{n}\\ln{2}}\right \rceil}$$
where `n` is the number of expected elements, and `p` is the acceptable false-positive probability


***
## dependencies
external crates:
bitvec,
murmur3,
rand,

internal crates:
utils


## functions

### new
`pub fn new(item_count: u64, fp_prob: f64) -> Self`<br><br>
Creates and returns an instance of the BloomFilter struct.<br>
`item_count` the expected number of elements  <br>
`fp_prob` the acceptable false-positive probability

### add
`pub fn add(&mut self, item: &str) -> Result<()>`<br><br>
Takes an item, hashes it, writes `1` to the corresponding location in the bit array and returns a `Result` enum.

### check
`pub fn check(&self, item: &str) -> Result<bool>`<br><br>
Takes an item, hashes it, checks if the corresponding bit is a `1` and returns a `bool` wrapped in a `Result`