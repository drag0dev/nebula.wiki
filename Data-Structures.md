# Bloom filter

The [_bloom filter_](https://en.wikipedia.org/wiki/Bloom_filter) is a **probabilistic data structure** that is used to test <ins>whether an element is a member of a set</ins>.

Since this structure is **probabilistic**, it may produce **false-positives**. An acceptable probability of these false-positives occurring can be set when creating the instance using the `fp_prob` argument.

This implementation uses the general-purpose hashing function _MurmurHash3_ to produce 128-bit hashes.<br>
The functions are seeded by seeds saved in `bf-seeds.txt`, if this file is missing, the seeds are generated during runtime and saved to a file by that name.

The size of the bit array is determined by first computing `m`, which is then rounded up to the nearest power of 2.
This is because the implementation has been optimized for speed rather than memory usage.
To do this, a custom modulo function `modulo(num: u128, divisor: u128)` from the `utils` crate is used when finding the bit location from the hash.
The particular implementation of the function requires the length of the bit array to be a power of 2, which is found using the `closest_pow(n: u64)` function from the same crate.

***

The initial size `m` of the bit array is determined using the formula:
$$\Huge{m = -\left \lfloor {\frac{n\ln{p}}{(\ln{2})^2}\}\right \rceil}$$
 The number of hash functions `k` is determined using the formula:
$$\Huge{k = \left \lfloor {\frac{m}{n}\\ln{2}}\right \rceil}$$
where `n` is the number of expected elements, and `p` is the acceptable false-positive probability


***
## dependencies
external:
* [bitvec](https://docs.rs/bitvec/latest/bitvec/)
* [murmur3](https://docs.rs/fasthash/latest/fasthash/murmur3/index.html)
* [rand](https://docs.rs/rand/latest/rand/)

internal:
* utils


## functions

### new
`pub fn new(item_count: u64, fp_prob: f64) -> Self`<br><br>
Creates and returns an instance of the BloomFilter struct.<br>

* `item_count` - the expected number of elements  <br>
* `fp_prob` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- the acceptable false-positive probability

### add
`pub fn add(&mut self, item: &str) -> Result<()>`<br><br>
Takes an item, hashes it, writes `1` to the corresponding location in the bit array and returns a `Result` enum.

### check
`pub fn check(&self, item: &str) -> Result<bool>`<br><br>
Takes an item, hashes it, checks if the corresponding bit is a `1` and returns a `bool` wrapped in a `Result`.