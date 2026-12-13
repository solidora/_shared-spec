# random

Golden values for the `random` providers. Every language that ships a random provider must reproduce them exactly.

## `streams.json`

The raw 32-bit words a seeded provider draws from, for each algorithm and seed. They prove that a port's PRNG and seeding match the reference implementation, before anything is built on top of the words.

| Field | Meaning |
| --- | --- |
| `version` | Bumped whenever an existing value changes. Adding seeds or algorithms does not change it. |
| `length` | Words per stream. A shorter stream is a prefix of the full one. |
| `seeds[].seed` | The seed as a user passes it: a safe integer or a string. |
| `seeds[].uint32` | That seed turned into 32 bits, the input of the algorithm. |
| `streams[]` | `algorithm`, `seed`, and the first `length` words, each an unsigned 32-bit integer. |

### Seed to 32 bits

- A string is hashed with FNV-1a over its UTF-16 code units, not its UTF-8 bytes: start at `0x811c9dc5`, then for each code unit `hash = (hash ^ unit) * 0x01000193` modulo 2^32.
- A number must be a safe integer, from -(2^53 - 1) to 2^53 - 1. Its low 32 bits, read as unsigned, are XORed with `floor(seed / 2^32) * 0x9e3779b9` modulo 2^32. The division floors toward negative infinity, so `-1` gives a high part of `-1`.

### Algorithms

Both algorithms expand the 32-bit seed with splitmix32:

```
state = state + 0x9e3779b9            (mod 2^32)
z = (state ^ (state >>> 16)) * 0x85ebca6b
z = (z ^ (z >>> 13)) * 0xc2b2ae35
word = z ^ (z >>> 16)
```

- `sfc32` takes three splitmix32 words as `a`, `b`, `c`, with `d = 1`.
- `mulberry32` takes one splitmix32 word as its state.

The reference implementation is `packages/core/src/pseudo-random-algorithms.ts` in [solidora/random-ts](https://github.com/solidora/random-ts).

## Provenance

Generated from `@solidora/random` 0.1.0, random-ts commit `f5793da`. Each stream was checked against the public seeded provider: `generate({ atLeast: 0, atMost: 2 ** 32 - 1, as: "whole" })` returns the words one by one.
