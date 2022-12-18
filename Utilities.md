# Helpers

## constants
* EULER_NUMBER: f64 = 2.71828

## functions
### modulo
`pub fn modulo(num: u128, divisor: u128) -> usize`
* This function requires `divisor` to be a power of 2.
* Takes a number `num`, does some bit twiddling, and returns the remainder as a `usize`.
* The computation exploits the fact that a remainder operation can be perfomed using only a bit-wise AND if the divisor is a power of 2
$$\Huge{r = n \wedge(d-1) }$$

### closest_pow
`pub fn closest_pow(n: u64) -> u64`
* Takes a number `n`, does some bit twiddling, and returns the closest power of 2 to `n` as a `u64`.


### load_seeds
`pub fn load_seeds(filename: &str) -> Option<Vec<u32>>`
* Takes a filename and returns a vector of the seeds inside the file wrapped in an `Option`

### write_seeds
`pub fn write_seeds(seeds: &Vec<u32>, filename: &str) -> ()`
* Takes an **immutable reference** to a vector of seeds and writes them to a file determined by `filename`.
