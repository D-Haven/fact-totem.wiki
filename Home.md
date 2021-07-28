Scratch pad for future ideas.  The first use case for fact-totem is not really mission critical, but we want to be able to support regulatory compliance work as well.  The use of Badger as the data store is good enough to get off the ground and get things moving forward.  However, it isn't designed for validatable append only databases.

## Future plans

### Migrate off of Badger?

* Write our own append only data storage
* Use a Merkle tree to provide validation https://pkg.go.dev/github.com/keybase/go-merkle-tree
* Use another form for searching the index

Open questions deal with how we intend to store our data.  The use of ULID works well for ids that increment predictably and provide order.  However, now we need the hash for the data content, etc.  So the questions include:

1. file per transaction (parent directories are for aggregate and entity identifiers)
2. file(s) per entity (parent directory is aggregate, each transaction embedded in the file, max size per file)

The Badger solution is one database for all data.  It works, but may not scale across multiple nodes if we have millions of high-throughput transactions.

### Feasible to have index search generated at runtime?

For small databases, definitely.  For very large databases, perhaps not.  Particularly if there are multiple transactions per file.

### Register JSON schemas?

Having a known set of valid schemas would be useful for a given aggregate.  That helps get to prevent injecting intentionally bad data, but may present a management issue as systems evolve.  This will likely need a couple of support features built in:

* Validation flags, transactions are marked as validated referencing the schema
* Effective dates, transactions are schema validated from a specific date moving forward, and legacy records will be marked validated
* Rejected transactions on validation failure (400 response)

https://github.com/xeipuuv/gojsonschema