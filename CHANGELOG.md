# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.3] - 2026-11-09

### Fixed

- `parse-multipart` now sets `:bytes-received` and `:complete` on finished parts. They used to come back as 0 and false even when the whole body had arrived, including for the part flushed under `:check-complete false`.

## [0.1.2] - 2026-11-08

### Changed

- The boundary is found with a Knuth-Morris-Pratt search, so parsing time is linear in the body size. The parser builds the tables for its two delimiters once. (#3)

## [0.1.1] - 2026-10-15

### Changed

- Maintenance release with no change to the library.

## [0.1.0] - 2026-08-03

### Added

- An RFC 7578 multipart parser: a streaming push parser (`make-parser`, `parse-chunk`, `close-parser`, `parse-stream`), header utilities, and the high-level `parse-multipart`, `parse-form-data` and `is-form-request?`.
- Bodies may be a `java.io.InputStream`, so a ring request body can be passed straight in.
- `:check-complete false` returns the parts that arrived when the closing delimiter is missing, including a truncated final part. The default still rejects such a body.
