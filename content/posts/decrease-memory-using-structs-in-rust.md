+++
title = "Decrease Memory Using Enums in Rust"
date = 2020-11-21
aliases = ["/2020/11/21/decrease-memory-using-structs-in-rust.html"]
+++
I'm building an atom/universe generator and visualizer in Rust with some friends called [Oxidizy](https://github.com/selfup/oxidizy).

I started it years ago. Once [Bevy](https://github.com/bevyengine/bevy) came along and made ECS (Entity Component System) straightforward in Rust, I went back to optimize the universe generator.

The first step was multithreaded mutations. Once that was working well, we started adding more layers to the generator and quickly hit a wall: memory. Even on a machine with 32GB of RAM (DDR4 3200MHz C16), memory became the main bottleneck.

Here is what the generator ([unigen-rs](https://github.com/selfup/unigen-rs), without the visualizer) outputs at max workload on that hardware:

```
$ ./scripts/generate.sh 360
--------------------------------
Threads: 16
Building..
--------------------------------
Universe built!
--------------------------------
Field is Anionic
--------------------------------
Atoms: 46656000
Baryons: 11010816000
Quarks: 33032448000
--------------------------------

real    0m5.797s
user    0m0.000s
sys     0m0.031s
```

That's 33 billion quarks. Before the quark optimization ([in this PR](https://github.com/selfup/oxidizy/pull/12)), we capped out at 5.6 billion.

Cutting the memory footprint 5.9x let a run finish in roughly the same time as the old 5.6 billion quark runs while processing nearly 6 times as much. Lowering memory usage gave us nearly 6x the throughput, which is a rare outcome.

> **Update:** Further optimizations pushed this past a 12x improvement (68.9 billion quarks in 6 seconds on the same machine). See the [update at the bottom of this post](#update-pushing-it-to-68-9-billion-quarks) for the breakdown.

There is a trade-off: the CPU does more work now. That part is specific to our design, not a consequence of using enums. We still construct the original structs and infer the enum from them, which takes extra work up front but sets us up for algebra later. Because that work is spread across all threads, every logical core gets put to use.

So how do enums pull that off? Let's start with the basics.

## Enums

Here is a basic enum in Rust:

```rust
#[derive(Debug, Copy, Clone)]
pub enum Apple {
    Green,
    Red,
    Yellow,
}
```

Grab a random `Apple` out of a basket, and you know it is one of `Apple::Green`, `Apple::Red`, or `Apple::Yellow`. Nothing else is possible.

Under the hood Rust stores it as a small integer, but you never have to deal with raw numbers. You work with names you chose, which your editor can autocomplete and you can read at a glance.

It is also tiny. `Apple` is 1 byte. Add 20 more variants and it is still 1 byte. It stays 1 byte all the way up to 256 variants, only growing to 2 bytes at 257.

That gives you room to pack multiple properties into one enum. Say we also care about freshness:

```rust
#[derive(Debug, Copy, Clone)]
pub enum Apple {
    GreenAndFresh,
    GreenAndNotFresh,
    RedAndFresh,
    RedAndNotFresh,
    YellowAndFresh,
    YellowAndNotFresh,
}
```

A single `Apple` now encodes both color (3 options) and freshness (2 options). It is always one of those 6 combinations, and it is still 1 byte.

> **Side note:** This only holds for C-style enums whose variants don't carry data. Once variants hold values, the enum's size depends on its largest payload. Stack Overflow has a solid breakdown in [Enum Size Rundown](https://stackoverflow.com/a/45463142), and [std::mem::size_of](https://doc.rust-lang.org/std/mem/fn.size_of.html) is handy for checking your types directly.

Enums get even more useful with tuple matching. Let's define a `Carrot` the same way:

```rust
#[derive(Debug, Copy, Clone)]
pub enum Carrot {
    OrangeAndFresh,
    OrangeAndNotFresh,
    PurpleAndFresh,
    PurpleAndNotFresh,
    YellowAndFresh,
    YellowAndNotFresh,
}
```

With one of each in our basket, we can decide what to do next in a single `match`:

```rust
let my_food_basket = (Apple::RedAndFresh, Carrot::PurpleAndNotFresh);

match my_food_basket {
    (Apple::RedAndFresh, Carrot::PurpleAndNotFresh) => println!("find a fresh purple carrot"),
    (Apple::RedAndFresh, Carrot::PurpleAndFresh) => println!("go pay at checkout"),
    _ => println!("not sure what to do"),
}
```

Rust checks each arm in order and runs the first match. Our carrot isn't fresh, so we go find a better one. The `_` arm catches everything else, and Rust won't compile the `match` unless every possible pair is covered.

## Comparing memory footprints

To see why this saves so much space, let's build the same `Apple` four ways and measure each one.

### Attempt 1: Strings

The quickest option is a struct with two `String`s:

```rust
#[derive(Debug, Clone)]
pub struct Apple {
    pub color: String,
    pub freshness: String,
}
```

It reads fine, but it is by far the most expensive. Each `String` is 24 bytes on a 64-bit machine (pointer, length, and capacity), so the struct takes 48 bytes before the text is even allocated on the heap. That heap allocation also prevents deriving `Copy`, and nothing stops you from typing `"rde"`.

### Attempt 2: `u8`s

To save space, you could store raw numbers instead:

```rust
#[derive(Debug, Copy, Clone)]
pub struct Apple {
    pub color: u8,
    pub freshness: u8,
}
```

Down to 2 bytes, which is a huge improvement. The downside is maintainability: you have to remember what `0`, `1`, and `2` mean for color, and nothing prevents storing a `7`.

### Attempt 3: A struct of enums

The standard, maintainable approach is a struct holding two small enums:

```rust
#[derive(Debug, Copy, Clone)]
pub enum Color {
    Green,
    Red,
    Yellow,
}

#[derive(Debug, Copy, Clone)]
pub enum Freshness {
    Fresh,
    NotFresh,
}

#[derive(Debug, Copy, Clone)]
pub struct Apple {
    pub color: Color,
    pub freshness: Freshness,
}
```

Each enum is 1 byte, so the struct stays at 2 bytes. Same size as two `u8`s, but now the compiler rejects invalid states and your editor autocompletes every value.

### Attempt 4: One combined enum

Finally, the combined `Apple` enum from earlier. There are only 6 valid combinations, which fit easily inside a single byte: half the size of attempts 2 and 3, and just as readable.

### Side by side

| Representation | Per `Apple` | For 11B Baryons |
|---|---|---|
| Two `String`s | 48 bytes + heap | 528+ GB |
| Two `u8`s | 2 bytes | 22 GB |
| Two enums | 2 bytes | 22 GB |
| One enum | 1 byte | 11 GB |

You can verify any type's size directly:

```rust
println!("{}", std::mem::size_of::<Apple>());
```

One byte doesn't sound like much until you store 11 billion of them. On a 32GB machine, that single byte is the difference between fitting comfortably, getting tight, and running out of RAM completely.

The trade-off is combinatorial growth: every combination needs its own variant. Three colors and two freshness states make 6 variants; adding a third property with four options brings it to 24. For a small set of properties, you have plenty of headroom up to 256 variants before crossing into 2 bytes.

## Quarks

Back to the universe generator. [PR #12 in Oxidizy](https://github.com/selfup/oxidizy/pull/12) applies this exact pattern to quarks.

The generator still builds full `Proton` and `Neutron` structs on the fly so all the domain logic stays in one place. Instead of keeping those structs around, it inspects each one, stores a 1-byte enum representing it, and drops the original.

Here is the enum stored for each proton:

```rust
#[derive(Debug, Copy, Clone)]
pub enum ProtonData {
    Unknown,
    RedUpUpDownQuark,
    BlueUpUpDownQuark,
    GreenUpUpDownQuark,
    AlphaUpUpDownQuark,
}
```

`Protons` holds a count and a fixed array of 118 `ProtonData` values initialized to `ProtonData::Unknown`. Quarks use the same approach with `QuarkData`:

```rust
#[derive(Debug, Copy, Clone)]
pub enum QuarkData {
    Unknown,
    RedUpQuark,
    RedDownQuark,
    BlueUpQuark,
    BlueDownQuark,
    GreenUpQuark,
    GreenDownQuark,
    AlphaUpQuark,
    AlphaDownQuark,
}
```

Since a proton is made of three quarks, converting one into a `ProtonData` uses the same tuple-matching trick from the fruit basket, just with three elements:

```rust
impl ProtonData {
    pub fn new(proton: Proton) -> Self {
        let first_quark: QuarkData = Quark::data(proton.quarks.0);
        let second_quark: QuarkData = Quark::data(proton.quarks.1);
        let third_quark: QuarkData = Quark::data(proton.quarks.2);

        match (first_quark, second_quark, third_quark) {
            (QuarkData::RedUpQuark, QuarkData::RedUpQuark, QuarkData::RedDownQuark) =>
                ProtonData::RedUpUpDownQuark,

            (QuarkData::BlueUpQuark, QuarkData::BlueUpQuark, QuarkData::BlueDownQuark) =>
                ProtonData::BlueUpUpDownQuark,

            (QuarkData::GreenUpQuark, QuarkData::GreenUpQuark, QuarkData::GreenDownQuark) =>
                ProtonData::GreenUpUpDownQuark,

            (QuarkData::AlphaUpQuark, QuarkData::AlphaUpQuark, QuarkData::AlphaDownQuark) =>
                ProtonData::AlphaUpUpDownQuark,

            _ => ProtonData::Unknown,
        }
    }
}
```

Neutrons work the same way. Spend a little more CPU up front, store 1-byte C-style enums instead of full structs, and memory drops enough that the same run time processes nearly 6 times as much.

---

## Update: Pushing it to 68.9 billion quarks

I kept tuning the generator after writing this post and eventually split it out of `oxidizy` into its own standalone crate, [unigen-rs](https://github.com/selfup/unigen-rs), to focus on performance and benchmarking without the visualizer in the way.

On the same 32GB machine (Ryzen 7 3800X, 16 threads), that ~6 second window now handles a `460³` universe. That is more than double the 33 billion quark run above, and over 12 times the original 5.6 billion cap:

```
$ ./scripts/generate.sh 460
--------------------------------
Threads: 16
Building..
--------------------------------
Universe built
--------------------------------
Calculating charge of field..
--------------------------------
Field is Anionic
--------------------------------
Atoms: 97336000
Baryons: 22971296000
Quarks: 68913888000
--------------------------------
Total objects in memory: 91982520000
--------------------------------

real    0m6.070s
user    0m0.000s
sys     0m0.015s
```

| Stage | Grid | Atoms | Quarks | `Block` size | Time |
|---|---|---|---|---|---|
| Before enums | - | - | 5.6B max | - | ~6s |
| Enum refactor | `360³` | 46.7M | 33.0B | 272 bytes | 5.80s |
| Layout & Rayon tuning | `460³` | 97.3M | 68.9B | 256 bytes | 6.07s |

Here is what got it there:

- **Shrinking counts from `u32` to `u8`:** Electron, proton, and neutron counts never exceed `118`, so `u32` wasted both bytes and struct alignment padding. Switching them to `u8` dropped `Protons` and `Neutrons` from 124 bytes each to 119 bytes with zero padding, bringing `Block` from 272 bytes down to an exact **256 bytes** (saving ~1.5 GB at 97 million atoms and aligning cleanly to 64-byte cache lines).
- **Parallelizing initialization:** Replaced the nested `x`/`y`/`z` loops with `Vec::with_capacity` and Rayon's `par_extend`, computing `(x, y, z)` coordinates directly from the flat index.
- **Chunking Rayon work:** Switched `tick` and `atom_charge` to `par_chunks_mut` (128 blocks per chunk) with one `rand::rng()` per worker thread via `for_each_init`, and ran the proton, neutron, and electron sums concurrently inside `rayon::scope`.
- **Tighter enum construction:** Expanded `ProtonData` and `NeutronData` to 25 variants (still 1 byte each), moved their constructors and quark helpers to `const fn` with nested matches, and kept Rust and dependencies up to date.

Nearly 92 billion objects in memory in 6 seconds, all from keeping the data layout tight and feeding every core cleanly.
