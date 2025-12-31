# Rateless invertable bloom lookup tables

This is an rust implementation of https://arxiv.org/abs/2402.02668 \
It aims to be efficient.

The usage is explained in an example.

The entry to using this crate is the `Encoder` struct although you have to implement `Symbol` for yout data first.
```rust
let set: HashSet<i32> = HashSet::from([1, 2, 3, 4]);
let encoder = Encoder::new(set.into_iter());
```

This implementation assumes that every `T` gets a unique representation in bytes.
This should be logical as we need to parse them later.
Note that this trait does not account for serializing and deserializing errors. You need to account for that otherwise...
```rust
impl Symbol<4> for i32 {
  fn to_bytes(&self) -> [u8; 4] {
    self.to_be_bytes()
  }
  
  fn from_bytes(bytes: &[u8; 4]) -> Self {
    self.from_be_bytes(*bytes)
  }
}
```

Now you can create an infinite amount of symbols to send to a remote:
```rust
let symbol = encoder.next_symbol();
```

On the receiving side you create a decoder and feed it the symbols from the encoder:
```rust
let set = HashSet::from([1, 2, 3, 5]);
let mut decoder = Decoder::new(set.into_iter());
```

Feeding new symbols:
```rust
let (done, peeled) = decoder.next_symbol(symbol);
```

`done` tells if we need to peel more data by receiving new symbols.
`peeled` is a `Vec<Peeled<T>>` which contains all new peeled symbols.
A symbol will never be peeled more then once.
