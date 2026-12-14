# chessanalyser-nets

Neural network files that the chessanalyser app downloads on first use. They are data files,
not code. Each file is checked against the SHA-256 below before the app uses it.

Release `nets-v1`:

| File | Engine | Size | SHA-256 | License |
|------|--------|------|---------|---------|
| eval-ti-2-120B-permuted.pnn | Caissa | 84,150,848 | 41da7d5a07a7b8c5af8ac472a1ca5784b2a5a257df582f10c1d13d5cfc8e51f9 | MIT (Caissa-Nets, Witek902) |
| nn-c288c895ea92.nnue | Stockfish 18 | 108,919,594 | c288c895ea924429ea9092e3f36b2b3c1f00f2a3a4c759ff7e57e79e3b43e4a7 | CC0 1.0 (official-stockfish/networks) |
| nn-37f18f62d772.nnue | Stockfish 18 | 3,519,630 | 37f18f62d772f3107e1d6aaca3898c130c3c86f2ab63e6555fbbca20635a899d | CC0 1.0 (official-stockfish/networks) |

Sources: https://github.com/Witek902/Caissa-Nets and https://github.com/official-stockfish/networks
