# bytes

Pure-Crush binary buffer encoder/decoder (zero capabilities): u8/u16/u32/i64 BE & LE, IEEE-754 f64, full UTF-8 encode/decode, and hex.

## Use

Add it to your `capsule.toml`:

```toml
[[dependencies]]
name = "bytes"
git  = "https://github.com/nixpt/bytes-crush"
tag  = "v0.1.0"
```

then `import bytes` in your program. The library needs no capabilities unless its
`capsule.toml` says otherwise.

## Tests

The tests are in `tests/`; run them with `crush run` (see the files there).

Part of the Crush capsule libraries, listed in the [capsules](https://github.com/nixpt/capsules) index.

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache License 2.0](LICENSE-APACHE) at
your option.
