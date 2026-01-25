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

- Added snapshot-aware iterator support
    - Iterators can now be created from database snapshots for consistent reads
- Added snapshot support to Query interpreter for atomic reads
    - Queries can now run against a consistent snapshot of the database
- Added snapshot consistency tests for Query interpreter
    - Tests verify that concurrent writes don't affect snapshot reads
