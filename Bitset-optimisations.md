# Bitset optimisations
This wikipage lays out our optimisation attempts to improve the performance of bitset.c. To not require portability between platforms we may improve performance on specific platforms. Alternatively some code may have been optimised in upstream libraries. Here we compare our code.

## bitset_clear
We use bitset_clear to set all bits to zero after allocation, hence calloc may have been called already and precious operations took place. Overshooting the requested number of bit doesn't hurt here, we never count the number of zero bits in our bitset.

### Naive implementation
The naive implementation of bitset_clear iterates over all chunks used for allocation. An initial optimisation has been applied to use a decreasing while-loop instead of an increasing for-loop.
```c
void bitset_clear(bitset_t *self) {
    uint32_t i_chunk = self->n_chunks;

    while (i_chunk) {
        i_chunk--;
        self->chunks[i_chunk] = (bits_t) 0;
    }
}
```

### Alternative implementations
An alternative approaches are the now deprecrated ```void bzero(void *s, size_t n);``` and ```void *memset(void *s, int c, size_t n);``` from strings.h.

```c
void bitset_clear(bitset_t *self) {
    bzero (self->chunks, sizeof (bits_t) * self->n_chunks);
}

void bitset_clear(bitset_t *self) {
    memset (self->chunks, 0, sizeof (bits_t) * self->n_chunks);
}
```

### Benchmark
```c
#include "bitset.h"

int main() {
    uint64_t i = 10000;
    bitset_t *bitset = bitset_new(100000000);
    while (i) {
        i--;
        bitset_clear(bitset);
    }
}
```

```bash
gcc -O2 -o bench-naive benchmark.c bitset.c
gcc -O2 -o bench-bzero benchmark.c bitset-bzero.c
gcc -O2 -o bench-memset benchmark.c bitset-memset.c
```
```
operation      real       user       sys
bench-naive    0m23.653s  0m23.625s  0m0.002s
bench-bzero    0m13.596s  0m13.572s  0m0.008s
bench-memset   0m13.586s  0m13.566s  0m0.004s
```