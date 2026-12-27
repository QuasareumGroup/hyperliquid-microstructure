# tools/

## pfr-dump

Decodes `.pfr` trade-tape frames (raw PFR1 bytes) to CSV.

```bash
cd tools/pfr-dump && cargo build --release
./target/release/pfr-dump hl BTC hour12.pfr hour13.pfr > hl.csv
```

Output: `venue,coin,ts_ms,px,sz,taker_buy`.

**It will not build outside this machine as written.** `Cargo.toml` takes a path dependency
on `../../../perplog/rust/crates/flow`, a private sibling repo. That is deliberate: the PFR
codec lives and is tested there, and reimplementing the bincode + lz4 framing in Python
to avoid the coupling would mean guessing at a binary format. The failure mode of guessing is
silent wrong numbers, which is the one thing this project cannot afford.

If the tape is ever published as an open dataset, this is the piece that needs replacing, by
vendoring the codec.

The API that served these hours closed in December 2026 with the service that recorded them. The
hours the published experiments used were copied first; see the main README.
