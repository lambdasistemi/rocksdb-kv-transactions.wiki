## Saturday 24th

### Repository extraction and setup (PV)

- Extracted rocksdb-kv-transactions from haskell-csmt as a standalone package
    - This library was originally developed inside haskell-csmt to provide transactional KV operations
    - Now published as a separate repository for reuse across projects
- Initial commit with core modules:
    - `Database.KV.Transaction` - DSL for building transactional operations
    - `Database.KV.Cursor` - Cursor operations for iteration within transactions
    - `Database.KV.Columns` - Column family management
    - `Database.KV.RocksDB.Transaction` - RocksDB-specific transaction interpreter
    - `Database.KV.RocksDB.Cursor` - RocksDB cursor implementation
    - `Database.KV.RocksDB.Query` - Read-only query interpreter
- Added Nix flake with haskell.nix for reproducible builds
- Removed unused `Data.Serialize.Extra` module
- Added Haddock documentation to all modules
- Added unit tests for Transaction and Cursor operations
- Set up justfile and fourmolu config
- Renamed abbreviated functions for clarity:
    - `mkOp` -> `buildOperation`
    - `mkCols` -> `fromPairList`
- Added README with usage examples
- Set up mkdocs documentation framework
- Added documentation link to README

## Sunday 25th

### Snapshot support (PV)

- Contributed upstream fixes to [jprupp/rocksdb-haskell][rocksdb-haskell]:
    - Opened PR [feat: add snapshot-aware iterator support #11][rh-11]
        - Fixed use-after-free bug in `createSnapshot` (ReadOpts was destroyed before function returned)
        - Added `createReadOpts`/`destroyReadOpts` for manual ReadOpts management
        - Added snapshot-aware iterator functions: `withIterSnap`, `withIterSnapCF`, `createIteratorSnap`
    - Opened PR [feat: add nix flake for development #12][rh-12]
        - Added flake.nix with GHC 9.8.4, cabal, HLS, fourmolu, hlint, hoogle
- Added snapshot-aware iterator support
    - Iterators can now be created from database snapshots for consistent reads
- Added snapshot support to Query interpreter for atomic reads
    - Queries can now run against a consistent snapshot of the database
- Added snapshot consistency tests for Query interpreter
    - Tests verify that concurrent writes don't affect snapshot reads

## Wednesday 29th

### Hackage readiness (PV)

- Created [hackage milestone][m-hackage] with tracking issues
- Completed all Hackage requirements:
    - Added homepage, bug-reports, stability, copyright to cabal metadata
    - Added README.md to extra-doc-files
    - Added source-repository section
    - Added version bounds on all dependencies
    - Haddock docs already present on all exported modules
    - `cabal check` now passes with no errors or warnings
- Closed issues [#2][i2], [#3][i3], [#4][i4], [#5][i5]
- Opened [#6][i6] to track upstream dependency on [jprupp/rocksdb-haskell#11][rh-11]
- Updated GitHub repo metadata with description and topics

[m-hackage]: https://github.com/paolino/rocksdb-kv-transactions/milestone/1
[i2]: https://github.com/paolino/rocksdb-kv-transactions/issues/2
[i3]: https://github.com/paolino/rocksdb-kv-transactions/issues/3
[i4]: https://github.com/paolino/rocksdb-kv-transactions/issues/4
[i5]: https://github.com/paolino/rocksdb-kv-transactions/issues/5
[i6]: https://github.com/paolino/rocksdb-kv-transactions/issues/6
[rocksdb-haskell]: https://github.com/jprupp/rocksdb-haskell
[rh-11]: https://github.com/jprupp/rocksdb-haskell/pull/11
[rh-12]: https://github.com/jprupp/rocksdb-haskell/pull/12
