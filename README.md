# Elasticsearch 7.x Persistence -- ARCHIVED

This is the Elasticsearch 7.x indexing module from [Conductor OSS](https://github.com/conductor-oss/conductor), moved out of the main repo in Conductor 4.0.0. It's kept here as a reference copy and isn't maintained.

The git history of the original `es7-persistence` directory is preserved, so `git log` and `git blame` work as they did in-tree.

## Why it moved

The Elasticsearch 7 client is affected by [CVE-2025-37731](https://nvd.nist.gov/vuln/detail/CVE-2025-37731), and Elasticsearch 7.x is near the end of its support life. Conductor 3.34 made Elasticsearch 8 the default and deprecated ES7; Conductor 4.0.0 removes ES7 from the server build. See [conductor-oss/conductor#1725](https://github.com/conductor-oss/conductor/issues/1725) for the full sunset plan.

## Which Conductor versions include ES7

- **3.x (3.34.x, 3.35.x)** -- ES7 ships in the server and can be selected with `conductor.indexing.type=elasticsearch` + `conductor.elasticsearch.version=7`. Deprecated, with a startup warning.
- **4.0.0 and later** -- ES7 is gone. The in-tree `es7-persistence` module is a stub that fails at startup with a migration message.

If you need ES7 for now, stay on Conductor 3.x.

## Migration

Move to Elasticsearch 8.x (recommended):

```properties
conductor.indexing.type=elasticsearch8
conductor.elasticsearch.url=http://localhost:9200
```

All other `conductor.elasticsearch.*` properties stay the same.

Or move to OpenSearch:

```properties
# OpenSearch 2.x
conductor.indexing.type=opensearch2
# OpenSearch 3.x
conductor.indexing.type=opensearch3

conductor.opensearch.url=http://localhost:9200
```

## Building this module

This is a snapshot of the in-tree module and its `build.gradle` still refers to sibling projects (`:conductor-common`, `:conductor-core`, `:conductor-common-persistence`, `:conductor-test-util`). It won't build on its own. To build it, drop it back into a Conductor 3.x checkout as `es7-persistence/`.

Not recommended for production use.

## Related

- Main repository: https://github.com/conductor-oss/conductor
- Elasticsearch 8.x module: https://github.com/conductor-oss/conductor/tree/main/es8-persistence
- OpenSearch modules: [`os-persistence-v2`](https://github.com/conductor-oss/conductor/tree/main/os-persistence-v2), [`os-persistence-v3`](https://github.com/conductor-oss/conductor/tree/main/os-persistence-v3)
- Previously archived: [conductor-es6-persistence](https://github.com/conductor-oss/conductor-es6-persistence), [conductor-os-persistence-v1](https://github.com/conductor-oss/conductor-os-persistence-v1)

## License

Apache License 2.0, same as Conductor OSS. See [LICENSE](LICENSE).
